# Philips 65OLED873/12: testing OLED TPC when the screen dims

My Philips OLED would dim the whole picture during scenes where the contrast didn’t change much. In dark scenes I’d end up not seeing almost anything.

If that sounds familiar, here’s how to check whether disabling `OLED_TPC` makes a difference. All you need for this test is the remote. On my TV the setting went back to `Enable` after a restart.

There are two parts here. **Part 1** is a safe test you can do with the remote in a
minute. **Part 2** is what I did to make it stick for good — changing the TV's display
driver — and it can brick your TV. Most people want Part 1. The longer story is [on my
blog](https://scar.st/2026/10/09/philips-65oled873-dimming/).

This repository is documentation and photos only. It does not include any firmware, the
display driver, a patch or an installer.

> [!WARNING]
> **Before you open the factory menu:** Disabling TPC may increase the risk of permanent burn-in. Changing the wrong factory setting or installing incompatible firmware can leave your TV unable to start (bricked). It may need professional repair or replacement. Don’t proceed if you’re not prepared to accept that risk.
>
> I’ve tested this on one TV. Yours might behave differently even if the model and firmware match. Don’t copy other settings from my photos. Don’t assume restarting the TV will undo a change you made elsewhere in that menu.

## Is this the same TV?

| What I checked | On my TV |
| --- | --- |
| Model | Philips `65OLED873/12` (European version) |
| Firmware | `TPM171E_R.107.001.143.000` |
| Android | `8.0.0` |
| Factory menu | `63. OLED TPC`, originally `Enable` |

[See the model and firmware on my TV](assets/philips-65oled873-firmware.png). I haven’t tested other models or firmware versions.

## Part 1 — try the same scene twice

1. **Watch the scene first.** Play a scene where the screen usually dims. Note the starting timestamp and the point where it gets dim. Keep the input, picture mode and room lighting the same for the second run.
2. **Open the factory menu.** On the remote, press `Home -> 1 -> 9 -> 9 -> 9 -> Back` in sequence.
3. **Find the name, not just the number.** Look for `OLED TPC` between `OLED CPC` and `OLED LEA`. I’ve called it `OLED_TPC` in my notes. On my screen it has a space. If the label’s missing, the options look different or it’s already disabled, exit without changing anything.
4. **Note the original value.** Mine was `Enable`. Change only `OLED TPC` to `Disable`. Select [`EXIT_FACTORY`](assets/philips-65oled873-exit-factory.png) and press `OK`. Leave the TV on.
5. **Replay the scene from the same point.** Let it run past the timestamp you noted without opening any menus. Just bringing up a menu was enough to restore brightness when I was playing FIFA, so a brighter picture right after you close the menu doesn’t tell you much.

![Factory menu before the change: row 63, OLED TPC, reads Enable between OLED CPC and OLED LEA.](assets/philips-65oled873-oled-tpc.png)

The photo shows the **original** setting. I left `OLED CPC` and `OLED LEA` alone.

## What did you see?

| Result | What I’d do next |
| --- | --- |
| The screen still dims at the same point | Put the original value back. This test hasn’t shown that TPC caused the dimming. |
| The scene stays visible | Restart the TV and check the value again. Record what you see before touching it. |
| The setting went back to `Enable` | That’s what happened on mine. The menu change was temporary. |
| It still says `Disable` | Replay the scene again. One restart tells you what happened on this firmware, not what’ll happen after an update. |

**To undo the menu test:** open the same menu, restore the value you wrote down for `OLED TPC`, select `EXIT_FACTORY` and press `OK`. Reopen the menu to check the value. This only reverses the menu change. It won’t undo a firmware modification. If the TV won’t start or you’re unsure what changed, stop and contact Philips or a qualified TV repair technician.

## Part 2 — making it permanent (advanced, can brick your TV)

The menu test forgets itself on every restart. To stop the dimming for good I changed one
byte in the TV's display driver so it always keeps TPC off. This is the dangerous part:
writing to the boot partition can leave the TV unable to start, and it voids your warranty.

The full account — finding the switch in the driver, the exact one-byte patch, and the
back-up and flash commands I used — is in **[making the change stick](docs/permanent-fix.md)**.
It deliberately leaves out the firmware, the root step and the Philips files; you work from
the copies on your own TV. It's a map, not a push-button recipe. If you can't fill in the
gaps yourself, that's the sign to stop at Part 1.

## Share a result

If you’ve tried this, use **Issues -> New issue -> Dimming test report**. If you prefer, [copy the short report template](docs/test-report.md). I’d also like to hear from you if it didn’t help. Please include the full model number (including the suffix), the software version and what happened after restarting. Don’t upload logs, backups, firmware, serial numbers or photos of your network settings.

## Disclaimer

This is an unofficial account of my own experience. It isn’t a Philips or TP Vision service guide. I’m sharing these notes as is, without any warranty that they’re accurate for your TV, safe for your panel or fit for a particular purpose. You decide whether to try them and you do so at your own risk.

To the extent permitted by applicable law, I accept no liability for damage, loss of use, burn-in, data loss, repair or replacement costs arising from use of this material. Nothing here excludes rights or liability that can’t legally be excluded.
