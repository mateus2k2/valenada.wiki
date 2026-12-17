# Wi-Fi Recovery

Reconfigure the robot's Wi-Fi with **no SSH, no ADB, no cloud and no Mi-Home app** —
from any phone or laptop. Three ways all land on the same Valenada setup hotspot:

1. **Web app** — Settings → Connectivity → Wi-Fi → **Switch to setup hotspot (AP mode)**.
2. **The two physical buttons** — hold them for the stock Wi-Fi reset. Valenada
   intercepts it (via a `miiot_server.sh` wrapper, see [Installer](Installer)) and
   brings up its own hotspot instead of the Mi-Home `aw_ap001` flow.
3. **Factory reset / unprovisioned boot** — if the robot boots with no saved
   network, the hotspot starts automatically.

## Re-provisioning flow

1. The robot starts an **open** Wi-Fi network named **`Valenada-<last4>`** (the last
   four hex digits of its MAC) and serves the web UI at **`http://192.168.14.1:8080`**.
2. Join that network from your phone/laptop and open that address.
3. Scan / pick your network, enter the password, and apply.
4. The robot switches back to client mode and joins your network. Find its new IP
   from your router and reconnect to `http://<robot-ip>:8080/`.

## Safety

- The **saved Wi-Fi config is preserved** throughout — a reboot always returns the
  robot to its previous network.
- A **10-minute watchdog** auto-reverts to the previous network if you never finish
  re-provisioning, so the robot can't be stranded off the network.

## Backup first before a factory reset

A **full factory reset** may wipe `/data` — which is where Valenada lives (daemon,
SSH key, maps, configs, saved Wi-Fi). Back it up first:

```sh
uteis/backup/backup-robot.sh    # pulls /data off the robot to your machine
uteis/backup/restore-robot.sh   # puts it back
```

Run the backup before any reset that could clear `/data`, then restore afterwards.
