# Smart Blind Stick for Visually Impaired People

An IoT-enabled, multi-sensor assistive navigation device designed to improve the safety, mobility, and independence of visually impaired individuals.

## 📌 Project Overview

Traditional white canes mainly detect obstacles through physical contact and cannot provide early warnings for hazards such as water, slippery surfaces, or sudden falls.

The Smart Blind Stick addresses these limitations by integrating multiple sensors and communication technologies into a single affordable and portable system. The system uses an Arduino UNO as the central microcontroller and provides real-time hazard detection, audio feedback, fall detection, and emergency SMS communication.

## 🎯 Objectives

- Detect obstacles before physical contact.
- Detect wet or slippery surfaces.
- Detect sudden movements and possible falls.
- Provide immediate audio feedback to the user.
- Send emergency SMS alerts to a predefined contact.
- Provide a manual SOS facility.
- Develop a low-cost, portable, and easy-to-use assistive device.

## ✨ Features

### Obstacle Detection
The HC-SR04 ultrasonic sensor detects nearby obstacles up to 100 cm and activates an intermittent buzzer alert.

### Water Detection
The water sensor detects moisture on the ground and generates a continuous buzzer warning to indicate a potentially slippery surface.

### Fall Detection
The MPU6050 accelerometer and gyroscope monitor sudden changes in movement. If sudden movement is detected and the stick remains stationary for approximately 15 seconds, the system classifies the situation as a possible fall.

### Emergency GSM Alert
The SIM800L GSM module sends an emergency SMS to a predefined contact when a fall is confirmed.

### Manual SOS
A push button allows the user to manually request assistance. When pressed, the system generates a confirmation beep and sends an SOS message.

### Audio Feedback
Different buzzer patterns are used for different events such as obstacle detection, water detection, sudden movement, fall detection, and SOS activation.

## 🛠️ Hardware Components

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- Water Sensor
- MPU6050 Accelerometer and Gyroscope
- SIM800L GSM Module
- Passive Buzzer
- Push Button
- Resistors
- Lithium-ion Battery
- Capacitor
- Jumper Wires

## ⚙️ System Working

The Arduino UNO continuously receives data from the connected sensors and applies threshold-based decision logic to identify different hazards.

1. The Arduino UNO initializes all sensors and modules.
2. The ultrasonic sensor continuously measures the distance of nearby objects.
3. If an obstacle is detected within 100 cm, an intermittent buzzer alert is generated.
4. The water sensor monitors the ground for moisture.
5. If water is detected beyond the predefined threshold, a continuous buzzer warning is generated.
6. The MPU6050 monitors acceleration and movement.
7. A sudden movement triggers a short buzzer alert.
8. If the stick remains stationary for approximately 15 seconds after the sudden movement, a possible fall is detected.
9. The GSM module sends an emergency SMS to a predefined contact.
10. The SOS button allows the user to manually trigger an emergency SMS.

## 🔌 Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Ultrasonic TRIG | D9 |
| Ultrasonic ECHO | D10 |
| Buzzer | D6 |
| Water Sensor | A0 |
| SOS Button | D2 |
| GSM TX | D7 |
| GSM RX | D8 |
| MPU6050 SDA | A4 |
| MPU6050 SCL | A5 |

## 💻 Software and Tools

- Arduino IDE
- Proteus

### Libraries Used

- Wire.h
- MPU6050.h
- SoftwareSerial

## 🧪 Methodology

The project was developed through a systematic process consisting of sensor integration, threshold-based logic development, simulation, testing, and performance validation.

### 1. Sensor Integration
The ultrasonic sensor, water sensor, and MPU6050 were integrated with the Arduino UNO to collect environmental and motion data.

### 2. Threshold-Based Logic
Specific threshold values were used to interpret sensor readings and identify different hazard conditions.

### 3. Simulation and Testing
Individual modules were tested before integrating the complete system. The system was tested for obstacle detection, water detection, sudden movement, fall conditions, and emergency alerts.

### 4. Performance Validation
The complete system was tested under different scenarios to verify sensor response, decision-making, and alert generation.

## 📊 Results

The Smart Blind Stick successfully demonstrated:

- 100 cm obstacle detection range.
- Wet surface detection.
- Sudden movement detection.
- Possible fall detection.
- Emergency SMS transmission.
- Manual SOS functionality.
- Distinct buzzer patterns for different hazards.
- Real-time multi-sensor integration.

The system provides a low-cost and practical approach for assistive navigation and emergency support.

## ⚠️ Limitations

The current system uses threshold-based decision logic. Therefore, sudden non-critical movements may sometimes result in false fall detection.

The system is primarily designed for short-range navigation and basic hazard detection.

## 🚀 Future Scope

The project can be further improved by adding:

- AI-powered object recognition and classification.
- GPS-based real-time location tracking.
- Voice assistant integration.
- Haptic feedback.
- Advanced fall-detection algorithms.
- Improved power optimization.
- Smart navigation assistance.

## 📁 Project Structure

```text
Blind-Stick-project/
│
├── Smart Stick for Blind People.pdsprj (1)/
│   ├── FIRMWARE.XML
│   ├── PROJECT.XML
│   ├── ROOT.CDB
│   ├── ROOT.DSN
│   ├── ROOT.pdsprj.MSI.AYUSH.workspace
│   └── SCRIPTS/
│       └── PWRRAILS.DAT
│
├── Synopsis Report (3).pdf
├── final report.pdf
└── README.md



## 👨‍💻 Author

### Ayush Dixit

🎓 Computer Science Student  
