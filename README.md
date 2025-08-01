# LCD-Timer-for-Relay-Switching
LCD Timer for Relay Switching

# Countdown Timer with LCD and Relay Control

This project is a digital countdown timer built using an **ATmega8** microcontroller, LCD display (I2C), buzzer, relay output, and push buttons for time configuration. It is ideal for automation scenarios where timed activation/deactivation of a device is needed (e.g., UV lamps, motors, heaters).

## 📷 Hardware Overview

Schematic
<img width="1601" height="954" alt="Schematic" src="https://github.com/user-attachments/assets/1cdfc972-a2f7-4d8b-b45c-c2cd67d8bcff" />

Eagle Tool view

<img width="937" height="862" alt="Eagle" src="https://github.com/user-attachments/assets/cb6dcc92-21ab-468d-9597-1d8a737f8ade" />

PCB Top Layer

<img width="756" height="607" alt="Top" src="https://github.com/user-attachments/assets/faaca3fe-13f9-492a-8d8e-b1731787465d" />

PCB Bottom Layer

<img width="757" height="607" alt="Bottom" src="https://github.com/user-attachments/assets/5dc021c4-f684-42a7-9f2e-ddaa70fd1188" />


### Components:
- ATmega8-P microcontroller
- 16x2 I2C LCD Display
- Relay (12V) + Flyback diode
- NPN Transistor (BC547)
- Voltage Regulator 7805
- Push buttons for hours, minutes, seconds, and start
- Buzzer for end-of-countdown signal
- 8MHz Crystal + Capacitors
- Power supply: 12V DC input

## 🧠 Features

- Set hours, minutes, and seconds using dedicated buttons
- Display remaining time on 16x2 LCD
- Relay output turns on during countdown
- Buzzer alerts when time is up
- Button-debouncing using simple software delay
- Designed to be simple, reliable, and robust

## 🔧 Circuit Description

- The **ATmega8** handles the countdown logic and user input.
- **Relay driver** uses a BC547 NPN transistor to energize the relay coil, with a 1N4004 diode for flyback protection.
- **Pushbuttons** are pulled high and active-low when pressed.
- **LCD** communicates via I2C using the LiquidCrystal_I2C library.
- The **buzzer** is controlled using `tone()` for alerts.

## 💾 Code

The code supports:
- Welcome message at startup
- Menu to configure countdown time
- Time conversion to seconds
- Countdown loop with real-time LCD updates
- End-of-countdown signal with sound and relay cutoff

See [`main.ino`](main.ino) for full source code.

## 📦 Libraries Required

Make sure to install the following Arduino libraries:

- `LiquidCrystal_I2C`
- `Wire.h`
- `FastIO`
- `I2CIO`
- `SoftI2CMaster`

You can install them via the Library Manager or manually.

## 🛠️ Usage

1. Power the board with 12V DC.
2. Use the buttons to set the time.
3. Press **Start** to begin the countdown.
4. The relay energizes during countdown.
5. When time is up, the relay turns off and the buzzer sounds.

## ⚠️ Notes

- Ensure correct wiring to avoid overloading the relay or damaging the MCU.
- The relay output is designed for switching 12V devices (e.g., UV lamp).

## 📃 License

This project is open-source under the MIT License. 
You can select the output quantity according to your need, just edit the code (",)

---

> Developed by Wesley Freitas | Manaus, Brazil
