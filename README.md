# DIY Dev Board (Arduino)

Firmware for a **custom DIY development board** bringing together Bluetooth, GSM and an I2C LCD on an Arduino — a reusable base for connected projects.

---

## What it does

Drives a board that combines a Bluetooth module, a GSM/SIM module and an I2C LCD, exercising all three so the board can be reused as a starting point for Bluetooth/GSM builds.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Bluetooth | module on `SoftwareSerial` (pins 8/7) |
| GSM | SIM module on `SoftwareSerial` (pins 6/5) |
| Display | I2C LCD (`LiquidCrystal_I2C`) |

## Project structure

```
DIYDevBoard.ino   Bluetooth + GSM + LCD dev-board firmware
```

## Getting started

1. Open in Arduino IDE; install `LiquidCrystal_I2C`.
2. Wire the Bluetooth, GSM and LCD modules to the pins above and upload.

---

© MwarandusLab. All rights reserved.
