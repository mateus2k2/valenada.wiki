# Local Control

With a root shell you can run the local-control daemon: a from-scratch Rust reimplementation of Valetudo, scoped to this one model. It serves a web UI, bridges to Home Assistant over MQTT, and renders the map — all on your LAN, no cloud.

(The stock prebuilt Valetudo doesn't fit; it runs out of memory on this 122 MB device. Hence the rewrite.)

## How control works

The robot's own app talks plaintext MIOT JSON-RPC to `miio_client` over loopback TCP (`:54322`/`:54323`) — `miio_client` is just the cloud relay. The daemon kills the relay, takes the socket, and speaks the same protocol. No auth, no TLS, no cloud. Start/stop/dock, room clean, fan and water levels, operation mode, locate, consumables, statistics — all of it rides that channel.

## Build it

The daemon cross-compiles to ARMv7 (glibc, hard-float). From `valetudo-rs/`:

```sh
(cd crates/frontend && trunk build --release)
cargo zigbuild --release -p valetudo \
  --features embedded-frontend \
  --target arm-unknown-linux-gnueabihf.2.23
```

You get one ~5 MB binary with the web UI baked in. It idles at about 5 MB of RAM.

Toolchain: Rust plus the `arm-unknown-linux-gnueabihf` target, `cargo-zigbuild` + Zig, and `trunk` for the frontend. See `valetudo-rs/README.md`.

## Install it

Copy the binary to the robot under `/data` (writable — never the rootfs):

```sh
scp target/arm-unknown-linux-gnueabihf/release/valetudo root@<robot-ip>:/data/rusttest/valetudo
```

The config is a JSON file pointed at by `VALETUDO_CONFIG_PATH`. Set the web port, turn off `blockExternalAccess` so you can reach it over the LAN, and — for Home Assistant — fill in your MQTT broker host and credentials. Then run it:

```sh
VALETUDO_CONFIG_PATH=/data/rusttest/valetudo.json setsid /data/rusttest/valetudo &
```

Open `http://<robot-ip>:8080/`.

## Start on boot

The root method already runs a boot hook. Point its launcher at the daemon so it comes up on every boot. Keep the launcher failsafe — always exit 0, never block boot, never touch the dropbear/SSH bits — so a bad config can't lock you out. A working launcher and config are in the repo's setup notes.

## Home Assistant

With MQTT configured, the daemon publishes Home Assistant autodiscovery: the robot shows up as a vacuum with live battery, state, controls, fan/water presets and the map. Point it at your broker — nothing goes through Xiaomi.

## Map

The processed map the robot would upload to the cloud is intercepted, decrypted and drawn in the web UI — rooms, furniture, dock, live pose. The room layer carries segment IDs, so per-room clean, merge and rename work. (The occupancy grid — the fine wall detail — is separately encrypted at rest and not drawn yet.)

Details: [docs/cloud-free-setup.md](https://github.com/mateus2k2/valenada/blob/master/docs/cloud-free-setup.md) and [docs/map-format.md](https://github.com/mateus2k2/valenada/blob/master/docs/map-format.md).
