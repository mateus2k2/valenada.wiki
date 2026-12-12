# Rooting the Xiaomi S20+ (b108gl)

The method: inject a debug-console param into the `misc` partition. It opens SSH (22) and ADB (5555) on the LAN at every boot, survives reboots and OTAs, and reverts by reflashing the stock `misc`.

This is a hardware root — you need read/write access to the SPI-NAND chip. Warranty's gone, bricking is real, keep your stock dump. Confirmed on SoC AM890, firmware `0208`; other revisions may differ.

## The chip

- **GD5F2GM7UE** — WSON-8 (8×6 mm), **3.3 V**, 256 MiB SPI-NAND. Never put 5 V on it.
- Wiring (WSON → SPI): CS, MISO, MOSI, CLK, GND — and tie **WP#, HOLD# and VCC all to 3.3 V**.
- Read: `SNANDer -r stock_dump.bin`. Write erase-before-write, then read back and compare — plain writes can hit ECC walls, so verify byte-for-byte.

## 1. Dump first

Read the whole 256 MiB NAND and save it. This is your restore image and your only way back from a brick. Don't skip it, don't overwrite it.

## 2. Patch the misc partition

`misc` (offset `0x100000`, 1 MiB) holds param records in two families: **EA51** (signed — never touch) and **DB32** (writable). You add one DB32 record, `debug:console = "okay"`, to both writable mblocks.

The gotcha that bricked several early tries: the record's **`type` must be 1**, not 0. With 0 the firmware hits a memcpy bug and the value never lands.

There's a self-contained, stdlib-only Python tool in the repo, `misc_toolkit.py`:

```sh
python3 misc_toolkit.py build-console-okay stock_dump.bin rooted_dump.bin
python3 misc_toolkit.py parse rooted_dump.bin   # confirm CRCs OK and debug/console present
```

The byte layout — mblock and record headers, the CRC-16/BUYPASS spans, the exact offsets — is documented in the tool itself (`misc_toolkit.py`).

## 3. Flash back and boot

1. Write `rooted_dump.bin` to the NAND — the full image, or just the 1 MiB `misc` at `0x100000`. Erase, write, read back, verify.
2. Reassemble and power on. It boots normally; SSH and ADB now start.
3. Find its IP (your router's DHCP leases, or over ADB).
4. Get a root shell and install your key:

```sh
adb connect <robot-ip>:5555
adb shell
mkdir -p /mnt/milog/.ssh
echo 'ssh-ed25519 AAAA... you@host' >> /mnt/milog/.ssh/authorized_keys
chmod 700 /mnt/milog/.ssh && chmod 600 /mnt/milog/.ssh/authorized_keys
```

`/mnt/milog` is root's home and sits on writable flash, so the key survives reboots and firmware updates. After that: `ssh root@<robot-ip>`.

## Don't

- Don't rebuild or re-sign the squashfs rootfs — it drops the signature footers and the bootloader rejects it. Install everything under `/data` or `/mnt`.
- Don't lose the stock dump.

## Photos and the full teardown

### Opening it up

![Robot opened up](images/desmonstar/0.jpg)

![Underside — the screws to remove (blue) and the internal debug connector (red)](images/desmonstar/3.jpg)

### The board

![Mainboard](images/desmonstar/1.jpg)

![Board detail](images/desmonstar/2.jpg)

![Board detail](images/desmonstar/4.jpg)

![Board overview](images/intenro/board-overview.jpg)

### Wiring and flashing the NAND

The programmer here is a cheap CH341A with a SOP8 test clip (3.3 V — never 5 V on this chip):

![CH341A programmer + SOP8 test clip](images/buy/Screenshot_248.jpg)

![Chip / clip wiring](images/intenro/IMG_20261102_152559033_HDR.jpg)

![Programming setup](images/intenro/IMG_20261102_152730561_HDR.jpg)

![Reflashing the patched image](images/setup/IMG_20261201_204955069_HDR.jpg)

### Debug connector (UART) pinout

![Debug connector pinout — L1–L8 / R1–R8](images/intenro/IMG_20261102_154214583_HDR-copy.jpg)

### Reference

- Flash datasheet: [GD5F2GM7UE — DS-00820, Rev 1.5 (PDF)](images/DS-00820-GD5F2GM7UE-Rev1.5.pdf)
- Early recon notes: [this gist](https://gist.github.com/breakneck-git/98b8c7abf4f74cddd9303271674e48b9)

All recovered teardown/flashing photos live in [`images/`](images/) in this wiki (buy listings, more setup shots, the bottom model label).

Next: [Local Control](Local-Control).
