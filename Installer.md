# Installer

What has to be configured **on the robot** (after root) to run Valenada, and where
each piece lives. The repo's `install/` holds this per-robot, so flashing a baked
image or running the on-robot installer sets all of it up; adding a model is a new
`install/robots/<model>/`.

Everything below lives on **writable storage only** (`/data`, `/mnt`) — never the
signed read-only rootfs.

## Boot hook

`/mnt/ulog_debug/ulogdebug.conf` hijacks the config file that `/etc/init.d/S99ulog`
sources on every boot. It runs late (S99), as root, and is idempotent. Steps:

1. Restore the SSH `authorized_keys` to root's home (`/mnt/milog/.ssh/` — log
   storage, not preserved across reboots).
2. Restore `/data/etc/sysconfig/sysmode` if missing (keeps SSH passwordless) and
   the persistent dropbear host key.
3. Bind-mount `/data/etc/hosts` over `/etc/hosts` (cloud/OTA block).
4. *(optional)* `insmod` the camera kernel module (it self-checks the patch site,
   so a firmware change just makes `insmod` fail — never a boot loop).
5. Spawn `/data/valetudo/launch.sh` via `setsid`.

## Launcher

`/data/valetudo/launch.sh` must be **failsafe**: always exit 0, never block boot,
never touch the dropbear/SSH bits (so a bad config can't lock you out). It restores
the SSH key, loads the module, launches the daemon with
`VALETUDO_CONFIG_PATH=/data/rusttest/valetudo-ha.json`, and is idempotent
(don't double-launch).

Each boot it also:

- Bind-mounts the `miiot_server.sh` wrapper over the read-only
  `/usr/bin/miiot_server.sh`, so the two physical buttons' Wi-Fi reset enters
  Valenada's own setup hotspot instead of the stock Mi-Home `aw_ap001` flow (see
  [Wi-Fi Recovery](Wi-Fi-Recovery)). Bind-mounts don't survive a reboot, so this
  is re-applied every boot.
- Runs a **camera heal-reboot**: if the GC0406 sensor lost an i2c boot-probe race
  and `/dev/video0` never appeared, it reboots once to re-run the probe — guarded
  (boot window only, max 2 attempts) so a genuinely dead camera can never loop the
  robot.

## Files installed

| path | purpose |
|---|---|
| `/data/rusttest/valetudo` | the daemon binary |
| `/data/rusttest/valetudo-ha.json` | config (web port, MQTT/HA) |
| `/data/rusttest/r8frame.ko` | camera frame-delivery kernel module |
| `/data/rusttest/vkeep` | V4L2 keep-streaming helper (docked camera mode) |
| `/data/rusttest/valenada-ap.sh` | standalone Wi-Fi setup-hotspot bring-up (recovery fallback) |
| `/data/rusttest/miiot_server.sh` | wrapper that reroutes the two-button Wi-Fi reset to Valenada's hotspot |
| `/data/rusttest/miiot_server.orig.sh` | the stock `miiot_server.sh` (kept for pass-through) |
| `/data/rusttest/authorized_keys` | persistent SSH public key source |
| `/data/etc/hosts` | cloud/OTA redirect (bind-mounted over `/etc/hosts`) |
| `/mnt/ulog_debug/ulogdebug.conf` | the boot hook |
| `/data/valetudo/launch.sh` | the launcher |

## Deploy channel

`adb`-over-network is the reliable channel (the robot appears as root uid 0; SSH
hangs headless). Push to `/data`, swap the binary, restart via `launch.sh`:

```sh
adb connect <robot-ip>:5555
adb push valetudo /data/rusttest/valetudo.new
adb shell 'cd /data/rusttest && mv valetudo.new valetudo && chmod +x valetudo && \
           killall -9 valetudo; sleep 3; sh /data/valetudo/launch.sh >/dev/null 2>&1 &'
```

## SSH notes

- root is passwordless (via the `sysmode` file) — install a public key for stable
  SSH. Root's home is on non-persistent log storage, so the boot hook re-installs
  the key each boot.
- `/etc/dropbear` is a tmpfs symlink, so host keys regenerate each boot unless the
  boot hook restores a persistent one.
