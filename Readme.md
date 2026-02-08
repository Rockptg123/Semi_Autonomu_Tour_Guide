# Smart Tour Guide Rover (Semi-Autonomous)

## Overview
The **Smart Tour Guide Rover** is a semi-autonomous embedded robotics project designed to provide guided tours using a mobile rover platform.

The system combines **manual control**, **sensor-based line following**, and **interactive audio guidance** to demonstrate real-world embedded systems integration.  
It is designed to operate in both **manual** and **guided navigation** modes, making it suitable for educational and public demonstration environments.

---

## Project Objectives
- Design a mobile rover capable of guided navigation
- Provide interactive audio-based tour guidance
- Support both manual and semi-autonomous operation
- Demonstrate usage of multiple embedded communication protocols
- Build a fully functional physical system (not simulation-based)

---
## Operating Modes

### 1. Manual Control Mode
- Rover is controlled using a joystick
- Used for navigation, testing, and demonstrations
- Provides full user control over movement

[![Manual Control Demo](https://img.youtube.com/vi/zEZRSlmEITk/0.jpg)](https://youtube.com/shorts/zEZRSlmEITk?feature=share)

📹 **Demo Video:** [Watch on YouTube](https://youtube.com/shorts/zEZRSlmEITk?feature=share)

---

### 2. Line Following Mode (Semi-Autonomous)
- Rover follows a predefined path using IR sensors
- Sensor-based decision making for navigation
- Minimal human intervention during operation

[![Line Following Demo](https://img.youtube.com/vi/xqltQpYXs9s/0.jpg)](https://youtube.com/shorts/xqltQpYXs9s?feature=share)

📹 **Demo Video:** [Watch on YouTube](https://youtube.com/shorts/xqltQpYXs9s?feature=share)

---


### 3. Interactive Tour Mode
- Plays pre-recorded audio explanations at specific locations
- Controlled through an onboard control panel
- Provides guided tour experience

---

## Hardware Used
- Arduino UNO
- 4-channel motor driver
- IR sensors (for line following)
- Joystick module
- RFID module (MFRC522)
- DFPlayer Mini (audio playback)
- RTC module
- DHT sensor
- 20x4 LCD display (HMI)
- External power supply
- Rover chassis and motors

---

## Software & Tools
- Embedded C / Arduino IDE
- Motor control logic
- Sensor-based navigation algorithms
- Audio playback control using DFPlayer Mini
- LCD-based HMI interface

---

## Communication Protocols
The project implements and demonstrates all three major embedded communication protocols:
- **SPI** – RFID module
- **I2C** – RTC and LCD display
- **UART** – DFPlayer Mini and serial debugging

---

## Media

### Rover Views
- Side and top views of the rover platform
- Control panel layout and internal wiring

Images available in:
/ Media