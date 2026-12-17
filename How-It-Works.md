# How It Works

Two problems: get root (see [Rooting the S20+](Rooting-the-S20-Plus)), then control the robot without the cloud. This is the second part — why the obvious approach fails, and what works instead.

## The cloud is a dead end

The robot's cloud link is mutual TLS, and the server certificate is checked against the **MJAC hardware security chip** on the board — not a swappable CA store. You can't present your own cert, so the usual DNS-redirect + fake-cloud trick (dummycloud, HttpDNS) can't work here. It was tried and abandoned.

## The way in is local

On the robot, `miio_client` is only a relay. The real control app, `wifi_app_server`, talks **plaintext MIOT JSON-RPC over loopback** (`127.0.0.1:54322` / `:54323`). Nothing on that socket is encrypted, pinned, or cloud-dependent. Own the socket and you own the robot — no token, no TLS, no MJAC.

The daemon kills the stock relay, binds those two sockets, and answers the handshake. After that every `get_properties` / `set_properties` / `action` the app emits is handled locally: start/stop/dock, room clean, fan and water, locate, consumables, and so on.

## What the daemon does

- Takes the loopback control sockets and speaks MIOT to the app.
- Serves the web UI + API at `http://<robot-ip>:8080/`.
- Bridges to your MQTT broker in the shape Home Assistant expects.
- Blocks the real cloud with an `/etc/hosts` bind-mount sending the Xiaomi cloud/OTA endpoints (`ot.io.mi.com`, `ott.io.mi.com`, `api.io.mi.com`) to `127.0.0.1` (bind-mount, because the rootfs is read-only).
- Captures and renders the map (below).

See [Local Control](Local-Control) to build and install it.

## The map

During a clean the app uploads a processed, app-quality map to Xiaomi's cloud — segmented rooms, furniture, dock. It asks for an upload URL, then HTTP-PUTs the map there. The daemon answers that request with *its own* URL and catches the PUT. Emulating this also stops cleans from stalling once the cloud is blocked. The captured object is `AES-128-CBC(zlib(JSON))` — decrypt it and you have the rooms, the grid, the dock and room names. Details in [Map](Map).

## Running on so little RAM

The device has ~122 MB, and the stock prebuilt Valetudo runs out of memory on it. So the daemon is a from-scratch Rust reimplementation scoped to this one model — a single ~5 MB binary that idles around 5 MB of RAM, cross-compiled to the robot's ARMv7 / glibc 2.23 target.
