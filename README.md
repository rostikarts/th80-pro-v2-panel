# EPOMAKER TH80 Pro V2 Control

<h2 align="center"><a href="https://rostikarts.github.io/th80-pro-v2-panel/#en">➜ Open the keyboard settings page</a></h2>
<p align="center"><a href="https://rostikarts.github.io/th80-pro-v2-panel/#en">rostikarts.github.io/th80-pro-v2-panel</a><br>Chrome or Edge on macOS or Windows, keyboard connected by USB cable</p>

![macOS and Windows](https://img.shields.io/badge/macOS_%7C_Windows-22252a)
![Chrome and Edge](https://img.shields.io/badge/Chrome_%7C_Edge-22252a)
[![License: MIT](https://img.shields.io/badge/License-MIT-2c7a4b)](LICENSE)

**English** | [Українська](README.uk.md)

![EPOMAKER TH80 Pro V2 with the clock, a campfire GIF and a mountain GIF on its screen](docs/img/keyboard.jpg)

An unofficial browser app for the **EPOMAKER TH80 Pro V2** mechanical keyboard. It controls the clock, pictures on the built-in screen, lighting and key assignments over USB. There is no driver to install: it is one HTML file that uses [WebHID](https://developer.mozilla.org/docs/Web/API/WebHID_API).

The vendor's tool for the screen is Windows-only. This one is made for both macOS and Windows.

> [!WARNING]
> Writing pictures permanently erases the two pictures stored in the keyboard. On firmware other than V0100 the clock digits may be lost too, and there is no known way to restore them. Read [Risks](#risks) first.

## Contents

[Features](#features) · [Compatibility](#compatibility) · [Risks](#risks) · [Getting started](#getting-started) · [Changing keys](#changing-keys) · [Troubleshooting](#troubleshooting) · [Privacy and safety](#privacy-and-safety) · [Technical notes](#technical-notes) · [Disclaimer](#disclaimer)

## Features

| | |
| --- | --- |
| **Clock** | Syncs the time and date with the computer, on demand or at every connection |
| **Pictures and GIFs** | Two slots, up to 116 frames together. Longer GIFs are thinned out evenly |
| **Drawing** | Brush, fill, shapes, text, and animation by frames. You can draw over an existing GIF and save the result to disk |
| **Lighting** | 18 effects, brightness, speed, colour, saturation and presets |
| **Keys** | A new action for any key, alone or with Fn: letters, shortcuts, media, mouse, lighting. Ready shortcuts for macOS and Windows |
| **Interface** | English and Ukrainian, light and dark theme, can be installed as an app |

![Screen and light tab](docs/img/main-en.png)

| Drawing | Keys |
| --- | --- |
| ![Drawing window with frames and tools](docs/img/draw-en.png) | ![Keys tab in Windows mode](docs/img/keys-en.png) |

## Compatibility

| | Status |
| --- | --- |
| EPOMAKER TH80 Pro V2, USB `320f:5055`, version 1.00 | Supported |
| Same keyboard, other firmware | Unknown, see [Risks](#risks) |
| TH80, TH80 Pro, TH80 V2, TH80 V2 **Pro**, TH80-X | Not supported. The names are similar, the keyboards are not the same |
| Keyboards from other brands, including ones with the same USB code (ZUOYA GMK87) | Not supported |
| Chrome or Edge on macOS or Windows | Supported by design |
| Safari, Firefox, phones and tablets | Not supported, they have no WebHID |
| Bluetooth and the 2.4 GHz dongle | Not supported, a USB cable is required |

### What has been tested

| | On a real keyboard | How it was checked |
| --- | --- | --- |
| Clock, GIF writing, basic lighting | Yes | One keyboard, macOS, Chrome 159 |
| Saturation, keys, shortcuts | **Not yet** | Firmware code analysis and automated checks of the key codes |
| Anything on Windows | **Not yet** | The same web technology, but no one has confirmed it |

Results from other keyboards are very welcome: [open an issue](https://github.com/rostikarts/th80-pro-v2-panel/issues).

## Risks

| Action | What changes | Can it be undone? |
| --- | --- | --- |
| Sync the clock, switch the screen | Keyboard settings | Yes, at any time |
| Change the lighting | Keyboard settings | Yes, with **Undo** until you reconnect, or by setting it again |
| Change a key | Key map in the controller | Yes, with **Restore default** |
| Write a shortcut that needs a macro | All 16 macro slots | **No.** Macros recorded in VIA are replaced. The page asks first |
| Write pictures | Both stored pictures | **No.** They cannot be read back, so keep your original files |
| Write pictures on other firmware | Possibly the clock digits | **No known way** |

**About the clock digits.** In firmware V0100 the code erases only the picture area, and on the one keyboard tested the clock survived. The author of [TH80 Bar](https://github.com/WendelJunior03/th80-bar) reports that his digits vanished after an upload. His description of the memory does not match V0100, so the firmware version probably matters.

**If a write is interrupted**, the pictures will be incomplete. Connect again and repeat the write. Do not unplug the keyboard or let the computer sleep while the progress window is open.

**What the app does to lower the risk**

- It checks the USB code and the product name, and refuses to work with two such keyboards at once.
- It stops before erasing if the keyboard reports more frames than V0100 can hold.
- It reads settings and keys back after writing and reports any difference.
- It never updates the firmware and never sends the reset, bootloader or clock-area commands.

It **cannot** read the firmware version or verify pictures and macros after writing.

## Getting started

### 1. Check the version

`1.00` is the version used here. It is a good sign, not proof: the vendor may not change this number in every release.

macOS, in Terminal (look for `bcdDevice = 256`):

```bash
ioreg -p IOUSB -l -w0 | grep -E '"(USB Product Name|bcdDevice)"'
```

Windows, in PowerShell (look for `REV_0100`):

```powershell
Get-PnpDevice -PresentOnly | Where-Object InstanceId -like 'USB\VID_320F&PID_5055*' | Get-PnpDeviceProperty DEVPKEY_Device_HardwareIds | Select-Object -ExpandProperty Data
```

### 2. Connect

1. Set the switch on the keyboard to the **middle** position and plug in the USB cable.
2. Close VIA and any vendor software.
3. Open **[the app](https://rostikarts.github.io/th80-pro-v2-panel/#en)** in Chrome or Edge.
4. Press **Connect** and pick the keyboard.

### 3. Write a picture

1. Press **Sync time** and make sure every clock digit is visible.
2. Add one or two files, or press **Draw**.
3. Press **Write to keyboard** and confirm. This can take a few minutes. Keep the cable plugged in until the window says it is done:

![Write window: Do not unplug the keyboard, 26%](docs/img/writing-en.png)

### Install it as an app

In Chrome open the menu (three dots), then **Cast, save, and share**, then **Install page as app**. In Edge: **More tools**, **Apps**, **Install this site as an app**. Menu names may differ slightly. The app still needs an internet connection to start. To work offline, download `index.html` and open it from disk.

## Changing keys

Open the **Keys** tab, click a key on the picture, pick an action and press **Write this key**. For a shortcut, choose a ready one or add modifiers yourself. Changed keys are orange.

- **macOS and Windows.** Names and ready shortcuts follow the mode of the keyboard. Switch it with `Fn+A` (Windows) or `Fn+S` (Mac), then press **Read again**.
- **Shortcut memory.** Simple `⌘` or `Win` shortcuts are stored in the key itself. Most others, including all `Ctrl` ones, use one of 16 macro slots. They fire once per press and do not repeat while held.
- **Two computers.** The list of these shortcuts is kept in the keyboard, so the app shows it on any computer.
- **Mac mode limit.** The firmware turns media actions combined with Fn into F1-F12, so those are not offered there.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The keyboard is not in the list | Switch in the middle position, a cable that carries data, another USB port |
| "No reply to command" | Close VIA, the vendor tool and other tabs with this page, then reconnect the cable |
| The Keys tab cannot find its channel | Press **Connect** and pick the keyboard again |
| The wrong modifier is sent | Check the Mac or Windows mode of the keyboard |
| The GIF is jerky | It was thinned out. Use a shorter one or leave the second slot empty |

Still stuck? Open **Diagnostics**, copy the report and [create an issue](https://github.com/rostikarts/th80-pro-v2-panel/issues). The report holds the browser version, USB details, keyboard settings, the key map first read from the keyboard and recent messages, including the names of files you opened. It never holds anything you typed on the keyboard. Look through it before posting.

## Privacy and safety

- Everything happens in your browser. There is no account, no analytics and no server of our own. The page is hosted on GitHub Pages.
- Pictures and drawings are not uploaded anywhere. The page goes online only if you drop a GIF onto it straight from a website.
- The browser gives access to the keyboard only after you pick it. You can take that back in the site settings.
- The app does not read what you type.

## Technical notes

The packet format, memory map, key codes and macro format are described in [docs/PROTOCOL.md](docs/PROTOCOL.md). They come from public projects and static analysis of the vendor's V0100 update. No vendor firmware is included here.

The whole app is `index.html`, with no build step and no dependencies.

## Credits

- [th80-studio](https://github.com/Clouddios/th80-studio) by Clouddios (MIT): the original work on the TH80 Pro V2 protocol, which this app is based on
- [TH80 Bar](https://github.com/WendelJunior03/th80-bar) (MIT): a native macOS menu bar app, the idea of a drawing editor and a key editor, and the warning about the clock digits
- [th80screen-control](https://github.com/janatii/th80screen-control), [gmk87-node](https://github.com/codedgar/gmk87-node) and [GMK87Control](https://github.com/SrilalS/GMK87Control): cross-checks and effect names

Written with the help of Claude.

## Disclaimer

This is an independent, unofficial project. It is not affiliated with, endorsed by or supported by EPOMAKER.

The software is provided "as is", without warranty of any kind. It writes settings, pictures and key assignments to your keyboard, and **you use it at your own risk**. To the extent the law allows, the authors are not liable for lost pictures, macros or clock digits, a keyboard that stops working, loss of the vendor's warranty, or any other damage. The full terms are in the [MIT license](LICENSE).

EPOMAKER, TH80, ZUOYA and other names are trademarks of their respective owners and are used here only to identify the products.
