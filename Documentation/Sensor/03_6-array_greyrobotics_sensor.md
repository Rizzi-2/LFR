# 6-Channel Analog Infrared Line Tracking Sensor Module

<figure>
  <img src="images/greyrobotics-6-channel-analog-sensor.png" alt="GreyRobotics 6-channel analog infrared sensor array">
  <figcaption>GreyRobotics 6-channel Analog Infrared Line Tracking Sensor Array</figcaption>
</figure>

## Overview

The GreyRobotics 6-channel analog infrared line tracking sensor module is an infrared reflective sensor array designed for line-following robots and robotics applications.

The module contains six independent infrared reflectance sensors arranged in a single row. Each sensor detects the amount of infrared light reflected from the surface below it.

It distinguishes between dark and light surfaces by measuring the reflected infrared light. White surfaces generally reflect more infrared light, while black surfaces absorb more.

Unlike digital line tracking modules, this sensor provides six individual analog outputs, allowing a microcontroller to measure different reflection levels and determine the position of a line more precisely.

## Core Components

- **Sensor type:** Infrared reflective sensors ×6
- **Infrared transmitter:** IR LED
- **Infrared receiver:** Phototransistor
- **Channels:** 6 independent sensors
- **Output:** Analog
- **Output pins:** A0–A5
- **Manufacturer:** GreyRobotics

## Specifications

| Specification | Value |
| --- | --- |
| Operating voltage | 5 V DC |
| Supply current | Approximately 210 mA |
| Output voltage range | 0 V–5 V |
| Sensor channels | 6 |
| Output type | Analog |
| Recommended sensing distance | 5 mm |
| Maximum sensing distance | 12 mm |
| Distance between sensors | 18 mm |
| PCB dimensions | 100 mm × 20 mm |
| Weight | Less than 10 g |
| Mounting holes | 3 mm diameter |

## Arduino UNO Wiring

Connect the module to an Arduino UNO as follows:

| Sensor module | Arduino UNO |
| --- | --- |
| A0 | A0 |
| A1 | A1 |
| A2 | A2 |
| A3 | A3 |
| A4 | A4 |
| A5 | A5 |
| 5V / VCC | 5V |
| GND | GND |

Example:

```text
Sensor A0 -------- UNO A0
Sensor A1 -------- UNO A1
Sensor A2 -------- UNO A2
Sensor A3 -------- UNO A3
Sensor A4 -------- UNO A4
Sensor A5 -------- UNO A5

Sensor 5V -------- UNO 5V
Sensor GND ------- UNO GND
```

The module provides six analog output signals that can be connected directly to the Arduino UNO's analog input pins.

The board also has separate power connection pads labelled `GND` and `+5V`. These provide power connections for the module.

> **Note:** The module operates at 5 V and has a documented supply requirement of approximately 210 mA. Ensure the power source can safely provide the required current. Do not assume that every Arduino 5 V supply arrangement can support this load.

## Working Principle

The module operates using infrared light reflection.

1. Each infrared LED emits infrared light towards the surface below the sensor.
2. The infrared receiver detects the reflected light.
3. White surfaces reflect more infrared light, while black surfaces absorb more.
4. The receiver produces an electrical signal according to the reflected infrared light.
5. The module provides an analog voltage through its corresponding output pin.
6. The microcontroller reads the voltage using `analogRead()`.

By comparing the readings from all six sensors, a robot can determine the position of a line and adjust its movement accordingly.

## Analog Output Behaviour

The module produces analog voltage readings depending on the surface detected.

| Surface | Expected output |
| --- | --- |
| White surface | Higher voltage |
| Black surface | Lower voltage |

The output voltage range is 0 V–5 V.

The actual readings depend on the sensing distance, surface material, lighting conditions, and sensor characteristics.

Unlike digital sensors, analog sensors provide different voltage levels rather than simply HIGH or LOW signals.

## Arduino Analog Reading Test

The following test sketch reads all six sensor channels and displays their values through the Serial Monitor.

```cpp
const int sensors[6] = {
  A0, A1, A2, A3, A4, A5
};

void setup() {
  Serial.begin(9600);

  Serial.println("6-Channel Analog IR Sensor Test");
  Serial.println("--------------------------------");
}

void loop() {
  for (int i = 0; i < 6; i++) {
    int value = analogRead(sensors[i]);

    Serial.print("S");
    Serial.print(i + 1);
    Serial.print(" = ");
    Serial.print(value);
    Serial.print("\t");
  }

  Serial.println();
  delay(300);
}
```

The Arduino UNO has a 10-bit ADC, so its analog readings range from 0 to 1023.

## Typical Applications

- Line-following robots
- Line maze-solving robots
- Autonomous robotic vehicles
- Robotics competitions
- Surface contrast detection
- Educational STEM projects
- Automated navigation systems
- DIY electronics projects

## Background

The GreyRobotics 6-channel analog line tracking sensor module is designed to provide accurate line detection for autonomous robotic systems.

Its six infrared reflective sensors allow a microcontroller to receive multiple analog readings across the width of a track.

This allows robots to detect the position of a line and make smoother navigation decisions.

With its compact design, analog output interface, and compatibility with Arduino and other microcontrollers, the module is a useful component for robotics and educational electronics projects.