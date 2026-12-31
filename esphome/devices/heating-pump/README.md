# Heating pump controller

Sets the speed of the Grundfos ALPHA1 heating pump through its PWM input. Two DHT22 sensors
measure temperature and humidity: one in the rack, one at the pump.

![Breadboard with the ESP8266 board, buck, AMS1117 and test LEDs](photos/01-pin-and-pwm-test-on-breadboard.jpg)

Latest photo: pin and PWM test on a breadboard. This is not the final wiring: the level shifter is
not connected, and the MOSFET module and the DHT22s are missing.

| | |
|---|---|
| Location | rack (board + DHT22 #1), pump about 5 m away over UTP (DHT22 #2 + PWM) |
| Board | ESP8266 ESP-12F on a CH340 base, "Witty Cloud" style |
| Power | 12 V DC -> buck -> 5 V on the board's VCC. The board has its own 3.3 V regulator; 3.3 V on VCC does not boot it. An AMS1117 makes 3.3 V only for the level shifter's LV side |
| Config | not written yet, see [TODO](../../../TODO.md#heating-pump) |

## Schematic

Generated from `schematic.py` by `make generate`.

![Schematic](schematic.svg)

## Before powering it

- Set the buck to **5.0 V** before you connect anything. It has no short-circuit or
  reverse-polarity protection and there is no fuse, so use a 12 V supply with its own
  short-circuit protection.
- Don't plug in USB while 12 V is connected: that joins USB 5 V and the buck's 5 V. To flash over
  USB, see [First flash](../../README.md#first-flash).

## Why

- **FR120N MOSFET module:** it drives its gate through an optocoupler from the 12 V supply, so it
  switches fully from the ESP's 3.3 V output.
- **Fail-safe:** with ALPHA1 heating profile A, no PWM signal means maximum speed. If the ESP is
  dead or the cable is cut, the heating keeps running. This board never switches the pump's 230 V
  power.
- **DHT22s on 5 V through the level shifter:** more reliable over 5 m. The DHT22 is not I2C, but
  the BSS138 channels are generic two-way shifters, so they work for it.
- **UTP pairs:** each signal shares a twisted pair with its return: PWM+ / PWM- (orange),
  DATA / GND (green), +5 V / GND (blue). The brown pair is spare. It can carry the pump's PWM
  feedback later.

## Pins

Top board: ESP-12F, RGB LED, LDR and one button. CH340 base: FLASH and RESET buttons.

| GPIO | On the board | Used for |
|------|--------------|----------|
| 16 | - | PWM to the MOSFET module, software PWM at 1 kHz |
| 5 | - | DHT22 #1 (rack), through the level shifter |
| 14 | - | DHT22 #2 (pump), through the level shifter and the UTP cable |
| 4 | button to GND, active low | free, e.g. "force pump to max" |
| 12 / 13 / 15 | RGB LED green / blue / red, active high | free, e.g. status LED |
| 0 | FLASH button (base), boot strapping pin | - |
| 2 | blue LED on the ESP-12F, boot strapping pin | - |
| A0 | LDR | - |

GPIO4, 5 and 12-16 are tested on this board. GPIO0, 2 and A0 follow the usual Witty Cloud
mapping and are not tested.

- **GPIO5, 14 and 16:** nothing on the board is connected to them. Each one drives clean 3.3 V
  LOW, HIGH and 1 kHz PWM.
- **GPIO16 for the PWM:** it has no pull-up, no interrupts and no open drain, but an output needs
  none of these. It goes HIGH for a moment at every boot, OTA updates included. The ESP8266 boot
  ROM does this before the firmware runs, so no config can stop it. For that moment the pump sees
  about 100 % duty, which on profile A means minimum speed or standby. This is harmless.
- **Not GPIO12 for a DHT22:** the DHT22 data line is open drain. The sensor and the ESP only pull
  it LOW, and a pull-up resistor on the level shifter makes it HIGH. GPIO12 also drives the green
  LED through a resistor to GND. When the line is HIGH, current flows through the LED and pulls
  the level down to about the LED's forward voltage. That can be below the 2.5 V the ESP8266
  needs to read HIGH (0.75 × 3.3 V). The LED would also flicker with the data. GPIO13 and GPIO15
  have the same problem.
- **Not GPIO0, 2 or 15:** they are boot strapping pins. A sensor or pull-up on them can stop the
  board from booting.

## Bill of materials

| Qty | Part | Link / note |
|-----|------|-------------|
| 1 | 12 V DC supply | ≥ 0.5 A, short-circuit protected |
| 1 | Mini buck 4.75-23 V -> 1-17 V | [dratek 3133](https://dratek.cz/arduino-platforma/3133-mini-step-down-buck-napajeci-modul-3a-dc-5-23-na-dc-1-17.html), set to 5.0 V |
| 1 | AMS1117 3.3 V module | [dratek 52321](https://dratek.cz/arduino-platforma/52321-step-down-5v-3.3v-ams1117.html), only for the level shifter's LV side (the header has no 3.3 V pin) |
| 1 | ESP8266 ESP-12F + CH340 base | [dratek 1351](https://dratek.cz/arduino-platforma/1351-esp8266-esp-12f-vyvojovy-modul-s-ch340-zakladnou-a-tlacitky.html) |
| 1 | Level shifter BSS138, 4 ch | [dratek 1481](https://dratek.cz/arduino-platforma/1481-iic-i2c-5v-na-3.3v-obousmerny-prevodnik-logicke-urovne.html) |
| 1 | MOSFET module FR120N | [dratek 123950](https://dratek.cz/arduino-platforma/123950-spinac-mosfet-pwm-fr120n.html) |
| 2 | DHT22 module | [dratek 122956](https://dratek.cz/arduino-platforma/122956-dht11-dps-vodice-mereni-teploty-a-relativni-vlhkosti-modul-pro-arduino-2.html) (URL says dht11, product is DHT22) |
| 1 | 470 µF / 10 V electrolytic | across ESP VCC/GND (5 V) |
| ~5 m | UTP cat5e | + terminal / RJ45 breakout at both ends |
