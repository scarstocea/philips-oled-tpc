# Making the change stick: what I did on my own TV

The [remote-control test](../README.md) only lasts until you turn the TV off. To stop
the dimming for good, I changed one byte in the TV's display driver so it always tells
the panel to keep TPC off. This page is an account of what I did and the details I'd
want if I were doing it again. **It is not a copy-and-paste recipe.**

> [!CAUTION]
> This is the dangerous part. Writing to a TV's boot partition can leave it unable to
> start (bricked), and that may mean a paid repair or a new TV. It almost certainly voids
> your warranty, and disabling TPC may increase the risk of permanent burn-in. I did this
> on one specific TV and I'm not providing the pieces that actually write to it. If you're
> not ready to lose the TV, stop here and use the remote-control test instead.

## What this page does and doesn't include

To keep it to my own work, and to avoid handing out either someone else's software or a
ready-made way to brick a TV, this repository **does not** include:

- Any Philips or MediaTek file — the display driver, `libmtal.so`, the boot image, the
  bootloader or the recovery image. These aren't mine to share. You work from the copies
  already on your own TV, or from the matching firmware archive.
- The temporary-root step. Getting a root shell on the TV is the part I'm least
  comfortable publishing. It's adapted, for this exact model, from
  [yath/tpm171e](https://github.com/yath/tpm171e) (`getroot.c`, `loader.go`). Read that
  project and understand it before you try anything.
- The flash command itself, or any script that writes to a partition.

So this is the map, not the keys. If you can't reconstruct the missing steps yourself
from the references below, that's the signal that this fix isn't for you yet.

## The TV I did this on

Everything here is specific to one set of numbers. If any of yours differ, nothing below
applies, and a driver built for another panel or build is exactly how TVs get bricked.

| | |
| --- | --- |
| Model | `65OLED873/12` |
| Firmware | `TPM171E_R.107.001.143.000` |
| Build fingerprint | `Philips/PH7M_EU_5596/PH7M_EU_5596:8.0.0/OC/4718:user/release-keys` |
| Chip | MediaTek `mt5891`, ARMv7 |
| Driver | `/dtv_driver.ko` in the boot ramdisk |

## How it went

1. **Connect over ADB.** The connection loop and the "unauthorized with no dialog"
   problem are covered in the [blog post](https://scar.st/2026/10/09/philips-65oled873-dimming/).
   Everything after this assumes `adb` reaches the TV.

2. **Find out what the menu setting actually does.** I pulled the factory-menu app and
   `libmtal.so` off the TV and read them. Changing `OLED TPC` sends a request through
   MediaTek's `/dev/mtal` (`MTDRVCUST_dcustom_cust_spec_set`). That path never writes the
   value to storage, which is why it forgets after a restart.

3. **Find where the panel is actually told.** The driver that runs the panel,
   `dtv_driver.ko`, has its own TPC control. The function
   `pqdrivers_oledtcon_ctrl_EnableTPC` is called from `pqdrivers_oledtcon_ctrl_turnOn`
   and `updateOLEDControlListener` at startup. That's the real switch, so that's what I
   changed.

4. **Get the matching original driver and confirm it.** I took the driver from the
   archived firmware for this exact build (the boot-ramdisk copy and the filesystem copy
   are byte-for-byte identical). I used the format and keys from
   [theubusu/unixtract](https://github.com/theubusu/unixtract) to unpack it. The one I
   worked from has this hash, and I'd refuse to touch anything else:

   ```text
   sha256  7c9beee7c57ce276357eb4ee8a031ea3c8e5eebd42230df5b073ae557633bea9  dtv_driver.ko (original)
   ```

5. **The change: one byte.** In `EnableTPC`, the requested state is forced to off. In ARM
   terms, `mov r5, r0` becomes `mov r5, #0`.

   ```text
   file offset   0x60b6cc
   before        00 50 a0 e1
   after         00 50 a0 e3
   result hash   sha256  4825b1b9ffcaafc11fb80883d96c1f6d07e81c06f660a66dec8644337337d7cc
   ```

   That's the whole patch: one byte of a 13,285,104-byte file. I verified the before-bytes
   and both hashes before and after, and that exactly one byte differed. I'm not shipping a
   script that does it — if you can't make this edit and check it yourself, don't flash it.

6. **Back up first.** All of this is from a temporary root shell on the TV (see the yath
   project above — I'm not reproducing the root step here). Before touching anything, check
   you're pointing at the right partition, then read the whole thing off and keep a copy on
   your computer.

   ```sh
   # as root, on the TV. On mine the boot partition was /dev/mmcblk0p5.
   cat /proc/partinfo | grep boot          # confirm which mmcblk0pN is labelled "boot"
   cat /sys/class/block/mmcblk0p5/size      # expect 40960 (× 512 B = 20 MiB)
   dd if=/dev/mmcblk0p5 bs=8 count=1        # expect it to start with ANDROID!
   dd if=/dev/mmcblk0p5 of=/data/local/tmp/boot-original.img bs=1M
   sha256sum /dev/mmcblk0p5 /data/local/tmp/boot-original.img   # the two hashes must match
   ```

   Pull `boot-original.img` to your computer and **keep it somewhere safe off the TV**. It is
   your only way back if the flash goes wrong. Everything below assumes these checks passed
   and the two hashes matched.

7. **Patch the driver inside the image, then flash it back.** The driver lives as
   `/dtv_driver.ko` in the boot ramdisk, so you unpack the boot image, replace that one byte
   (step 5) in the driver, repack, and write the result back:

   ```sh
   # on your computer: unpack, patch the single byte in dtv_driver.ko, repack.
   # use the same boot-image tools you used to read it; the one byte is at the
   # file offset in step 5, and only that byte changes.

   # then, as root on the TV, with the patched image pushed to /data/local/tmp:
   sha256sum /data/local/tmp/boot-patched.img       # sanity-check it's the file you built
   dd if=/data/local/tmp/boot-patched.img of=/dev/mmcblk0p5 bs=1M
   sync
   ```

   > [!CAUTION]
   > The `dd ... of=/dev/mmcblk0p5` line is the one that can brick the TV. Writing the wrong
   > file, the wrong partition, or an image built for another TV can leave it dead. Only run
   > it if every check above passed and you have the untouched `boot-original.img` saved
   > elsewhere. To undo the change, flash that original back the same way.

   I'm not shipping the unpack/repack step as a script on purpose — if you can't do that part
   and verify the one-byte change yourself, you shouldn't be running the `dd` that writes it.

8. **Check it held.** After flashing, the factory menu showed `OLED TPC` as `Disable`, and
   it stayed `Disable` through a manual restart and a cold boot. I replayed a dark scene
   where the TV used to dim and the brightness held. I can't tell you how it behaves over
   years, after a firmware update, or on standby/wake — those you'd have to watch yourself.

## If it goes wrong

Restore the boot image you backed up in step 6. If the TV won't start and you don't have a
working backup, stop and talk to Philips or a TV repair technician. Don't flash a boot
image from another TV or build to try to recover — that's how a fixable problem becomes a
dead TV.

## Credits

The ADB connection trick, the temporary-root approach and the symbol-lookup method all come
from [yath/tpm171e](https://github.com/yath/tpm171e), a public project for this family of
TVs. Firmware unpacking follows [theubusu/unixtract](https://github.com/theubusu/unixtract).
This page is my notes on applying their work to my own set; it isn't endorsed by them,
Philips or TP Vision.
