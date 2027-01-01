# Screen protocol notes, firmware V0100

[Українською](PROTOCOL.uk.md)

The packet format comes from [th80-studio](https://github.com/Clouddios/th80-studio). The memory map was found by static analysis of the vendor's public V0100 update for the TH80 Pro V2. No firmware is included here. Other versions may differ.

## Packets

USB `320f:5055`, usage page `0xFF1C`, usage `0x92`, report ID 4, 64 bytes including the report ID:

| Byte | Meaning |
| --- | --- |
| 0 | Report ID, 4 |
| 1-2 | Sum of bytes 3-63, little endian |
| 3 | Command |
| 4 | Data length, up to 56 |
| 5-7 | Position, little endian |
| 8- | Data |

The reply is 8 bytes and echoes the header.

| Command | Meaning in V0100 |
| --- | --- |
| `0x01`, `0x02` | Begin, commit |
| `0x05` | Read settings, 4 bytes at a time |
| `0x06` | Write settings |
| `0x21` | Write picture data at `0xC0000` + position |
| `0x22` | Write at `0x20000` + position. Not used here |
| `0x23` | Erase pictures: one 64 KiB block per stored frame, starting at `0xC0000` |
| `0x24` | **Rewrites the clock area.** At position 0 it erases the first 128 KiB, digits included. Not used here |

There is no command that reads picture memory back.

## Screen memory

| Range | Content |
| --- | --- |
| `0x00000`-`0x1C178` | Clock background, icons, large and small digits |
| `0x20000`-`0xBFFFF` | System animation frames |
| `0xC0000`-`0x7FFFFF` | User pictures, 116 blocks of 64 KiB |

A frame is 240 x 135 RGB565, big endian, one frame per 64 KiB block. Picture 2 follows picture 1 directly.

## Settings block, first 48 bytes

| Byte | Meaning |
| --- | --- |
| 1 | Lighting effect, 0-18 |
| 2 | Brightness, 0-9 |
| 3 | Speed, 0 is the fastest |
| 5 | 255 rainbow, 0 fixed colour |
| 6-8 | Red, green, blue |
| 27 | 0 Windows mode, otherwise Mac mode |
| 33 | Screen: 0 clock, 1 picture 1, 2 picture 2 |
| 34, 46 | Frames in picture 1 and picture 2 |
| 35-41 | Second, minute, hour, weekday (Sunday is 0), day, month, year. BCD except the weekday |
| 43-44 | Frame delay in ms, shared by both pictures |
| 47 | White mixed into the colour: ORed into each channel, 0 is the pure colour, 255 is white. `Fn+[` and `Fn+]` move it by 15 |

The clock always runs in 24-hour format and the date order is fixed in the firmware.

## Keys

A separate interface, usage page `0xFF60`, usage `0x61`, report ID 0, 32 bytes, VIA protocol 9. Found by static analysis of V0100. The key map lives in controller flash, away from the pictures and the clock.

| Command | Meaning in V0100 |
| --- | --- |
| `0x01` | Protocol version, 9 |
| `0x05` | Set a key: layer, row, column, code (big endian) |
| `0x0C`, `0x0D` | Macro count 16, macro memory 512 bytes |
| `0x0E` | Read macros. **Not real:** returns a fixed `qwertyuiop` |
| `0x0F` | Write macros, see below |
| `0x11` | Layer count, 4 |
| `0x12` | Read the key map: offset, size up to 28. 256 bytes per layer, 8 rows of 16 |

Layer 0 is the normal one, layer 1 is used while Fn (`0x5F10`) is held.

**Shortcuts.** The usual codes such as `0x0806` (Cmd+C) are ignored. What works:

- `0x80kk`: right Cmd/Win plus key `kk`
- `0x021E`-`0x0238`: Shift plus a digit or symbol
- `0x68kk`, `0x70kk`, `0x78kk`: the high byte is a HID modifier mask, accepted from `0x67` to `0x80`
- `0x5F12`-`0x5F21`: macros 1-16

**Macros** are zero-terminated and have no `0x01` prefix: `02 kk` presses a key, `03 kk` releases it. `01 kk` also only presses. To write, send offset 511 with a non-zero byte, then the data from offset 0 in chunks of 28, then offset 511 with a zero. Chunks are appended in order of arrival. Send 18 at most: with 19 the keyboard writes 532 bytes into a 512-byte slot.

Since macros cannot be read back, this app keeps a copy of the shortcuts in the key map, layer 3, row 6, which has no physical keys. One cell per macro: modifiers (1 Ctrl, 2 Shift, 4 Alt, 8 Cmd/Win) in the high byte, the key in the low byte, 0 when empty.

**Mac mode** changes codes on the fly. On the normal layer F1-F4 and F7-F12 become display brightness, Cmd+Tab, Cmd+E and media. With Fn the media codes `0xA8`-`0xB5` become F1-F12. The left Win and Alt keys swap, and the right Alt becomes Cmd.
