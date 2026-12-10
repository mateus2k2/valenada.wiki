# Xiaomi Robot Vacuum S20+ — rooted, cloud-free

Root the Xiaomi S20+ (`xiaomi.vacuum.b108gl`), cut the cloud, and run it on your LAN. A small Rust daemon on the robot serves a web UI, talks MQTT/Home Assistant, and renders the robot's own map. No app, no Xiaomi account, nothing leaving your network.

Everything here was worked out on one retail unit: SoC Amicro AM890, firmware `0208`. Other board or firmware revisions may differ — check before you write anything to flash.

## What you get

- **Root** — SSH and ADB on the LAN. Survives reboots and OTAs, fully reversible. No rootfs changes, no re-signing.
- **Local control** — start, stop, dock, clean a room, set fan/water, locate, read consumables and stats — all offline.
- **Home Assistant** — a vacuum entity with live state and controls, through your own MQTT broker.
- **Map** — the same processed map the app shows, decrypted and drawn in the web UI. Per-room clean, merge, rename.

## The catch

Rooting is a **hardware** job: you open the robot and read/write its SPI-NAND flash chip with a programmer. There's no software exploit. You can brick it, the warranty's gone, and you do it at your own risk. Take a full stock dump before you touch anything — it's your only way back.

For the record, cloud control is a dead end on this model. The cloud link is pinned to a hardware security chip (MJAC), so it can't be spoofed. Local control sidesteps it entirely, which is why that's the whole approach here.

## Start here

- **[Getting Started](Getting-Started)** — what you need and how the pieces fit.
- **[Rooting the S20+](Rooting-the-S20-Plus)** — the full walkthrough.
- **[How It Works](How-It-Works)** — why the cloud's a dead end, and the local way in.
- **[Local Control](Local-Control)** — the daemon, web UI, Home Assistant, map.
- **[Map](Map)** — how the app-quality map is captured and decrypted.
