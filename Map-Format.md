# Map Format

Developer deep-dive on the S20+ map: the on-disk `bmap`, the cloud-upload object,
the occupancy grid, room tables and coordinate frames. For the user-facing summary
see [Map](Map).

Per-device AES keys are **not** in the repo and not reproduced here — everything
below is structural (formats, offsets, the shared IV). Keys are extracted per-unit
by process-memory grab (below).

## Two sources

| | On-disk `bmap` (`/data/hoslam/MAP_*`) | Cloud-upload object |
|---|---|---|
| when | saved per map | produced during a clean (`_sync` upload) |
| rooms | room table inside the AES body | included |
| grid | AES-ECB, per-device key (Cartographer internal) | AES-CBC, display raster |
| quality | SLAM-internal | app-quality (rooms + furniture), what the app renders |

The **cloud-upload object** is the good one (it's the exact data the app draws), so
the daemon emulates the cloud upload to capture it.

## On-disk `bmap` (`/data/hoslam/MAP_<n>`)

Header: `"bmap"` + u32 LE filesize + u32 (checksum) + a `relo` chunk with offset
fields. Index files: `/data/hoslam/maps` and `/data/mi_robot/maplist_config`
(`{"map_id":…, "obj_name":…, "map_name":…}`).

Body:

1. **Occupancy grid — AES-128-ECB**, per-device "bulk" key (extracted per unit).
   The encrypted range starts at file `0x2a4`; the first block decrypts to magic
   `0x55AAAA55`, then a header (resolution `0.05`, origin floats), then a `GRID`
   chunk (ver 3). This grid is **Cartographer's internal probability-grid
   serialization** (correspondence-cost / submap layers), *not* a display raster —
   every reshape is noise. Rasterizing it daemon-side would mean re-implementing
   Cartographer grid fusion, for the identical picture the display raster already
   gives.
2. **Room table — inside the decrypted AES body**, right after the `GRID` chunk:
   `count` fixed 276-byte records `[id u32, type u32=1, colour i32, reserved u32,
   npts u32]` + 32 point-slots `(f32 x, f32 y)` of which only the first `npts`
   (21–32) are valid. Coordinates are **metres** in an `origin=(0,0)` frame; room
   ids are numeric with **no names** (names are not stored on-robot). (Older
   plaintext-tail room records exist on some earlier maps.)
3. **`map.extra.orgin.0.0`** milog dump — an `amgz`/LZ4-wrapped *unencrypted* copy
   of the bmap: a no-key fallback.

Decrypted-body key was obtained by **ptrace** on a fresh `demo_rplidar`,
breakpointing the inner `decrypt_block` during `MapFile::load` (the device key only
exists on the stack there). Build the grabber musl-static
(`zig cc -target arm-linux-musleabihf -static`); a glibc-dynamic build segfaults on
this target. `ptrace_scope` is open on the robot.

## The display raster (PGM)

SLAM also dumps the fully-**decrypted** occupancy as a plaintext PGM to the debug
log (`/mnt/milog/hoslam_log/p1/*.pgm.1.0`), as `amgz` chunk records → LZ4: each
record `"amgz"` + u32 chunk_complen + u32 (crc/ts) + an LZ4 block decompressing to
an 8192-byte chunk; concatenate → a `P5` PGM (`"P5 W H 255\n"` + `W*H` bytes, one
per cell). Cells: `0x80`=unknown, `0xff`=free, dark=wall/occupied. This is the
**same map the app shows**, in rendered form — so the furniture layer is just the
occupancy raster's occupied cells (this robot is pure line-laser; there is no
discrete furniture/obstacle list). The milog dumps are ephemeral (cleared on
reboot), so decoded grids are cached under `/data/rusttest/`.

## Cloud map-upload emulation (the app's real data source)

A normal clean does **not** refresh the milog PGM; instead the robot uploads the
processed map to Xiaomi's cloud during cleaning via `_sync.gen_tmp_url_v3`
(`{indexes:[0,1]}`, ~1/s) and `_sync.gen_presigned_url_v3` (`suffix:bin`) → HTTP
PUT. The daemon **emulates the upload endpoint** (handing back its own URL) and
catches the PUT:

- Response shape (modelled on Valetudo's `onIncomingCloudMessage`):
  `result = { ok:true, <key>: [ {url, obj_name, method:"PUT", expires_time}, … ] }`
  where `<key> = params.suffix` else `"urls"`; presigned → one object +
  `pwd:"helloworld"`; `batch_gen_room_up_url` → a bare array of url strings. A bare
  `result:[…]` array is rejected — it must be wrapped under the key.
- URL points at the daemon's `/mapup` handler, which writes the PUT body to
  `/data/rusttest/mapobj_<suffix>_<index>.bin` (written atomically).
- Emulating this also stops cleans from stalling once the cloud is blocked.

### Captured object formats

- **index 1** = `base64(zlib(<[u8 type, i32 x, i32 y] 9-byte records>))` — the room
  chain / cleaning path, **plaintext** (type 2 = move, 3 = line).
- **index 4 / presigned `bin`** = `{"version":2,"data":"<base64>"}` where
  `data = base64(AES-128-CBC(zlib(occupancy)))`. **IV = ASCII `"ABCDEF1234123412"`**
  (a firmware constant, same on every unit); **key = per-device** (`key2`, the MD5
  of an `ABCDEF1234123412`+did+model derivation — distinct from the on-disk MAP
  key). Extracted per-unit by ptrace of `wifi_app_server`, breakpointing the
  encrypt site and sliding a 16-byte window over the dump against the ciphertext.

### Full decode

```
zlib( AES-128-CBC-dec( base64(obj.data), key, "ABCDEF1234123412" ) )
```

→ JSON: `{ map_id, width, height, resolution(mm), origin_x/y(mm), have_pile,
pile_x/y/yaw (dock), map_data, map_room_info[{grid_id, room_id, color}],
room_attrs[{id, room_name, fan_level, water_level, clean_mode, clean_times,
mop_mode, on}] }`, where `map_data = base64(zlib(raster))` and the **raster is one
byte per cell = the room id it belongs to** (grid_id 3–12), `0` = unknown /
furniture-hole, `1` = free. This is the exact data the app renders (furniture = the
0-holes inside rooms); the app's extra polish is just `libMapBeautyJni.so`
rasterizing this same occupancy.

## Coordinate frames (the debugging traps)

- The raster is **Y-down**: cell `(col,row)` ↔ world via `col=(x-origin_x)/res`,
  `row=(y-origin_y)/res` — world y increases *with* row (downward on screen); data
  row 0 draws at the top. Placing the dock/robot with a Y-up flip lands them ~one
  room off.
- Everything spatial is **millimetres**: `origin`, `resolution`, dock pose, and the
  live robot pose (MIOT SIID 7 / PIID 4 = `{"position":[x,y,ang]}`, x/y in mm, ang
  in deci-degrees). Robot metres = `pos / 1000`. (A `/100` guess put the robot 10×
  off from the dock.)
- Valetudo cm = world-mm / 10; a Valetudo map-entity cm = pixel × pixelSize =
  world-mm / 10 (aligns with the layers). The firmware's
  `transform_int_to_float` is ÷10.
- **Multi-map**: the live pose is in the *active* map's frame. The active map is
  MIOT SIID 7 / PIID 6 (`permanent-map-id`, the saved-map index) → resolve via the
  maplist to `/data/hoslam/MAP_<id>`. Rendering newest-by-mtime can plot the pose
  on the wrong map.

## Rendering in the daemon

`map.rs` decodes the newest captured `mapobj_*.bin` for the active map into a
Valetudo map (segment layers per room id → colour, furniture dark, free light,
rooms labelled at centroids, dock + live pose on top). The cleaning path is parsed
from the index-1 object (9-byte records). The room editor (clean / merge / split /
rename) rides on the same data; room names are stored daemon-side
(`/data/rusttest/roomnames.json`) because the map object's `room_name` is
cloud-empty. See [MIOT and Local Control](MIOT-and-Local-Control) for the
room-edit MIOT action formats.
