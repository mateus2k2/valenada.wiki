# Reverse Engineering

Firmware, boot and root internals of the S20+ (`xiaomi.vacuum.b108gl`). For the
user-facing root walkthrough see [Rooting the S20+](Rooting-the-S20-Plus); this
page is the developer reference behind it.

## Platform

- **SoC** Amicro AM890 (model `arobot-r8`), ARMv7 3-core, `isolcpus=1` walls off
  one core for the realtime motor/SLAM load.
- **DRAM** 128 MiB (`memory <0x10000000 0x08000000>`); ~122 MB usable after the
  kernel reserve.
- **Storage** GD5F2GM7UE — WSON-8, 3.3 V, 256 MiB SPI-NAND. A/B dual-slot.
- **OS** Buildroot + BusyBox 1.31.1, kernel Linux `AROBOT` 4.19.123 armv7l.
  glibc 2.23 (hard-float). No python/node/bash/mosquitto/nc on-device.
- Confirmed on one retail unit, firmware bumped `0170` → `0208` by an OTA. Other
  board/firmware revisions may differ.

## The DCONSOLE root gate

One flag decides whether SSH, ADB and the serial console start at boot.
`/etc/init.d/S03env` sets `DCONSOLE=1` when **either**:

- `/etc/fwversion` is an **odd** number (dev builds — this unit's `0208` is even,
  so this shortcut doesn't apply), **or**
- `debug_console -m 0` prints `dconsole status: okay` (the flag is read from the
  `misc`/`factory` MTD partition; `debug_console -c 1` sets it).

With `DCONSOLE=1`, three things come up:

- **dropbear SSH** (`:22`) — `S50dropbear` exits early unless this flag or
  `/etc/sysconfig/sysmode` exists;
- **USB/network ADB** (`:5555`, `usbd.sh`);
- the Linux serial console on `console=ttyS1,115200` (a SoC UART — *not* the
  always-on motor-MCU console on the service header).

`root` has **no password** (`root::::::::` in shadow), shell `/bin/sh`.
`/etc/sysconfig` is a symlink to `/data/etc/sysconfig` (writable data UBIFS).

## The misc-partition root (confirmed method)

Root by injecting a param record into the **unsigned** `misc` partition — no rootfs
change, no re-signing, no bootloader bypass. Reversible by reflashing stock `misc`.

`misc` (NAND offset `0x100000`, 1 MiB) stores params in CRC-16-protected 128 KiB
mblocks, in two families:

- **EA51** (magic `0xea51869c`) — signed/static, holds `rsa-am:rsa-key`. Never touch.
- **DB32** (magic `0xdb327564`) — dynamic/writable, holds `ab-boot:param`.

Add a DB32 record with owner `debug`, key `console`, length 64, value
`[00 00 00 00 "okay" <pad to 64>]` to **both** writable mblocks (U-Boot rewrites
`ab-boot:param` each boot but preserves the others). Then `debug_console -m 0`
reports `dconsole status: okay` → `DCONSOLE=1`.

**The gotcha that bricked several early tries:** the record `type` must be **1**,
not 0. With `type 0` the firmware hits a memcpy bug (at `0x12d38`, `len=0`
because r2 isn't reloaded) and the value never lands.

Exact byte layout (mblock + record headers, CRC-16/BUYPASS polynomial, the
`phy_addr` check at `mblk[12:16]` for DB32, inner-CRC span `mblk[8:100]`,
data-CRC span `mblk[100:…]`, record HCRC span `rec[8:8+length+128]`) is
implemented in the root CLI — see the [CLI](CLI) page.

### What does NOT work

Rebuilding/re-signing the squashfs rootfs. The stock image has per-partition
320-byte signature footers (magic `05 B0 80 A7`); a rebuilt squashfs drops them and
the bootloader rejects it (robot doesn't boot — red main-PCB LED, white blinking
daughter LED). Reverting the rootfs region to the stock dump boots fine, which
confirms the flash process is sound and the *modified rootfs* was the failure.
**Modify only unsigned partitions** (`misc`, and the `/data` UBIFS which
bind-mounts over `/etc/*` anyway).

## Flash tooling

- **Programmer** CH341A works (full 256 MiB read ≈ 82 min, ~53 KB/s) but a CH347
  is the much faster, 3.3 V-native upgrade.
- **Software** SNANDer (Droid-MAX fork ≥ 1.7.9 — it knows GD5F2GM7UE). On Windows,
  bind the programmer to WinUSB with Zadig.
- **Wiring** (WSON → SPI): CS, MISO, MOSI, CLK, GND, and **tie WP#, HOLD# and VCC
  all to 3.3 V**. Never 5 V.
- Write **erase-before-write**, then read back and compare byte-for-byte — plain
  writes can hit ECC walls. A chunked erase→write→readback restore script is in
  the CLI's flashing folder.
- A stray wire tying WSON pins 7+8 to 3.3 V can intermittently short adjacent
  CLK/MOSI under socket pressure — a classic source of flaky dumps.

### Offline image analysis (WSL, no sudo)

Pure-python stack to carve the dump without root: `ubi_reader` + `lzallright` +
`zstandard` + `cryptography` (+ `--no-deps` to skip `python-lzo`), and
`PySquashfsImage` for the gzip squashfs via stdlib zlib. `ubireader_extract_images`
carves the UBI volumes; the rootfs volumes are squashfs.

## Process supervision + the watchdog

Services are run by a `daemon` supervisor (`daemon -S -w -D -d /etc/daemon.d/ -s
all -c start`, config `/etc/daemon.d/R*`): `app_server`, `hoslam`
(`demo_rplidar` — the SLAM engine, OOM-protected), `miiot_server`, `miiot_client`,
`res_monitor`.

**Hardware watchdog — do not freeze the supervisor.** `arobot-wdt` is a **16 s**
hardware watchdog on `/dev/watchdog0`, fed by a keepalive thread *inside* the
`daemon` supervisor process. `kill -STOP` on the supervisor stops the feed → the
robot hard-reboots at ~16 s. Never `SIGSTOP` it, and never hold any
watchdog-feeding path longer than 16 s.

**Safe way to stop/replace SLAM** (to take over the cameras or other devices): use
the supervisor's control socket as a client —

```sh
daemon -C ctl -s hoslam -c stop -t 5    # cleanly kills demo_rplidar, marks it stopped (no respawn)
daemon -C ctl -s hoslam -c start -t 5   # restarts it
```

The supervisor keeps running and feeding the watchdog, so there's no reboot
(verified holding >30 s). Service name `hoslam` comes from
`/etc/daemon.d/R51hoslam`.

## SLAM / the "LDS"

Despite the `demo_rplidar` process name, the sensor is a camera-based
**line-laser / structured-light** unit (lib `libline_laser.so`), not a spinning
RPLIDAR. SLAM holds `/dev/ttyS0`×3 + `/dev/ttyS5` + the MCU channel
`/dev/arobot-mesgctl-rp` + both triangulation cameras `/dev/video0` and
`/dev/video1`. It uses Google Cartographer under the `amicro` namespace. The laser
emitter is a GPIO toggled by `/bin/laser {on|off}` (`$GPIO_HOSLAM_RADAR_POWER`,
GPIO 76), but powering the GPIO alone does not project a visible line without
SLAM's radar-tty init. See [Camera](Camera) for the camera side.

## Fault bitmask (MIOT 2/2)

The MIOT `fault` property (SIID 2 / PIID 2, uint32) is a **bitmask**, logged by
firmware as `arobot_dev_property_update_fault : fault 0x%x`. Bit order (from
`wifi_app_server`'s 19-entry fault-name table, verified by RE):

```
0 coredump   1 upgrade   2 wifi        3 lds(laser)   4 edge_sensor  5 look_down(cliff)
6 imu        7 wheel     8 fan         9 main_brush  10 edge_brush  11 mop
12 water_pump 13 front_board(bumper) 14 lds_board 15 battery 16 charge 17 rtc
18 host_trapped(stuck)
```

Example observed value `0x4E20A` = a laser/LDS failure composite (robot speaks
"clean the lidar"); it toggles atomically to 0, i.e. one failure mode, not seven
independent faults. The daemon decodes this into a per-bit list plus a single
primary message and surfaces it as a Valetudo error. Motion is **hardware-gated**
by this fault — the robot ACKs move commands (code 0) but won't physically move
while faulted.

## sysmode (movement + factory)

`/data/etc/sysconfig/sysmode` controls operating mode. The robot will not move
under normal autonomous commands unless it is in a running sysmode; factory mode
is the file content `mi_factory`. (An observed "clean quits after ~2 min" was a
red herring — the real cause was an empty/placeholder map; a full quick-map that
builds + room-segments + saves makes cleans work. Not a hardware issue.)

## Map save IPC

Saving a map is internal to the SLAM pipeline and crosses four binaries over SysV
IPC (message queue + shared memory); the save is triggered from within
`demo_rplidar`. See [Map Format](Map-Format) for the on-disk and cloud-upload
formats.
