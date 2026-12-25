# 8-Channel Infrared Line Tracking Sensor Module

<figure>
  <img src="images/02_Sneosor.png" alt="8-channel infrared line tracking sensor board">
  <figcaption>8-channel Infrared Line Tracking Sensor Module (HY-S301)</figcaption>
</figure>

## Overview

The 8-channel infrared line tracking sensor module is an infrared reflective sensor array designed for robotics, automation, and DIY electronics projects. It contains eight independent infrared sensing channels that allow a robot or microcontroller to detect lines and distinguish between different surface colours based on infrared light reflection.

The module emits infrared light toward a surface and detects the amount of light reflected back. White surfaces generally reflect more infrared light, while black surfaces absorb more.

Each of the eight sensors provides an individual digital output, allowing a microcontroller to identify the position of a line with greater accuracy.

The module is suitable for Arduino, ESP32, and other compatible microcontroller platforms.

## Core Components

- **Sensor type:** Infrared reflective sensors ×8
- **Channels:** 8 independent sensing channels
- **Infrared emitter:** IR LED
- **Infrared receiver:** Phototransistor
- **Output:** Digital
- **Interface:** GND, IR, D1–D8, VCC
- **PCB:** Compact linear sensor array

## Specifications

| Specification | Value |
| --- | --- |
| Operating voltage | 3.3 V–5 V DC |
| Sensor channels | 8 |
| Output type | Digital |
| Detection method | Infrared reflection |
| IR wavelength | Approximately 950 nm |
| Sensor outputs | D1–D8 |
| IR control | IR enable pin |
| Compatibility | Arduino, ESP32 and other microcontrollers |
| Mounting | 2 mounting holes |

> **Note:** Specifications are based on matching HY-S301-style modules. Exact dimensions, current consumption, and detection distance should be confirmed against the specific board revision.

## Arduino UNO Wiring

Connect the module to an Arduino UNO as follows:

| Sensor module | Arduino UNO |
| --- | --- |
| D1 | D2 |
| D2 | D3 |
| D3 | D4 |
| D4 | D5 |
| D5 | D6 |
| D6 | D7 |
| D7 | D8 |
| D8 | D9 |
| IR | 5V |
| VCC | 5V |
| GND | GND |

Example:

```text
Sensor D1  -------- UNO D2
Sensor D2  -------- UNO D3
Sensor D3  -------- UNO D4
Sensor D4  -------- UNO D5
Sensor D5  -------- UNO D6
Sensor D6  -------- UNO D7
Sensor D7  -------- UNO D8
Sensor D8  -------- UNO D9

Sensor IR  -------- UNO 5V
Sensor VCC -------- UNO 5V
Sensor GND -------- UNO GND
```

- The `IR` pin controls the infrared emitters. Connecting it to the appropriate logic-high supply enables the infrared sensing system.
- The `VCC` pin supplies power to the module.
- The `GND` pin provides the common ground connection.
- Each output pin (`D1`–`D8`) should be connected to a separate digital input on the microcontroller.

## Working Principle

The module operates using the reflection of infrared light.

1. Each infrared LED emits invisible infrared light towards the surface.
2. The infrared receiver detects the light reflected from that surface.
3. White surfaces reflect more infrared light, while black surfaces absorb more.
4. The sensor circuitry processes the reflected light and produces a digital output.
5. The microcontroller reads all eight outputs to determine the position of the line.

For example, when a line-following robot moves over a black track on a white surface, the eight sensors detect which parts of the track are directly underneath them.

This information helps the robot determine whether it needs to move left, right, or continue straight.

## Digital Output Behaviour

The matching HY-S301-style module generally produces:

| Surface | Expected output |
| --- | --- |
| White surface | HIGH (1) |
| Black surface | LOW (0) |

The output represents the detected surface beneath each individual sensor.

> **Note:** Output polarity can vary between board revisions. Test the sensor outputs using `digitalRead()` before implementing the final control logic.

## Typical Applications

- Line-following robots
- Autonomous robotic cars
- Path detection systems
- Robotics competitions
- Educational STEM projects
- Surface contrast detection
- Automated navigation systems
- DIY electronics projects

## Background

The 8-channel infrared line tracking sensor module is useful for building more accurate line-following robots. Its eight independent infrared sensing channels provide more detailed track-position information than simpler sensor arrangements.

By reading all eight channels, a microcontroller can detect the position of a line and make appropriate movement decisions.

Its compact design, multiple sensing channels, and digital interface make it a practical choice for robotics, automation, and educational electronics projects.

