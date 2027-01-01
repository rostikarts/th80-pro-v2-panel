# TH80 Pro V2 Control

![EPOMAKER TH80 Pro V2 with the clock, a campfire GIF and a mountain GIF on its screen](docs/img/keyboard.jpg)

Clock, GIFs, drawings, lighting and keys for the **EPOMAKER TH80 Pro V2** from your browser. No Windows needed, nothing to install.

**[Open the panel](https://rostikarts.github.io/th80-pro-v2-panel/)** (Chrome or Edge on a computer)

**[Опис українською](README.uk.md)**

![Main window: two pictures, clock and lighting](docs/img/main-en.png)

| Draw your own picture | Change the keys |
| --- | --- |
| ![Drawing window with frames and tools](docs/img/draw-en.png) | ![Keys tab with the keyboard layout](docs/img/keys-en.png) |

The vendor's tool for the screen of this keyboard is Windows-only. This is a single HTML page that talks to the keyboard over USB through [WebHID](https://developer.mozilla.org/docs/Web/API/WebHID_API).

## What it does

- **Clock:** syncs the time and date with your computer
- **Screen:** writes two pictures or GIFs, up to 116 frames together, and thins out longer ones evenly
- **Drawing:** brush, fill, shapes, text, several frames with a shadow of the previous one. You can also draw on top of a GIF and save the result to disk
- **Lighting:** effect, brightness, speed, colour, saturation (the same as `Fn+[` and `Fn+]`) and a few presets
- **Keys:** another action for any key, on its own or with Fn: a letter, a shortcut such as `⇧⌘4`, media, mouse or lighting. Every key can be put back to its default

## Read this before writing pictures

- **Both stored pictures are erased for good.** They cannot be read back from the keyboard, so keep your original files.
- **The clock digits could disappear on some firmware.** In firmware V0100 the code erases only the picture area, and on the one keyboard tested the clock survived. The author of [TH80 Bar](https://github.com/WendelJunior03/th80-bar) reports that his digits vanished after an upload. His description of the memory does not match V0100, so the firmware version probably matters.
- Syncing the time and changing the lighting or the keys do not touch picture memory.

Check the USB version of your keyboard first. On a Mac:

```bash
ioreg -p IOUSB -l -w0 | grep -E '"(USB Product Name|bcdDevice)"'
```

`bcdDevice = 256` next to `EPOMAKER TH80 Pro V2` means version 1.00, the one used here. It is a good sign, not proof: the vendor may not change this number in every release.

## How to use it

1. Set the switch on the keyboard to the **middle** position and plug in the USB cable. Bluetooth and the 2.4 GHz dongle will not work.
2. Close VIA and any vendor software.
3. Open [the page](https://rostikarts.github.io/th80-pro-v2-panel/) in **Chrome or Edge** on a computer. Safari and Firefox will not work.
4. Press **Connect** and pick the keyboard.
5. Before the first write, press **Sync time** and make sure every clock digit is visible.
6. Add one or two pictures, press **Write to keyboard** and confirm.

### Changing keys

Open the **Keys** tab, click a key on the picture, pick an action, add `⌘`, `⇧`, `⌥` or `⌃` if you need a shortcut, and press **Write this key**. The page reads the key back after writing. Changed keys are orange, and **Restore default** brings the original action back.

- **This part is new.** It follows the firmware code and the open VIA protocol, but has had little testing on a real keyboard. Press the key after writing to check it.
- Shortcuts with `⌘` alone are stored in the key itself. Most others go into the macro memory, which has 16 places. It cannot be read back, so **macros you recorded in VIA are replaced** the first time such a shortcut is written. The page asks first.
- In Mac mode the firmware turns media actions combined with Fn into F1-F12, so those are not offered there.

### Install it as an app

In Chrome open the menu (three dots), then **Cast, save, and share**, then **Install page as app**. It gets its own icon and window. It still needs Chrome on the computer and an internet connection to start.

Writing can take a few minutes. A large window stays on top the whole time, and the cable must stay plugged in:

![Write window: Do not unplug the keyboard, 26%](docs/img/writing-en.png)

The page refuses to write if the product name is not TH80 Pro V2, if two such keyboards are connected, or if the keyboard holds more frames than V0100 can. It cannot read the firmware version, so check that yourself. If a write is interrupted, the page says so the next time you connect.

You can also download `index.html` and open it from disk. Nothing is uploaded anywhere. The page goes online only if you drop a GIF onto it straight from a website.

## Tested on

One keyboard: TH80 Pro V2, USB `320f:5055`, version 1.00, macOS, Chrome 159. If it works on yours, or does not, please [open an issue](https://github.com/rostikarts/th80-pro-v2-panel/issues) with the report from **Diagnostics**.

The similarly named **TH80 V2 Pro** is a different keyboard and is not supported.

## Protocol notes

See [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Credits

- [th80-studio](https://github.com/Clouddios/th80-studio) by Clouddios (MIT): the original work on the TH80 Pro V2 protocol, which this page is based on
- [TH80 Bar](https://github.com/WendelJunior03/th80-bar) (MIT): a native macOS menu bar app, the idea of a drawing editor and a key editor, and the warning about the clock digits
- [th80screen-control](https://github.com/janatii/th80screen-control), [gmk87-node](https://github.com/codedgar/gmk87-node) and [GMK87Control](https://github.com/SrilalS/GMK87Control): cross-checks and effect names

Written with the help of Claude.

## Disclaimer

This is an unofficial project, not affiliated with or endorsed by EPOMAKER. It comes as is, without any warranty. The page writes settings and pictures to your keyboard, and **you use it at your own risk**: the authors are not liable for lost pictures or clock digits, a keyboard that stops working, or any other damage. The full terms are in the [MIT license](LICENSE).

EPOMAKER and TH80 are trademarks of their respective owners.
