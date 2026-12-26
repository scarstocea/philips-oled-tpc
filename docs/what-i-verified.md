# What I verified on my 65OLED873/12

On 9 October 2026 I was trying to get my TV to stop dimming the entire screen during dark scenes. I’d also seen it happen midway through a match in FIFA. Going back to the Xbox screen and resuming the game would bring the brightness back.

![Philips firmware screen with TPV Version TPM171E_R.107.001.143.000 and Model Name 65OLED873/12.](../assets/philips-65oled873-firmware.png)

The two lines to compare are `TPV Version` at the top and `Model Name` at the bottom. This is the TV I tested, not a list of compatible devices.

## What changed when I used the remote?

The factory menu let me switch `OLED TPC` from `Enable` to `Disable`. I checked the value again after turning the TV off and on. It had reverted.

I wasn’t sure at that point how much the menu change helped. The [two-pass comparison](../README.md) is how I’d suggest testing it on another TV. The dark scene I can vouch for was the one I replayed **after** changing the driver.

## Why did I end up changing the driver?

I sent the factory menu app to ChatGPT. I wanted to know what happened after I selected `Disable`. The app passed the request through MediaTek’s `libmtal.so`. We didn’t find an EEPROM save call in the function that set TPC. That alone didn’t tell me whether some other part of the TV saved the value.

When my TV starts up, it loads the display driver (`dtv_driver.ko`) from its boot image. The driver tells the panel whether to enable TPC. On my TV I changed that behaviour so the panel would get the instruction to disable it, regardless of what the menu remembered.

The patch changed one byte out of 13,285,104 in my unpacked driver. That’s the size of the driver, not the boot image. This isn’t a claim that the same change would work on a different TV or software version.

## What did I check afterwards?

| Check | What I observed |
| --- | --- |
| Running driver | The verification script reported `TPC_PATCH_VERIFIED`. That was the script’s own message. |
| Factory menu | `OLED TPC` showed `Disable`. |
| Manual restart | I checked again and it still showed `Disable`. |
| Playback | I replayed a dark scene where I remembered the TV dimming. The brightness stayed the same throughout. |

The included menu photo is from before the modification. I don’t have a photo here showing `Disable` after the restart.

I haven’t included a post-change FIFA result because I don’t have one to report. I also can’t tell you whether the change would survive a firmware update or how it’ll affect the panel over time.

For the full sequence, the one-byte patch and the back-up and flash notes, see [making the change stick](permanent-fix.md).

[Back to the remote test and risk notice](../README.md)
