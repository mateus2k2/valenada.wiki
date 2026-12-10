# Getting Started

Two halves: get a root shell on the robot, then run the local-control daemon on it. Stop after the first half if all you want is a shell.

## What you need

- The robot, opened up — a few screws and clips. Teardown photos are in the [rooting guide](Rooting-the-S20-Plus).
- A **3.3 V SPI-NAND programmer**. A CH341A works but is slow (a full read takes over an hour). A CH347 is cheap, fast and 3.3 V-native — get one if you can.
- A WSON-8 clip, or the willingness to desolder the chip.
- **SNANDer** (the Droid-MAX fork, ≥ 1.7.9 — it knows this chip). On Windows, bind the programmer to WinUSB with Zadig.
- Somewhere safe for the stock dump. It's your only way back from a brick.

## How rooting works, in one paragraph

One firmware flag (`DCONSOLE`) decides whether SSH, ADB and the serial console start at boot. It turns on when a specific param record — `debug:console = "okay"` — exists in the writable `misc` partition. That partition isn't signed, so you can add the record without re-signing anything. Dump the NAND, add the record, flash it back, and the robot boots with the doors open. Reflash the stock `misc` to undo it.

You never touch the signed rootfs or the bootloader. Doing so bricks boot, and there's no coming back without the stock dump.

## The flow

1. Dump the full NAND. Keep the file.
2. Patch the `misc` partition — one script does it.
3. Flash the patched image back; read it back and verify byte-for-byte.
4. Boot, connect over ADB, drop in your SSH key.
5. *(Optional)* Build and install the local-control daemon.

## Devices

- [Xiaomi Robot Vacuum S20+ (b108gl)](Rooting-the-S20-Plus)

One device so far. The method should carry to other AM890-based Xiaomi/Roborock units that use the same `misc`/`debug_console` scheme, but the chip and offsets here are what's confirmed — treat anything else as unverified until you've checked.
