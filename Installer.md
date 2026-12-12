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

## Files installed

| path | purpose |
|---|---|
| `/data/rusttest/valetudo` | the daemon binary |
| `/data/rusttest/valetudo-ha.json` | config (web port, MQTT/HA) |
| `/data/rusttest/r8frame.ko` | camera frame-delivery kernel module |
| `/data/rusttest/vkeep` | V4L2 keep-streaming helper (docked camera mode) |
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
