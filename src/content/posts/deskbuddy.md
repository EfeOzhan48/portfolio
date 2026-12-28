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

## Devlog

### The first design

![CAD render of the first enclosure design](/projects/deskbuddy-first-design.jpg)
_CAD render of the first design, which I did not print._

I started with a base for the breadboard and a separate "head" standing on top, holding the screen and the LED ring. The whole thing was about 13 cm tall, which was too big for a desk companion.

I wanted to keep the large breadboard, so the footprint stayed at 175 × 62 mm. I removed the head, moved the screen to the front wall and laid the ring flat on the lid. The final enclosure is about 5 cm tall.

### Problems along the way

- **LED ring solder joints:** the ring flickered when I touched it. I removed the bad solder and soldered the wires again.
- **Data line:** the series resistor was not wired correctly, so I removed it and connected the data wire directly. The data wire kept causing trouble, and I later moved it to GPIO16.
- **Ring mounting:** at first I mounted the ring on the inner face of the lid with the LEDs facing down.
- **Breadboard space:** the buzzer covered a hole I needed, so I moved it. The push buttons also did not want to sit flat.
- **Finding the web page:** `zuzu.local` did not open on my phone, so I used the IP address shown on the screen at boot.
- **Photographing the OLED:** the screen refresh left digits half drawn in photos. A frame taken from a video solved it.

## Gallery

![Idle eyes](/projects/deskbuddy-eyes.jpg)

![Text sent to the screen](/projects/deskbuddy-message.jpg)

![Setting the focus timer](/projects/deskbuddy-timer-25.jpg)

![Rolling a die](/projects/deskbuddy-dice.jpg)

![Sleep mode](/projects/deskbuddy-sleep.jpg)

## Source Code

Firmware, wiring diagram and 3D files are on [GitHub](https://github.com/EfeOzhan48/deskbuddy).
