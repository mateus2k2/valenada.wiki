# Zone cleaning & Go-to — investigation and why they were removed

Both **Go-to** and **Zone cleaning** were **removed** from the S20+ (`xiaomi.vacuum.b108gl`)
robot. Neither could be made to work reliably on this unit. This page records every
approach so the ground is not re-trodden. See also [Reverse Engineering](Reverse-Engineering)
and [MIOT and Local Control](MIOT-and-Local-Control).

## The core problem

Both features reduce to one firmware primitive: **`clean_rect` (SLAM command `0x32`)**,
reached through MIOT `siid2/aiid9` (`do_vacuum_set_block_region`). It takes a rectangle and
cleans it.

- **Go-to** has no dedicated primitive — it was a *tiny* `clean_rect` at the target point.
- **Zone cleaning** is a `clean_rect` over the drawn rectangle.

`clean_rect` only cleans a rectangle the robot **can already reach**. Started from the dock
(or far from the target) the firmware *accepts* the command (`code:0`) and then **aborts
during execution** with a "can't reach the area" fault — it will not relocate across the map
for a bare rect. Room cleaning (`start_room_sweep`, `aiid13`), by contrast, relocates fine.

## Attempt 1 — two-phase "relocate then rect"

If the target's room isn't the robot's current room, first start a **room clean** of that
room so the robot localises and drives there, then fire the `clean_rect` once inside.

- Wired this into zone cleaning (mirroring go-to): find the zone centre's segment; if the
  robot isn't in it, room-clean there, poll pose, then the rect.
- **Fixed a latent bug both shared:** they scanned `layer.pixels`, which `MapLayer::new`
  always leaves empty — pixel data lives in `compressed_pixels` (RLE `[x, y, count]` runs).
  The room lookup therefore always returned `None` and both silently used the direct
  (failing) path (so go-to's relocation had never actually fired). Fixed both to decode
  `compressed_pixels`.
- Coordinate scale: zone/go-to coord = `raw_pixel × 5`; `map.pixel_size = 5`;
  `cm / pixel_size` = the raw signed pixel that matches a segment's `compressed_pixels`.

**Result:** the relocate path fired, but the robot still did not reliably end up cleaning the
zone. Abandoned.

## Attempt 2 — the real navigate primitive, `goto_position`

Deep RE (Ghidra + live `strace`) to find a true "drive to a point" command.

**What exists:**

- The SLAM command channel is a **SysV message queue**, key `0x0E0007A1` (`ftok(path, 0x0e)`);
  `wifi_app_server` → `demo_rplidar`.
- `arobot_dev_slam_rp_cmd_goto_position` builds payload `[0x20][f32 x][f32 y][u32 flag]`
  (`transform_int_to_float = int16/10`), frames it via a helper as
  `[u32 len][0xAA][len+1][opcode=2][payload][checksum]`, and `msgsnd`s it with `mtype=1`. It
  also calls `map_update_grid_goto_position` → `grid_all_fz_update_request`.

**What was proven:**

- A crafted frame injected onto the queue **was received by `demo_rplidar` byte-for-byte**
  (`msgrcv = 21`). Framing, checksum, queue, delivery — all correct.
- **The robot never acted on it** — not from the dock, not mid-clean.
- `grid_all_fz_update_request` posts an **in-process** request rebuilt from in-process grid
  variables, so a pure external message can't supply the companion step.
- Running the **real `goto_position` in-process via ptrace** (which does the message *and* the
  grid update) also produced **no movement**.

**Conclusion:** `arobot_dev_slam_rp_cmd_goto_position` is **inert on this firmware build** — it
has no in-binary callers, and even a fully-correct in-process invocation produces no
navigation. SLAM's goto handler appears unimplemented or gated behind conditions not found.
`spot_clean` is not an alternative — it carries no coordinates (cleans in place).

## Why removed

A zone clean that silently accepts then aborts ("can't reach") is worse than absent — it
looks like it works and doesn't. Go-to had the same reach limitation and never-firing
relocation. The navigate primitive that would fix both is dead on this unit. Both were
unregistered from the robot and their modules deleted.

**"Send the robot to a room" still works** via the normal room clean (Map Segmentation →
`start_segment_action` with the segment id).

## If anyone revisits this

The open question is **why `demo_rplidar` ignores a well-formed `goto_position`**. Answering it
means reverse-engineering `demo_rplidar` itself (large, stripped; anchor on its `Goto:` log
strings and the `msgrcv` dispatch) to find the goto handler and its preconditions — large
effort, uncertain payoff.
