# RP2-all-in-one-MicroPython

One heavily commented MicroPython program for the Raspberry Pi Pico (RP2040) that exercises the main peripherals in a single example: ADC, PWM, digital input with interrupt, timer, multicore, UART, I2C (16x2 LCD) and SPI (SD card). It follows the topics of the official [Raspberry Pi Pico Python SDK](https://datasheets.raspberrypi.com/pico/raspberry-pi-pico-python-sdk.pdf) guide and is meant for learning and quick reference. PIO is not covered.

## What is inside

| Path | Content |
|---|---|
| `all_in_one_example.py` | The example. A push-button interrupt starts or stops a 1 s virtual timer that calls `main()`, instead of a `while True` loop, so the USB REPL stays usable. Each `main()` call: reads the on-board temperature sensor (on the second core every other call, guarded by a lock), reads a potentiometer and uses it as the PWM duty of the on-board LED, sends a string from UART1 and reads it back on UART0, shows the date and time on the LCD, appends a line to `ADC_log.txt` on the SD card, and prints its own execution time. |
| `lib/sdcard.py` | SD card over SPI driver from the MicroPython project (micropython-lib, MIT; not built into the firmware). |
| `lib/lcd_api.py`, `lib/pico_i2c_lcd.py` | HD44780 character LCD driver over a PCF8574 I2C backpack, from [T-622/RPI-PICO-I2C-LCD](https://github.com/T-622/RPI-PICO-I2C-LCD) (MIT). |
| `HW_Project/` | Fritzing project (`.fzz`), breadboard and schematic images, and bill of materials. |

## Hardware

Board: Raspberry Pi Pico (the on-board LED on GP25 is used, so the Pico W is not supported as is).

Parts (from the bill of materials): 16x2 LCD with I2C backpack, bidirectional I2C logic level shifter, SD card module, potentiometer, two push-buttons (START/STOP and RUN/reset), and a FAT-formatted SD card.

| Function | Pico pins | Connected to |
|---|---|---|
| UART loopback | GP4 (UART1 TX) to GP1 (UART0 RX); GP0 to GP5 | Jumper wires |
| I2C0, 400 kHz | GP8 SDA, GP9 SCL | LCD (address `0x27`) through the level shifter |
| SPI1 | GP14 SCK, GP15 MOSI, GP12 MISO, GP13 CS | SD card module |
| Digital input, pull-down | GP22 | START/STOP button to 3V3 |
| ADC | GP28 (ADC2) | Potentiometer wiper |
| ADC | ADC channel 4 | On-board temperature sensor |
| PWM, 1 kHz | GP25 | On-board LED |
| Reset | RUN | RUN button to GND |

Signal pins come from the code; power connections (LCD on VBUS through the level shifter, SD module and potentiometer on 3V3) come from the schematic. Full wiring: `HW_Project/All_in_one_example_wiring_bb.png`.

![Breadboard wiring](HW_Project/All_in_one_example_wiring_bb.png)

You can test parts of the example with less hardware, for example a microSD adapter wired straight to the breadboard instead of the SD module, or the LCD without the level shifter (it works, but the shifter is the safe option). Code you don't have hardware for must be removed, because the LCD and the SD card are initialized at start-up.

## How to run

1. Flash MicroPython for the Raspberry Pi Pico (see chapter 1.2 of the SDK guide linked above). The firmware version used in 2022 is not recorded.
2. Create a `lib` folder on the board and copy the three files from this repo's `lib` folder into it.
3. Run `all_in_one_example.py` from Thonny or another MicroPython IDE, or copy it to the board as `main.py` to start on power-up.
4. Press START/STOP to start the 1 s cycle; press it again to stop it and unmount the SD card.

## Example output

On the serial console, each cycle prints lines in this format (format taken from the code; values depend on your hardware):

```
Board temperature: <temperature>ºC
hello world via UART
SD card root have the following files:  [..., 'ADC_log.txt']
<n> bytes written
<n> bytes read
Execution time with Multicore = <True|False>: <time>us
```

The LCD shows the current date and time, and each cycle appends a line like `2022/02/08 10:15:30 - ADC and PWM duty value: 31245` to `ADC_log.txt`.

## Status

Study and portfolio project from 2022, tested by the author on the circuit above at the time. It is not under active development and was not re-tested on current MicroPython firmware.

## License

MIT, see [LICENSE](LICENSE). The files in `lib/` are third-party code under their own MIT licenses: see [lib/THIRD-PARTY-NOTICES.md](lib/THIRD-PARTY-NOTICES.md).
