# TH80 PRO V2 Panel

Set the clock, the screen pictures and the lighting of an **EPOMAKER TH80 Pro V2** from a browser. No Windows, no drivers, nothing to install.

**[Open the panel](https://rostikarts.github.io/th80-pro-v2-panel/)** (Chrome or Edge on a computer)

*[Українською нижче](#українською)*

The vendor's tool for the screen of this keyboard is Windows-only. This is a single HTML page that talks to the keyboard over USB through [WebHID](https://developer.mozilla.org/docs/Web/API/WebHID_API).

## What it does

- **Clock:** syncs the time and date with your computer
- **Screen:** writes two pictures or GIFs, up to 116 frames together, and thins out longer ones evenly
- **Lighting:** effect, brightness, speed, colour and a few presets

## Read this before writing pictures

- **Both stored pictures are erased for good.** They cannot be read back from the keyboard, so keep your original files.
- **The clock digits could disappear on some firmware.** In firmware V0100 the code erases only the picture area, and on the one keyboard tested the clock survived. The author of [TH80 Bar](https://github.com/WendelJunior03/th80-bar) reports that his digits vanished after an upload. His description of the memory does not match V0100, so the firmware version probably matters.
- Syncing the time and changing the lighting do not touch picture memory.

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
5. Add one or two pictures and press **Write to keyboard**. The page runs its checks first.

### Checks before writing

Writing stays locked until all of these pass:

- You confirm that the USB version is 1.00.
- The keyboard shows a **made-up time** and you type what you see. This proves that the clock digits are there and that you are looking at the right keyboard. The real time comes back afterwards.
- You accept that both stored pictures will be erased.
- The product name is TH80 Pro V2, only one such keyboard is connected, and it does not hold more frames than V0100 can.

If a write is interrupted, the page says so the next time you connect.

You can also download `index.html` and open it from disk. Nothing is uploaded anywhere. The page goes online only if you drop a GIF onto it straight from a website.

## Tested on

One keyboard: TH80 Pro V2, USB `320f:5055`, version 1.00, macOS, Chrome 159. If it works on yours, or does not, please [open an issue](https://github.com/rostikarts/th80-pro-v2-panel/issues) with the report from **Diagnostics**.

The similarly named **TH80 V2 Pro** is a different keyboard and is not supported.

## Protocol notes

See [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Credits

- [th80-studio](https://github.com/Clouddios/th80-studio) by Clouddios (MIT): the original work on the TH80 Pro V2 protocol, which this page is based on
- [TH80 Bar](https://github.com/WendelJunior03/th80-bar) (MIT): a native macOS menu bar app, and the warning about the clock digits
- [th80screen-control](https://github.com/janatii/th80screen-control), [gmk87-node](https://github.com/codedgar/gmk87-node) and [GMK87Control](https://github.com/SrilalS/GMK87Control): cross-checks and effect names

Written with the help of Claude.

Independent project, not affiliated with EPOMAKER. Use at your own risk. [MIT license](LICENSE).

---

## Українською

Годинник, картинки на екрані та підсвітка **EPOMAKER TH80 Pro V2** прямо з браузера. Без Windows, драйверів і встановлення.

**Перед записом картинок**

- **Обидві картинки в клавіатурі стираються назавжди.** Прочитати їх назад не можна, тож бережи вихідні файли.
- **На деяких прошивках можуть зникнути цифри годинника.** У версії V0100 код стирає лише ділянку картинок, і на єдиній перевіреній клавіатурі годинник уцілів. Але автор TH80 Bar пише, що в нього цифри зникли. Найімовірніше, справа у версії прошивки.
- Синхронізація часу й підсвітка памʼяті картинок не чіпають.

**Як користуватися**

1. Постав перемикач на клавіатурі **посередину** й підключи USB-кабель. Через Bluetooth і 2.4G не працює.
2. Закрий VIA та рідну програму.
3. Відкрий [сторінку](https://rostikarts.github.io/th80-pro-v2-panel/) в **Chrome або Edge** на компʼютері.
4. Натисни **«Підключити»** і вибери клавіатуру.
5. Додай одну чи дві картинки й натисни **«Записати на клавіатуру»**.

Перед записом сторінка перевіряє версію USB і виводить на клавіатуру **вигаданий час**. Треба ввести те, що бачиш на екрані. Якщо цифр немає, запис не відкриється.

Схожа за назвою **TH80 V2 Pro** це інша клавіатура, вона не підтримується.
