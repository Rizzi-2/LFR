
# Digital IR Sensor Array 6 (TCRT5000)

<figure>
  <img src="images/digital-ir-sensor-array-6-crop.png" alt="Six-channel digital IR sensor array">
  <figcaption>Six-channel Digital IR Sensor Array (TCRT5000)</figcaption>
</figure>

## 1. Overview

The Digital IR Sensor Array 6 is an infrared-based sensor module designed mainly for line-following robots. It contains six TCRT5000 reflective infrared sensors arranged in a row.

Each sensor detects differences between dark and light surfaces using reflected infrared light. The module provides six separate digital outputs, allowing a microcontroller to identify the position of a line.

## 2. Core Components

- 6 × TCRT5000 infrared reflective sensors
- 6 × Adjustable potentiometers (POT1–POT6)
- LM358 dual operational amplifier comparator circuitry
- PCB with sensor output connections
- Power supply connections (VCC and GND)

## 3. Specifications

| Specification | Details |
|---|---|
| Sensor type | TCRT5000 |
| Number of channels | 6 |
| Output type | Digital |
| Output signals | SEN1–SEN6 |
| Comparator IC | LM358 |
| Sensitivity adjustment | 6 potentiometers |
| Sensor spacing | Approximately 0.6 inches |
| Main application | Line-following robots |

## 4. Arduino UNO Wiring

| Sensor Pin | Arduino UNO Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| SEN1 | D2 |
| SEN2 | D3 |
| SEN3 | D4 |
| SEN4 | D5 |
| SEN5 | D6 |
| SEN6 | D7 |

## 5. Wiring Diagram

Sensor Array → Arduino UNO

VCC → 5V
GND → GND

SEN1 → D2
SEN2 → D3
SEN3 → D4
SEN4 → D5
SEN5 → D6
SEN6 → D7

## 6. Working Principle

Each TCRT5000 sensor contains an infrared emitter and a phototransistor receiver.

1. The infrared emitter sends infrared light toward the surface.
2. The surface reflects some of the infrared light.
3. The receiver detects the reflected light.
4. The LM358 comparator circuitry compares the sensor signal with an adjustable reference threshold.
5. The corresponding SEN pin provides a digital HIGH or LOW output.

All six sensors operate independently, allowing the robot to detect a line across the sensor array.

## 7. Output Behavior

The module provides digital outputs:

- HIGH (1): One detection state.
- LOW (0): The opposite detection state.

After proper calibration, the indicator LEDs turn on when the sensors trace black and turn off when they trace white, according to the manufacturer's product description.

## 8. Calibration

Each sensor has an individual potentiometer.

1. Connect VCC and GND to the power supply.
2. Connect SEN1–SEN6 to six indicator LEDs for the manufacturer's described calibration method.
3. Adjust the corresponding potentiometers until the indicators respond.
4. Test the array over a black line and a white background.
5. Fine-tune the potentiometers until the sensors reliably distinguish the two surfaces.

## 9. Arduino Digital Reading Test

The following test sketch reads all six digital sensor outputs and prints them to the Serial Monitor.

```cpp
const int sensors[] = {2, 3, 4, 5, 6, 7};

void setup() {
  Serial.begin(9600);

  for (int i = 0; i < 6; i++) {
    pinMode(sensors[i], INPUT);
  }

  Serial.println("6-Channel Digital IR Sensor Test");
  Serial.println("--------------------------------");
}

void loop() {
  for (int i = 0; i < 6; i++) {
    int value = digitalRead(sensors[i]);

    Serial.print("SEN");
    Serial.print(i + 1);
    Serial.print(": ");
    Serial.print(value);
    Serial.print("\t");
  }

  Serial.println();
  delay(300);
}
```

Open the Serial Monitor at **9600 baud** to view the readings.

## 10. Applications

- Line-following robots
- Robotics competitions
- Line detection systems
- Surface contrast detection
- Automated tracking systems

## 11. Background

The TCRT5000 is a reflective optical sensor that combines an infrared emitter and a phototransistor receiver. The LM358 comparator circuitry converts the sensor response into digital output signals, making the module useful for line-following applications.
