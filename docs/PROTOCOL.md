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
| 33 | Screen: 0 clock, 1 picture 1, 2 picture 2 |
| 34, 46 | Frames in picture 1 and picture 2 |
| 35-41 | Second, minute, hour, weekday (Sunday is 0), day, month, year. BCD except the weekday |
| 43-44 | Frame delay in ms, shared by both pictures |

The clock always runs in 24-hour format and the date order is fixed in the firmware.
