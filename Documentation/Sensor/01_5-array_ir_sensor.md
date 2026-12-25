# 5-Channel TCRT5000 IR Line Tracking Sensor Module

![5-channel TCRT5000 infrared sensor array board](images/5-sensor-array-board.jpg)

## Overview

The 5-channel TCRT5000 infrared line tracking sensor module by Bigyan Project integrates five independent TCRT5000L IR reflective sensors and a 74HC14D Schmitt trigger IC. It is designed for robotics, automation, and DIY electronics projects that require reliable black/white line detection or surface contrast recognition.

The module provides a digital output and is compatible with microcontrollers operating at 3.3 V or 5 V, including Arduino, STM32, Raspberry Pi, and ESP8266 platforms.

## Core Components

- **Sensor:** TCRT5000L infrared reflective probe ×5
- **Signal processor:** 74HC14D Schmitt trigger IC
- **Channels:** 5 independent sensors
- **Output:** Digital; TTL-compatible

## Specifications

| Specification | Value |
| --- | --- |
| Operating voltage | 3.3 V–5 V DC |
| Output behavior | Low for black; high for white |
| Detection range | 1 mm–15 mm (adjustable) |
| Response time | Less than 10 ms |
| Channel count | 5 independent sensors |
| Operating temperature | -25°C to +105°C |
| PCB dimensions | 75 mm × 42 mm × 15 mm |

## Arduino UNO Wiring

Connect the module to an Arduino UNO as follows:

| Sensor module | Arduino UNO |
| --- | --- |
| OUT1 | D2 |
| OUT2 | D3 |
| OUT3 | D4 |
| OUT4 | D5 |
| OUT5 | D6 |
| 5V / VCC | 5V |
| GND | GND |

Example:

```text
Sensor OUT1 ---- UNO D2
Sensor OUT2 ---- UNO D3
Sensor OUT3 ---- UNO D4
Sensor OUT4 ---- UNO D5
Sensor OUT5 ---- UNO D6
Sensor 5V/VCC -- UNO 5V
Sensor GND ----- UNO GND
```

The module can alternatively be supplied from 3.3 V if the board and its label support a 3.3 V supply connection. Use one supply pin only—do not connect both 3.3 V and 5 V supplies. Confirm the board silkscreen before wiring, as pin labels vary by module revision.

The outputs can also be read from analog pins if other digital pins are needed:

| Sensor module | Arduino UNO |
| --- | --- |
| OUT1 | A0 |
| OUT2 | A1 |
| OUT3 | A2 |
| OUT4 | A3 |
| OUT5 | A4 |

This module's documented behavior is low output for black and high output for white. Module revisions and potentiometer/threshold settings can differ, so verify polarity by reading one channel with `digitalRead()` before relying on the sensor logic.

## 74HC14D Schmitt Trigger

The 74HC14D is an electronic comparator circuit with hysteresis. Hysteresis uses two different voltage thresholds—an upper and a lower trip point—to convert noisy or slow analog signals into clean digital output.

## Typical Applications

- Line-following robots
- Obstacle avoidance
- Industrial automation
- Surface contrast recognition
- Educational STEM projects
- Smart vehicle systems

## Background

The 5-channel TCRT5000 infrared line tracking sensor module is a high-precision solution for robotics, automation, and DIY electronics projects. It enables accurate black/white line detection and works with a digital output interface and 3.3 V–5 V voltage compatibility.

The module is suitable for educational projects, industrial automation, and smart vehicle systems, and offers reliable operation across its specified temperature range.

NO CODE NEEDED AS TESTING CAN ALREADY BE DONE WITHOUT CODE