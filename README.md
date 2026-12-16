# gesture-controlled-rc-transmitter
Wireless hand-gesture controlled mechanical actuator system for FlySky FS-i6 RC transmitter using Arduino, MPU-6050, nRF24L01, and servo-driven push-rods.

<img width="4128" height="3096" alt="20190403_214936(0)" src="https://github.com/user-attachments/assets/e3c9ae66-a7ed-4198-b210-5437ff046e5e" />
<img width="4128" height="3096" alt="20190403_214923" src="https://github.com/user-attachments/assets/2f3b2023-c72a-4dba-8860-15c2c74e9447" />
<img width="3096" height="4128" alt="20190403_215009" src="https://github.com/user-attachments/assets/3e9e4528-d3ec-4f88-a53e-330db5f106fd" />

# Wireless Hand-Gesture Controlled RC Transmitter System

A mechanical actuator-based control system that enables wireless hand-gesture control of RC aircraft, drones, or ground vehicles without modifying the internal electronics of a standard RC transmitter (FlySky FS-i6).

## Project Overview & Working Principle

The system consists of a wearable motion-sensing glove unit and a mechanical actuation station mounted onto the RC transmitter:

1. **Transmitter Unit (Glove):** Pitch (forward/backward) and Roll (left/right) tilt angles of the hand are measured using an **MPU-6050** 6-axis accelerometer/gyroscope sensor. The processed angle data is transmitted wirelessly via an **Arduino Uno** and an **nRF24L01** 2.4 GHz RF module.
2. **Receiver & Mechanical Actuator Unit (Transmitter Station):** The receiver-side **Arduino Uno** and **nRF24L01** decode the incoming hand-tilt data into servo angle commands. Two **SG90 micro servos** physically drive the gimbals of the **FlySky FS-i6** RC transmitter using custom-bent steel **push-rods**.
3. **Universal Compatibility:** Because the system mechanically actuates the physical gimbals of the transmitter, any fixed-wing RC aircraft, multirotor, or RC car equipped with a compatible receiver can be controlled via hand gestures without firmware or hardware modifications to the aircraft or radio.

## Bill of Materials (BOM)

### Transmitter (Glove Unit)
- **Microcontroller:** 1x Arduino Uno
- **Motion Sensor:** 1x MPU-6050 (3-Axis Accelerometer + 3-Axis Gyroscope)
- **Wireless Module:** 1x nRF24L01 2.4 GHz RF Transceiver
- **Hardware:** Glove and custom mounting plate

### Receiver & Actuator (RC Transmitter Station)
- **Microcontroller:** 1x Arduino Uno
- **Wireless Module:** 1x nRF24L01 2.4 GHz RF Transceiver
- **Actuators:** 2x SG90 Micro Servo Motors
- **Mechanical Linkage:** Steel push-rods and gimbal linkage adapters
- **RC Radio:** FlySky FS-i6 (2.4 GHz 6-Channel Transmitter)

## Pinout & Wiring

| Module | Module Pin | Arduino Uno Pin | Description |
| :--- | :--- | :--- | :--- |
| **nRF24L01** | VCC / GND | 3.3V / GND | Power supply (3.3V required) |
| **nRF24L01** | CE / CSN | D9 / D10 | SPI Control Pins |
| **nRF24L01** | SCK / MOSI / MISO | D13 / D11 / D12 | SPI Communication Bus |
| **MPU-6050** *(Transmitter)* | VCC / GND | 5V / GND | Sensor Power |
| **MPU-6050** *(Transmitter)* | SDA / SCL | A4 / A5 | I2C Communication Bus |
| **Servo 1 (Pitch)** *(Receiver)* | Signal | D5 | Gimbal Pitch Axis Actuation |
| **Servo 2 (Roll)** *(Receiver)* | Signal | D6 | Gimbal Roll Axis Actuation |

## System Gallery

*(Drag and drop your hardware and prototype photos below this section)*
