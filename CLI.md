# CLI

The repo ships tooling to root a stock robot and build a ready-to-flash image. The
layout is **per-robot model** — common codecs/flows shared, each model's specifics
(root method, partition offsets, system-file changes) in its own folder — so adding
a model is a new folder implementing the common interface. For the on-robot setup
side see [Installer](Installer).

## What it does

### Root-image producer (b108gl)

Turns a stock NAND dump into a **rooted** one by injecting a single
`debug:console = "okay"` param record into the writable `misc` partition. No rootfs
change, no re-signing, no bootloader bypass; reversible by reflashing stock `misc`.

```sh
# inspect a dump (validates every misc mblock + record)
<cli> parse stock_dump.bin

# produce the rooted image (self-checks before finishing)
<cli> build stock_dump.bin rooted_dump.bin
```

`build` refuses to overwrite its output, re-parses the image it wrote, and aborts
if any CRC is wrong or the console record didn't land — so a bad image never
reaches the flasher. The `misc` byte layout (mblock + record headers, CRC-16/BUYPASS
spans, the `type` must be 1 gotcha) is documented in
[Reverse Engineering](Reverse-Engineering#the-misc-partition-root-confirmed-method).
The CLI (Node) and the original Python reference produce byte-identical images.

### Installing Valenada

The CLI **roots** the robot — it does not bake Valenada into the image. Once the
rooted dump is flashed and you have a shell, Valenada itself (daemon binary, boot
hook, launcher, SSH key, camera kernel module) is installed into the writable
`/data` region over ADB/SSH — see [Installer](Installer). The signed rootfs is
never touched; only the unsigned `misc` (for root) and the writable UBIFS `/data`
(for Valenada) are modified.

## Flashing

Writing the image back with SNANDer + a CH341A/CH347:

- a restore script writes the full image in verified 1 MiB pieces (erase → write →
  read back), skipping already-matching pieces and recovering from the CH341A's
  link drops;
- a detect loop polls the programmer once a second while you seat the chip clip;
- recovery notes cover what goes wrong on this chip (ECC errors from writing
  without erasing first, 3.3 V-vs-5 V link instability).

You supply `SNANDer.exe` (Droid-MAX fork ≥ 1.7.9) and Zadig yourself. Wiring and
chip details are on [Rooting the S20+](Rooting-the-S20-Plus).

## Recon (pre-shell UART)

Tools for finding and reading the debug UART before you have a shell — measure the
real byte-rate across bauds (a live UART scales with baud, noise doesn't), decode a
line while probing pins, tail a boot log, loopback-test the adapter, and a CLAHE /
flat-field enhancer for reading the flash chip's part markings.

Run `setup_env.sh` once to create a local `.venv` with pyserial (the serial
scripts assume the adapter is `/dev/ttyUSB0`); the enhancer additionally needs
OpenCV + NumPy, installed separately. The shell scripts locate themselves, so
you can run them from any directory — the venv and `logs/` are created alongside
the scripts.

## Token extractor

A helper to log in to the Xiaomi cloud and list every device on the account with
its **miio token**, local IP, MAC, model and (for BLE devices) beacon key — for the
cloud-token control path (e.g. Home Assistant's `xiaomi_miio`), or to seed a token
before rooting. **Not** needed for the local loopback daemon, which is
unauthenticated.

It supports password or QR-code login (handling captcha and email 2FA), and a
non-interactive mode (`-ni -u <user> -p <pass>`) that can write the results to
JSON with `-o`. The output contains live device tokens — keep it secret and don't
commit it. It bundles Piotr Machowski's
[Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor).
