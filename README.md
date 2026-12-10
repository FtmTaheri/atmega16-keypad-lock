# ATmega16 Keypad Lock

A four-character keypad lock written in C for the ATmega16 family and simulated in Proteus. The firmware scans a 4×4 matrix keypad, echoes key presses on a 16×2 LCD, and drives an LED from `PB0` to indicate an accepted code.

## Proteus demo

The first attempt leaves the LED off and returns to the `LOCK` prompt. The second attempt displays `unlock!` and lights the LED before returning to the prompt for the next entry.

![Proteus keypad lock demo showing a rejected entry followed by an accepted entry and a lit LED](media/keypad-lock-demo.gif)

## How it works

- **Matrix scanning.** The firmware selects each row in turn and reads four column inputs on Port C. The LCD shows the corresponding character or key label.
- **Four-character validation.** The demo code is set in `code[]` in [keypad.c](project/keypad.c#L32-L36) and uses the four top-row keys. Each character must match its position for the attempt to be accepted.
- **Unlock output.** A successful attempt drives `PB0` high for the programmed delay. The LED in the schematic represents the command signal for an actuator driver in a physical implementation.

## Run in Proteus

1. Download or clone the repository. Extract it first if you downloaded a ZIP.
2. Open [keypad-lock.pdsprj](project/keypad-lock.pdsprj) in Proteus ISIS with AVR simulation support.
3. If Proteus asks for the program file, open **U1 (ATMEGA16)** and select [keypad.hex](project/Debug/Exe/keypad.hex). The project and HEX are arranged to match the schematic's saved `Debug/Exe/keypad.hex` reference.
4. In the U1 properties, set **Clock Frequency** to **1 MHz** for the delays defined by the CodeVisionAVR build. The supplied schematic has **250 kHz** saved in this field.
5. Start the simulation. Enter four keys with short, separate clicks and check the LCD and LED state.

## Rebuild the firmware

Open [keypad.prj](project/keypad.prj) in **CodeVisionAVR** and build the Debug configuration. The project targets **ATmega16A** at **1 MHz** and uses the CodeVisionAVR alphanumeric LCD library. The generated Intel HEX goes to `project/Debug/Exe/keypad.hex`.

[Schematic screenshot](media/proteus-schematic.webp) · [Pin map and firmware notes](docs/firmware-notes.md) · [ATmega16A datasheet and device documentation (Microchip)](https://www.microchip.com/en-us/product/atmega16a)
