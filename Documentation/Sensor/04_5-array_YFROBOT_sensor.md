# 5-Channel Analog Infrared Line Tracking Sensor Module

<figure>
  <img src="images/04_sENsor_cropped.jpeg" alt="YFROBOT 5-channel infrared line tracking sensor array">
  <figcaption>YFROBOT 5-channel Analog Infrared Line Tracking Sensor Array</figcaption>
</figure>

## Overview

The 5-channel infrared line tracking sensor module is an infrared reflective sensor array designed for robotics, automation, and DIY electronics projects.

The module contains five independent infrared reflective sensors arranged in a straight line. Each sensor detects the amount of infrared light reflected from the surface beneath it.

White surfaces generally reflect more infrared light, while black surfaces absorb more. By measuring the reflected infrared light, the module can distinguish between different surface colours and detect the position of a line.

The module provides five individual sensor output channels, allowing a microcontroller to monitor different positions across a track. This makes it useful for line-following robots, autonomous vehicles, and robotic navigation systems.

## Core Components

- **Sensor type:** Infrared reflective sensors ×5
- **Infrared emitter:** Infrared LED
- **Infrared receiver:** Phototransistor
- **Channels:** 5 independent sensing channels
- **Sensor labels:** IR1, IR2, IR3, IR4, IR5
- **Output:** Analog (for the matching five-channel sensor design)
- **Control pin:** EN
- **Power connections:** VCC and GND
- **Manufacturer marking:** YFROBOT

## Specifications

| Specification | Value |
| --- | --- |
| Operating voltage | 3.3 V–5 V DC (matching sensor family) |
| Sensor channels | 5 |
| Output type | Analog |
| Output channels | IR1–IR5 |
| Detection method | Infrared reflection |
| Detection range | Approximately 1 cm–5 cm (reference specification) |
| Sensor spacing | Approximately 13.4 mm between adjacent positions in the displayed drawing |
| PCB dimensions | Approximately 78 mm × 18 mm (reference design) |
| Mounting holes | M3 |
| Control connection | EN |

> **Note:** Some specifications are based on comparable five-channel ITR20001/T sensor arrays. Exact electrical specifications and dimensions of the YFROBOT board revision should be verified.

## Arduino UNO Wiring

Connect the module to an Arduino UNO as follows:

| Sensor module | Arduino UNO |
| --- | --- |
| IR1 | A0 |
| IR2 | A1 |
| IR3 | A2 |
| IR4 | A3 |
| IR5 | A4 |
| `VCC` | `5V` |
| `GND` | `GND` |
| `EN` | Verify enable requirements |

Example:

```text
Sensor IR1 -------- UNO A0
Sensor IR2 -------- UNO A1
Sensor IR3 -------- UNO A2
Sensor IR4 -------- UNO A3
Sensor IR5 -------- UNO A4

Sensor VCC -------- UNO 5V
Sensor GND -------- UNO GND

Sensor EN --------- Check board documentation
```

The five sensor outputs are connected to the Arduino UNO's analog input pins. These inputs allow the microcontroller to read the individual sensor values using `analogRead()`.

- The `VCC` pin supplies power to the module.
- The `GND` pin provides the common ground connection.
- The `EN` pin is associated with the sensor's infrared emitter circuitry. Its exact active polarity and required connection have not been confirmed for this particular board. Check the board documentation before connecting it.

## Working Principle

The module operates using infrared light reflection.

1. Each infrared LED emits invisible infrared light towards the surface beneath the sensor.
2. The infrared receiver detects the amount of light reflected from the surface.
3. White surfaces generally reflect more infrared light, while black surfaces absorb more.
4. The receiver produces an electrical signal depending on the amount of reflected infrared light.
5. The module provides an individual analog output for each sensor.
6. The microcontroller reads these values and determines the position of the line.

For example, when a line-following robot moves over a black track on a white surface, the five sensors detect which parts of the track are positioned underneath them.

The robot can use these readings to determine whether it needs to move left, right, or continue straight.

## Analog Output Behaviour

The module provides analog readings according to the amount of infrared light reflected from a surface.

| Surface | Expected output |
| --- | --- |
| White surface | Generally higher reading |
| Black surface | Generally lower reading |

The output values depend on the surface material, sensing distance, ambient lighting, and sensor characteristics.

Unlike digital sensors, analog sensors provide different numerical readings rather than simply HIGH or LOW signals.

The Arduino UNO has a 10-bit ADC, allowing it to read analog values between 0 and 1023.

## Arduino Analog Reading Test

The following test sketch reads all five sensor channels and displays their values through the Serial Monitor.

```cpp
const int sensors[] = {A0, A1, A2, A3, A4};

void setup() {
  Serial.begin(9600);

  Serial.println("YFROBOT 5-Channel IR Sensor Test");
  Serial.println("--------------------------------");
}

void loop() {
  for (int i = 0; i < 5; i++) {
    int value = analogRead(sensors[i]);

    Serial.print("IR");
    Serial.print(i + 1);
    Serial.print(": ");
    Serial.print(value);
    Serial.print("\t");
  }

  Serial.println();
  delay(300);
}
```

## Typical Applications

- Line-following robots
- Autonomous robotic vehicles
- Maze-solving robots
- Path detection systems
- Robotics competitions
- Surface contrast recognition
- Educational STEM projects
- Automated navigation systems

## Background

The 5-channel infrared line tracking sensor module is useful for developing autonomous robotic systems.

Its five independent infrared sensing elements allow a microcontroller to receive information from multiple positions across a track.

By comparing the readings from all five channels, a robot can determine the position of a line and make appropriate navigation decisions.

Its compact linear design, multiple sensing channels, and analog interface make it suitable for robotics experiments, educational electronics, and DIY automation projects.