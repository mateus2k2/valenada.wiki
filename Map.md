# Map

How the local UI shows an app-quality map instead of a rough grid: it grabs the processed map the robot uploads during a clean, decrypts it, and draws it.

Per-device AES keys aren't in the repo. Everything below is structural — formats, the shared IV, offsets. Your key you extract yourself.

## Two sources

| | On-disk `bmap` (`/data/hoslam/MAP_*`) | Cloud upload object |
|---|---|---|
| when | saved per map | produced during a clean |
| rooms | plaintext | included |
| grid | AES-ECB, per-device key | included (full raster) |
| quality | raw | app-quality (rooms, furniture) |

The upload object is the good one, so that's what gets captured.

## Format

```
{ "version": 2, "data": base64( AES-128-CBC( zlib( JSON ) ) ) }
```

Decrypt: base64-decode → AES-128-CBC decrypt → zlib inflate → JSON.

- **IV** = the ASCII string `ABCDEF1234123412` — a firmware constant, the same on every unit.
- **key** = per-device (see below).

The JSON carries grid `width`/`height`, `resolution` (mm per cell), `origin_x`/`origin_y` (mm), the dock pose (mm), `map_data` (a zlib'd raster — one byte per cell = room id 3–12, `0` = furniture/unknown, `1` = free), and `room_attrs` (room id → name, fan/water/mop settings).

Two things that cost real debugging:

- Everything spatial is in **millimetres** — origin, resolution, dock, and the live robot pose. Divide by 1000 for metres.
- The raster is **Y-down**: row 0 draws at the top, no flip. Get it wrong and the dock lands on the wrong wall.

## Getting the key

The key is derived inside the firmware and stored nowhere — and brute-forcing it doesn't work (~50 derivations tried). What works is a **process-memory grab**: a small static ptrace helper breaks on the firmware's map-encrypt function and reads the 16-byte key out of RAM.

- In `libsweep_iot.so`, break on `MiCloudTcp::encrypt_aes_msg` (`+0x2ad18`) — the key is there at entry.
- Build the grabber musl-static (`zig cc -target arm-linux-musleabihf -static`); glibc-dynamic segfaults on this target. `ptrace_scope` is open on the robot.

Your key will differ from mine. Put it in `/data/rusttest/mapup.key`.

## Rendering

The daemon decodes the newest captured map object for the active map and draws it: room id → colour, furniture dark, free space light, rooms labelled at their centroids, dock and live robot pose on top. The room editor (clean / merge / rename) rides on the same data.
