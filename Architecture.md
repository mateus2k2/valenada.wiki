# Architecture

Valenada is a from-scratch, cloud-free reimplementation of Valetudo scoped to the
Xiaomi Robot Vacuum S20+ (`xiaomi.vacuum.b108gl`). It runs **on the robot** as a
single Rust binary: a web UI, an HTTP/JSON API, a Home-Assistant MQTT bridge, and
a map renderer — all talking to the robot's own control app over a local socket,
with nothing leaving the LAN.

Why a rewrite instead of stock Valetudo: the device has ~122 MB RAM. Stock
Valetudo self-exits when it would use more than 1/3 of system memory (~40 MB
here, below its normal >100 MB RSS), and the prebuilt `valetudo-armv7-lowmem`
OOM-kills itself on this board. A scoped static Rust binary idles at a few MB of
RSS — roughly 25× the headroom.

## Repository layout

```
src/crates/
  backend/     the daemon (package "valetudo")
    src/
      core/            robot trait, capability registry, state model, native timers
      robots/b108gl/   this robot's implementation
        capabilities/  one file per capability (fan, water, zone, dnd, …)
        transport.rs   MIOT loopback transport
        map.rs         bmap / map-object decode + render entities
        camera.rs      camera frame paths
        jpeg.rs        hand-rolled grayscale JPEG encoder
      webserver/       axum routers (robot, valetudo, mqtt, timers, …)
  frontend/    Leptos/WASM single-page app (Trunk build), embedded into the binary
  types/       shared Valetudo data types
cli/           per-robot NAND-root image tooling (see the CLI page)
install/       per-robot on-robot install / configuration
```

> **Naming:** the project is **Valenada**, but the daemon binary, its process name
> and its config/paths are still named `valetudo` (e.g. `/data/rusttest/valetudo`,
> `valetudo-ha.json`, `VALETUDO_CONFIG_PATH`) — a leftover of the Valetudo-port
> origin. So a `valetudo` process on the robot is Valenada.

## Robot-trait + capability model

The core defines a `ValetudoRobot` trait and a set of **capability** traits
(BasicControl, FanSpeedControl, WaterUsageControl, OperationModeControl,
MapSegmentation, MapSegmentEdit/Rename, MapReset, ZoneCleaning, GoToLocation,
CombinedVirtualRestrictions, DoNotDisturb, SpeakerVolume, SpeakerTest,
CarpetSensorModeControl, VoicePackManagement, WifiConfiguration, WifiScan, Quirks,
ConsumableMonitoring, CurrentStatistics, TotalStatistics, Locate,
ManualControl, MappingPass, MapSnapshot, …). Each capability registers an HTTP
router, so the Valetudo frontend talks to the same REST surface it expects.

A robot model implements the trait plus whichever capabilities its firmware
supports. The b108gl robot registers ~18 capabilities; adding another model is a
new `robots/<model>/` directory implementing the same traits. Vendor robot
drivers from upstream Valetudo are **not** reused — each supported robot gets its
own native implementation.

## MIOT loopback transport

On the robot, `wifi_app_server` (the C++ control app, class `MiCloudTcp`) is a TCP
**client** to `miio_client`'s two loopback servers `127.0.0.1:54322` and `:54323`.
`miio_client` is only the cloud relay. The traffic on those sockets is **plaintext
MIOT JSON-RPC** — raw JSON objects, no TLS, no `0x2131` framing, no token. Own the
sockets and you own the robot.

The daemon:
- kills the stock `miio_client` relay and **binds** `:54322`/`:54323` itself;
- answers the handshake (`_internal.hello` → `hellores`, `local.status
  cloud_connected`, `local.time`, `local.did 0`), keeping the stable "control"
  connection the app opens;
- then handles every `get_properties` / `set_properties` / `action` the app emits
  as MIOT by SIID/PIID/AIID (see [MIOT and Local Control](MIOT-and-Local-Control)).

The transport acts as a **server**; `wifi_app_server` connects to it. A light poller
reads status/battery/presets and faults every few seconds (the app's own push is
unreliable, so the poll is the authoritative state source), plus it absorbs
`properties_changed` deltas.

## Cloud is a dead end (why local is the only way)

The robot's OT cloud link is mutual TLS and the server certificate is verified
against the on-board **MJAC hardware security chip** (`mjac_get_root_cert`), not a
swappable CA store. Swapping every embedded CA in `miio_client` changed nothing
(TLS alert 42 `bad_certificate`). So the DNS-redirect + fake-cloud approach
(dummycloud / HttpDNS) cannot work on this model and was abandoned. The local
loopback IPC makes TLS/pinning/MJAC entirely moot.

To keep the cloud and OTAs quiet, the daemon bind-mounts `/etc/hosts` from a
writable copy that points the Xiaomi cloud/OTA endpoints (`ot.io.mi.com`,
`ott.io.mi.com`, `api.io.mi.com`) at `127.0.0.1` (bind-mount because the
rootfs is read-only). Blocking the cloud also stops cleans from stalling once
`_sync` map-object uploads are emulated (see [Map Format](Map-Format)).

## Build

Frontend (Leptos/WASM via Trunk), then the backend cross-compiled to the robot's
**ARMv7 / glibc 2.23** target with `cargo-zigbuild` (Zig supplies the old-glibc
sysroot). Done from WSL:

```sh
# frontend -> src/crates/frontend/dist (embedded into the binary)
(cd src/crates/frontend && trunk build --release)

# backend -> arm-unknown-linux-gnueabihf, glibc 2.23
export PATH="$HOME/zig:$PATH"
(cd src/crates/backend && \
 cargo zigbuild --release -p valetudo \
   --features embedded-frontend \
   --target arm-unknown-linux-gnueabihf.2.23)
# artifact: src/target/arm-unknown-linux-gnueabihf/release/valetudo (~5.4 MB)
```

`Trunk.toml` sets `filehash=false` so the embedded asset names are stable.

## Deploy

Deploy is `adb`-over-network (the robot appears as a fake Nexus_4, root uid 0;
SSH hangs headless, so adb is the reliable channel):

```sh
adb connect <robot-ip>:5555
adb push valetudo /data/rusttest/valetudo.new
adb shell 'cd /data/rusttest && mv valetudo.new valetudo && chmod +x valetudo && \
           killall -9 valetudo; sleep 3; sh /data/valetudo/launch.sh >/dev/null 2>&1 &'
```

Everything lives under **writable storage only** (`/data`, `/mnt`) — never the
signed read-only rootfs. Config is a JSON file at `/data/rusttest/valetudo-ha.json`
pointed to by `VALETUDO_CONFIG_PATH`; it holds the web port and the MQTT broker /
Home-Assistant settings. The web UI/API is served on `:8080`.

## Boot + persistence

A boot hook (`/mnt/ulog_debug/ulogdebug.conf`, sourced late by `S99ulog`) runs
`launch.sh` via `setsid` on every boot. `launch.sh` is failsafe (always exits 0,
never blocks boot), restores the SSH `authorized_keys` to root's home (which lives
on non-persistent log storage), bind-mounts the hosts file, optionally loads the
camera kernel module, and launches the daemon. The on-robot install procedure is
on the [Installer](Installer) page.
