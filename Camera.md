# Camera

The S20+ has two monochrome fisheye cameras used by the structured-light SLAM.
Valenada exposes them as a live MJPEG stream in the web UI. This page covers the
camera reverse-engineering and the `r8frame` kernel module that delivers frames.

## Hardware / driver

- Two **GalaxyCore GC0406** monochrome fisheye sensors (I²C `0-0021`, `1-0021`),
  sensor driver `arobot-gc0406.ko`.
- Capture/DMA controllers are **built into the kernel** (vmlinux), device-tree
  `video0@40056000` + `video1@40064000` = `arobot,r8-video`, fed by `arobot,r8-csi`
  + `arobot,r8-mipi`.
- V4L2 geometry (`VIDIOC_G_FMT`): `/dev/video0` = **680×380 GREY** (front),
  `/dev/video1` = **800×480 GREY** (side); 4 MMAP buffers each.
- `/dev/video0` MMIO base `0x40056000`, `/dev/video1` `0x40064000`. The controller's
  live-DMA-buffer physical address sits at register **`+0x10`** (`0x40056010` /
  `0x40064010`).

## CMA buffer layout

Both cameras' vb2-dma-contig capture buffers live in one fixed CMA reserved pool
at physical **`0x12400000`, size `0x400000` (4 MiB)** (DT
`reserved-memory/resion@12400000`, shared-dma-pool). Each GREY frame sits in its
own **page-aligned** buffer. Pitch: **cam0 `0x40000`**, **cam1 `0x5e000`**; frame
size = `w*h` bytes. Under SLAM both cameras allocate in the same pool, so absolute
offsets shift, but the pitch/page-alignment is fixed.

`/dev/mem` **can read** this pool (kernel 4.19 has no STRICT_DEVMEM block on it),
but **cannot read** the MMIO registers via `read()` (blocked) — `mmap` works for
both. The pool's kernel linear-map address is `__va(0x12400000) = 0xc2400000`.

## When frames flow

SLAM (`demo_rplidar`) owns the V4L2 devices and streams the cameras **only while
navigating**. Docked = cameras parked = DMA off = the CMA pool is a frozen last
frame. To get live frames while docked you must stop SLAM and stream the cameras
yourself (see "Active mode" below).

The cameras are low-light sensors with the exposure left at 0 by the firmware (see
"Exposure"); without light or the laser the raw feed is near-black.

## The `/dev/mem` tap (fallback path)

Before the kernel module, frames were read passively from `/dev/mem`:

- Read the CMA pool, find the freshest coherent frame of the requested width, JPEG
  it. A naive scan that read windows straddling the page-aligned buffers produced
  a one-row splice of two captures (tearing); the fix scans only page boundaries
  and picks a whole frame by variance (reject near-black), row-seam coherence at
  this width vs the other camera's width (reject wrong-width reads), and a minimum
  band brightness-step (reject cross-buffer splices).
- Speedup: read the controller's live-DMA register (`+0x10`, via `/dev/mem` mmap)
  to get the live buffer offset and evaluate only the ring neighbours instead of
  scanning the whole 4 MiB.

This path is kept as the fallback when the kernel module isn't loaded.

## The `r8frame` kernel module (frame delivery)

The proper path: a small out-of-tree kernel module hooks the camera IRQ and hands
userspace the exact completed frame — no `/dev/mem`, no scan, no tear-picking.

### Feasibility

Kernel 4.19.123, STRICT_KERNEL_RWX on, but: module loading enabled
(`modules_disabled=0`), unsigned modules allowed (`sig_enforce=N`),
`/proc/kallsyms` readable, and the module vermagic needs only to match the string
`4.19.123 SMP preempt mod_unload ARMv7 p2v8` (no `modversions`, so no per-symbol
CRCs). No kprobes/ftrace, so hooking is done by inline-patching one call site with
the kernel's own `patch_text`.

### The hook point (RE)

In the extracted `vmlinux` (base `0xc0008000`; extract from flash: the kernel is a
gzip stream inside the active `system` partition), `arobot_video_interrupt`
(`0xc0389970`) is the per-camera DMA-done IRQ. At **`0xc0389bcc`** it does
`bl vb2_buffer_done` (instruction `0xebffe689` → `0xc03835f8`), right after
incrementing a per-camera frame counter at `[cam_ctx + 0x484]`.

Rather than patch `vb2_buffer_done` itself (global, needs prologue relocation and
queue filtering), the module **inline-patches only that one `bl`** to call a hook,
which records the event and tail-calls the real `vb2_buffer_done`. The call site
is camera-only by construction, so no filtering is needed.

Key addresses (this firmware):

| symbol | address |
|---|---|
| call site (`bl vb2_buffer_done`) | `0xc0389bcc` (orig `0xebffe689`) |
| `vb2_buffer_done` | `0xc03835f8` |
| `patch_text(addr, insn)` | `0xc010d0fc` (RO-aware, stop_machine) |
| `vb2_plane_vaddr(vb, plane)` | `0xc0382eb0` |

ARM `bl` encoding: `0xEB000000 | (((tgt - (cs + 8)) >> 2) & 0xFFFFFF)`. The module
loads at `0xbf3xxxxx`, within the ±32 MB `bl` reach of the call site.

### Per-camera identity

In the hook, `vb->vb2_queue` is at offset 0 of the `vb2_buffer`. Each camera's
`vb2_queue` is resolved at load from the platform device:
`dev_get_drvdata(platform_dev) + 0x348` (verified live — not `-0x2cc`, which was an
early wrong guess that also broke a counter-read attempt).

### Frame copy + userspace interface

`vb2_plane_vaddr(vb, 0)` returns the completed buffer's kernel address (the CMA
linear-map, e.g. `0xc2400000`, cycling per buffer — not NULL on this build). The
hook `memcpy`s the exact completed frame into a per-camera **double buffer** and
wakes pollers. Userspace:

- `/dev/r8frame` — `write` one byte (camera index 0/1) to select; `poll()` wakes
  on every completed frame; `read()` returns the raw GREY frame (`w*h` bytes) in
  **one `read()` syscall** (small-chunk readers get `-EINVAL`).
- Per-open state is packed into `file->private_data` (camera in bit 0, sequence in
  bits 1–31) to avoid `kzalloc`, whose constant-size slab path (`kmem_cache_alloc_trace`)
  isn't exported on this kernel; frame buffers use `vzalloc`/`vfree`.

### Gotchas

- The module loads **`[permanent]`** (can't `rmmod` — a `struct module` layout
  mismatch vs the robot's real config). A reboot cleanly restores the patched call
  site from flash, and `adbd` auto-starts (`/etc/init.d/S30usb`), so iterate by
  rebooting.
- Boot-load it from `launch.sh` with `insmod`. It **sanity-checks the patch site**
  against the known original instruction and refuses with `-EINVAL` on any firmware
  change, so a failed `insmod` can never loop boot.

### Build

Build in WSL against a linux-4.19.123 tree configured to the robot's vermagic
(`multi_v7_defconfig` + `MODULE_UNLOAD`, `SMP`, `PREEMPT`, `ARM_PATCH_PHYS_VIRT`,
`CPU_V7`, no `MODVERSIONS`), cross `arm-linux-gnueabi-`. A modern host gcc builds it
with only warnings.

## Exposure (the "too dark" fix)

Enumerating the sensor's V4L2 controls (`VIDIOC_QUERYCTRL`) shows user-class
controls only:

| control | id | range | firmware default |
|---|---|---|---|
| Brightness | `0x00980900` | 0–1023 | ~3 |
| Exposure | `0x00980911` | 0–4095 | **0** |
| Gain | `0x00980913` | 0–480 | 50–120 |
| Autobrightness | `0x00980920` | 0–1 | **1 (on)** |

The firmware leaves **Exposure at 0** with **Autobrightness on**, pinning the
sensor nearly closed — the root cause of the black feed. The daemon sets
`AUTOBRIGHTNESS=0`, then `EXPOSURE`/`GAIN` via `ioctl(VIDIOC_S_CTRL)`
(`0xC008561C`) on both cameras at stream start and every few seconds. Exposure/gain
are tunable via the stream URL (`?exp=&gain=`). Raising exposure takes the sensor
max from ~2 to ~255 (limited then only by actual room light).

## Active mode (docked viewing)

Because SLAM parks the cameras while docked and keeps resetting exposure, a stream
viewer **takes the cameras over**: the daemon stops SLAM
(`daemon -C ctl -s hoslam -c stop`) and runs `vkeep` (a tiny V4L2 streamer that
keeps the DMA cycling), which makes the hook deliver frames; an RAII guard restores
SLAM on disconnect. The camera only lives on the manual-control page, so the user
isn't auto-cleaning when this happens. There's a ~8 s startup delay while SLAM
stops and `vkeep` starts.

## JPEG encoding (AAN fast DCT)

There is no hardware JPEG/VPU encoder exposed, so frames are encoded in software
by a hand-rolled, zero-dependency baseline grayscale JPEG encoder (`jpeg.rs`). The
original naive separable float DCT (~1024 multiplies/block) was ~120 ms/frame on
this ARM and was the whole bottleneck. Replacing it with the **AAN fast DCT**
(libjpeg `jfdctflt`: ~6 multiplies per 1-D pass, AAN scale factors folded into the
reciprocal quant divisors `1/(q·AAN[u]·AAN[v]·8)`) cut encoding to ~50 ms (~2.4×).
Frame acquisition via the kernel module is ~2 ms, so the encode is now the limit;
further speed would come from an integer fixed-point DCT or downscaling.

Frame post-processing (`finish`): optional box-average downscale → an auto-stretch
that trims 0.5 % off the bottom and 4 % off the top (the asymmetric top trim ignores
the bright structured-light streak so the real scene stretches up) and skips
stretching when the dynamic range is tiny (prevents amplifying sensor noise into
static) → optional gamma → JPEG. The stream skips near-blank frames (the cameras
alternate a lit frame with a blank structured-light-pulse frame) but sends one
anyway every ~8th so a dark scene still updates instead of freezing.
