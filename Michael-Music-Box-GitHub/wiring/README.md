# Wiring Guide

This folder explains how to connect the hardware for Michael's Music Box.

## Important Power Rule

Use a common ground. The OLED, buzzer, buttons, potentiometer, LEDs, and NUCLEO-L432KC must share GND.

## OLED Display

| OLED Pin | Connect To |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | D4 |
| SCL | D5 |

The code uses I2C on `D4` and `D5`.

## Passive Buzzer

| Buzzer Pin | Connect To |
|---|---|
| S / Signal | D9 |
| - / GND | GND |

The middle pin of your buzzer module can be left unconnected if your module has three pins and only signal/GND are needed.

## Buttons

The buttons use `PullUp` in code, so the input is normally HIGH. When pressed, the signal pin is connected to GND and becomes LOW.

| Button | Signal Pin | Other Pin |
|---|---|---|
| Left / Previous | D6 | GND |
| Play / Pause | D2 | GND |
| Right / Next | D3 | GND |

## Potentiometer

| Potentiometer Pin | Connect To |
|---|---|
| One side | 3.3V |
| Middle / Output | A0 |
| Other side | GND |

If turning the potentiometer changes speed in the opposite direction, swap the two side pins.

## Optional LEDs

| LED | Signal Pin |
|---|---|
| LED 1 | D10 |
| LED 2 | D11 |
| LED 3 | D12 |
| LED 4 | D13 |

Each LED should use a current-limiting resistor, for example 220 ohm or 330 ohm. The other side connects to GND.

## Quick Check

1. OLED lights up and shows the menu.
2. Left and right buttons change the selected song.
3. Play button starts or pauses the music.
4. Turning the potentiometer changes the speed value on OLED.
5. Buzzer plays from pin `D9`.
