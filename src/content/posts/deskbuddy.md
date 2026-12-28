---
author: Durmuş Efe Özhan
pubDatetime: 2026-12-28T14:00:00Z
title: "DeskBuddy: A 3D-Printed ESP32 Desk Robot Named Zuzu"
featured: true
draft: false
tags:
  - IoT
  - Embedded Systems
  - ESP32
  - 3D Printing
  - C++
  - Open Source
description: An ESP32 desk companion with OLED eyes, an LED ring, a focus timer and a phone web interface.
---

**DeskBuddy** is a small desk robot built around an ESP32. I named mine **Zuzu**. It has animated eyes on an OLED screen, a 12-LED ring and a web interface that runs on the robot itself.

![DeskBuddy with rainbow LED ring](/projects/deskbuddy-cover.jpg)

## Features

- Animated eyes with different moods
- Internet clock and an adjustable focus timer
- LED ring modes: solid color, party, breathing, spinning, police and fire
- Phone interface for colors, commands and sending text to the screen
- Canned replies to Turkish keywords (this is not an AI model)

The robot has no microphone or speaker. Voice input comes from the phone keyboard's dictation, and the phone reads the reply aloud.

## Hardware

- ESP32 DevKit V1 (30 pin)
- 0.96" SSD1306 I2C OLED
- WS2812 NeoPixel ring (12 LEDs)
- 3 push buttons and an active buzzer
- 830-point breadboard
- Enclosure printed on a Bambu Lab A1

## Circuit

![DeskBuddy circuit diagram](/projects/deskbuddy-circuit.png)

The ring runs from 3V3 at low brightness, slightly below the WS2812's rated supply range.

## Web Interface

<img src="/projects/deskbuddy-web-ui.png" alt="DeskBuddy web interface" width="320" />

## Gallery

![Idle eyes](/projects/deskbuddy-eyes.jpg)

![Text sent to the screen](/projects/deskbuddy-message.jpg)

![Setting the focus timer](/projects/deskbuddy-timer-setup.jpg)

![Rolling a die](/projects/deskbuddy-dice.jpg)

![Sleep mode](/projects/deskbuddy-sleep.jpg)

## Source Code

Firmware, wiring diagram and 3D files are on [GitHub](https://github.com/EfeOzhan48/deskbuddy).
