# MIOT and Local Control

How Valenada controls the robot: the plaintext MIOT loopback protocol, the
SIID/PIID/AIID map, the room-edit action formats, and the MQTT / Home-Assistant
bridge. See [Architecture](Architecture) for how the transport is wired.

## The loopback protocol

`wifi_app_server` (the robot's control app, class `MiCloudTcp`, uses `libuv`) is a
TCP **client** to `miio_client`'s loopback servers `127.0.0.1:54322` and `:54323`.
The traffic is **plaintext MIOT JSON-RPC** — raw JSON objects, ~one per segment, no
TLS, no `0x2131` framing, no token. The daemon kills `miio_client`, binds those
sockets, and answers:

- `_internal.hello` → `_internal.hellores`; the app then opens the stable "control"
  connection the daemon keeps.
- `local.status` → `cloud_connected`; `local.time` → epoch; `local.did` → 0.
- `_sync.gen_tmp_url_v3` / `gen_presigned_url_v3` / `batch_gen_room_up_url` →
  emulated upload URLs (see [Map Format](Map-Format)).

After the handshake, everything is standard MIOT: `get_properties`,
`set_properties`, and `action` by SIID/PIID/AIID. `MiCloudTcp` exports the handlers
(`handle_get_properties`, `handle_set_properties_by_siid`, …); the local side is
**unsigned**. The transport runs on blocking std threads, with 4 s timeouts for
normal calls and 25 s for slow map-mutating ones.

The stock-app relay also tries to reconnect in a `_internal.hello` storm; the
daemon answers it cheaply.

## SIID / PIID / AIID map

Authoritative schema for `xiaomi.vacuum.b108gl` (from the public miot-spec plus
RE). Services: vacuum (2), battery (3), alarm (4), physical-controls-locked (5),
vacuum-extend (6 — DND lives here), vacuum-map (7), brush/mop maintenance
(8/9/11), filter (10), language (14).

### Service 2 — vacuum (properties)

| PIID | name | notes |
|---|---|---|
| 1 | status | 1 standby, 2 charging, 3 charging-resume, 4 working, 5 paused, 6 returning, 7 remote, 8 full-charged, 9 mapping, 10 upgrading |
| 2 | fault | uint32 **bitmask** (see [Reverse Engineering](Reverse-Engineering#fault-bitmask-miot-22)) |
| 3 | sweep-mop-type | 1 sweep, 2 mop, 3 sweep+mop, 4 sweep-then-mop |
| 4 | sweep-type | 1 whole-home, 4 zone, 5 mapping, 6 return, 7 remote, 8 room, 9 custom |
| 5 / 6 | cleaning-area / cleaning-time | 0.01 m² / seconds |
| 8 | suction-level | 1 quiet, 2 standard, 3 strong, 4 max (**fan speed**) |
| 9 | mop-water-output-level | 0–3 |
| 11 / 12 | restricted-sweep-areas / restricted-walls | no-go zones / virtual walls |
| 19 | notice | `{"index":…,"notify":<code>}` — live announcement channel (0 = idle) |
| 20 / 21 | carpet-cleaning-method / carpet-discriminate | |

### Service 2 — vacuum (actions)

| AIID | name |
|---|---|
| 1 / 2 / 6 | start-sweep / stop-sweeping / pause-sweeping |
| 3 / 4 / 5 | start-only-sweep / start-mop / start-sweep-mop |
| 9 | set-zone (value `{"blocks_region":[x0,y0,…x3,y3]}`, 4 corners world-mm) |
| 11 | split-room |
| 12 | merge-rooms |
| 13 | start-vacuum-room-sweep (segment clean) |
| 14 | start-build-map (mapping pass) |

### Other services

- **3 battery**: 1 level, 2 charging-state, 3 voltage; a1 start-charge.
- **4 alarm**: 1 alarm, 2 volume (speaker volume).
- **6 vacuum-extend**: 3 dnd-switch, 4 dnd-time (encoded `(start_h<<24)|(start_m<<16)|(end_h<<8)|end_m`), 5 order-clean (timer schedule JSON), 6 locate; actions 2/13/14 remote-control, 3/4/5 timer CRUD.
- **7 vacuum-map**: 1 map-obj-name, 3 clean-record, 4 vacuum-position (`{"position":[x,y,ang]}`), 5 permanent-map (`{"map_array":[{map_name,obj_name,map_id}]}`), 6 permanent-map-id (active map, 0–10); actions 1 clean-permanent-map, 2 delete, 3 set-permanent-map (switch; `in` = `[{piid:6,value:id}]`), 4 save, 14 start-build-map; events map-notify, trajectory-notify.
- **14 language**: action 1 download-voice (`in` = `[{piid:1 lang},{piid:5 url},{piid:6 md5}]`), prop 3 download-status, 4 download-progress.

## Room / restriction edit formats

MIOT `action` values on service 2 are cJSON strings; coordinates are **integer mm**
in the active map's frame. From RE of `libsweep_iot.so` `MiCloudTcp` handlers:

- **a13 start-room-sweep** → `{"room":[ids…]}` (per-room clean; set PIID 4 = 8 first).
- **a11 split-room** → `{"split_point":[[x,y],[x,y]],"room_id":id}`.
- **a12 merge-rooms** → `{"merge_roomids":[ids…]}`.
- **p11 restricted-areas (no-go)** → `{"forbidden_regions":[{"fb_attr":a,"fb_point":[[x,y]…]}]}`.
- **p12 virtual-walls** → `{"restricted_walls":[{"wall_points":[[x,y],[x,y]]}]}`.
- **room config/name** → `{"room_attrs":[{room_name,clean_mode,fan_level,clean_times,water_level,mop_mode}]}`.

**Cloud-only gotcha:** `get-room-configs` (a8) / `get-zone-configs` (a7) return empty
cloud-free, and room names aren't in the bmap — so room names are stored
daemon-side.

### Firmware navigation limits (worth knowing)

- There is **no standalone go-to**: the firmware's goto-while-idle handler quits
  when idle. A rect/zone clean also **cannot navigate from the dock**
  ("relocation goto clean rects failed"), while a **room clean can** relocate to a
  distant room. GoToLocation is therefore implemented two-phase: room-clean to the
  target room, then a small zone clean once the robot is in the room.
- The robot's own **frame counter / sequence** and most live state come from the
  5 s poll; the app's push is unreliable.

## Token (for reference)

For the LAN `miio` path (not used by the local loopback approach): the device token
is at `/etc/sysconfig/miiot/device.token`, AES-128-CBC with key = MAC,
`-base64 -iter 100 -pbkdf2`, strip the `b108gltk=` prefix; python-miio wants it
hex-encoded. The loopback channel needs no token.

## MQTT / Home Assistant bridge

The daemon publishes Home-Assistant autodiscovery over your own MQTT broker (the
robot ↔ broker can be cross-subnet). The newer builds publish a full Valetudo HA
device (via Valetudo's HA autodiscovery) with live battery, state, controls,
fan/water presets and the map.

Earlier hand-rolled bridge details, still useful: schema = `state`; retained
discovery on `homeassistant/vacuum/<id>/config`; topics
`<prefix>/<id>/{state,command,set_fan_speed,attrs,avail}`;
start/pause/stop/return/locate → actions 2/1, 2/6, 2/2, 6/15, 6/6; fan presets →
set 2/8.

**HA gotcha:** modern Home Assistant removed `battery` from the MQTT vacuum
`supported_features` (valid: clean_spot, fan_speed, locate, pause, return_home,
send_command, start, status, stop). Declaring `battery` makes HA reject the whole
discovery — battery must be a **separate MQTT sensor** (device_class battery,
`value_template {{ value_json.battery_level }}` off the state topic).

## Security note

The HTTP API is on `0.0.0.0` and historically unauthenticated with permissive CORS
— a LAN drive-by could trigger movement. Treat the robot as a trusted-LAN device,
or add auth / bind restrictions as needed.
