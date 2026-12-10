# Firmware notes

## Pin map

| Function | ATmega16 connection |
| --- | --- |
| Keypad rows A–D | `PC4`–`PC7`, in order |
| Keypad columns 1–4 | `PC0`–`PC3`, in order, with internal pull-ups |
| LCD RS, R/W, E | `PA0`, `PA1`, `PA2` |
| LCD D4–D7 | `PA4`–`PA7`, in order |
| Unlock LED | `PB0`, active high |

## Scanning and validation

The scanner drives one row low at a time and reads the column inputs using `PINC & 0x0F`. A single pressed key pulls its column low. The switch for that row maps the returned column pattern to the character or key label shown on the LCD. The top-right division key is represented as `/` in the firmware.

At the start of each attempt, the position index and match counter are cleared. For a top-row character, the code checks the value at the current position. It increments the match counter on a match and clears it on a mismatch. Keys in the other rows advance the position and display their label. After the four-key attempt, the output turns on only when the match counter reaches four. The output pulse uses a nominal one-second delay at the build's 1 MHz clock setting.

[Port configuration](../project/keypad.c#L49-L59) · [Keypad scan](../project/keypad.c#L165-L214) · [Unlock decision and LED pulse](../project/keypad.c#L216-L220)

## Demo scope

The program is built around individual key presses. The scanner uses blocking delays and a held key can produce repeated entries. The fixed demonstration code is compiled into the firmware and entered characters are visible on the LCD. The simulated output drives an LED.
