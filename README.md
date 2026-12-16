# 🏥 NaviGuide+
### Smart Hospital Navigation, Health Monitoring & Autonomous Wheelchair Assistance

**NaviGuide+** is an IoT-integrated smart healthcare solution designed to improve hospital accessibility and patient assistance. It combines Flutter-based indoor navigation, real-time patient health monitoring, and autonomous wheelchair assistance to create a smarter and more accessible hospital environment.

The system aims to simplify hospital navigation, monitor essential patient health parameters, and assist individuals with mobility difficulties through IoT and automation technologies.

---

## 🎯 Objectives

- Develop a smart indoor navigation system for hospitals.
- Provide shortest-path navigation using the Dijkstra algorithm.
- Enable voice-assisted and wheelchair-accessible navigation.
- Monitor patient health parameters in real time using IoT sensors.
- Develop an autonomous wheelchair assistance prototype.
- Integrate mobile applications, IoT devices, and cloud services.

## ✨ Key Features

### 📍 Smart Indoor Navigation
- Interactive hospital floor maps.
- QR-code-based location identification.
- Shortest-path calculation using Dijkstra's algorithm.
- Voice-assisted and multilingual navigation.
- Wheelchair-friendly route planning.

### ❤️ Patient Health Monitoring
- Real-time health parameter monitoring.
- Integration with ESP32 and IoT sensors.
- Monitoring of heart rate, SpO₂, and body temperature.
- Firebase-based data storage and abnormal-condition alerts.

### ♿ Autonomous Wheelchair Assistance
- Prototype of an autonomous wheelchair system.
- QR-code-based location identification.
- Obstacle detection and avoidance.
- Integration with hospital navigation data.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Mobile Application | Flutter, Dart |
| Backend & Database | Firebase, Cloud Firestore |
| Authentication | Firebase Authentication |
| Cloud Notifications | Firebase Cloud Messaging |
| Microcontroller | ESP32 |
| Programming | C++, Dart |
| Embedded Development | Arduino IDE |
| Navigation Algorithm | Dijkstra's Algorithm |
| Communication | Wi-Fi, IoT |

## 🔌 Hardware Components

- ESP32 Development Board
- MAX30102 Heart Rate and SpO₂ Sensor
- Temperature Sensor (MLX90614 / DS18B20)
- ESP32-CAM
- HC-SR04 Ultrasonic Sensor
- L298N Motor Driver
- DC Motors
- Power Supply and Connecting Components

## 🏗️ System Architecture

NaviGuide+ consists of three major modules:

1. **Mobile Application:** Provides hospital navigation, route planning, and voice assistance.
2. **Health Monitoring Module:** Collects patient health data through IoT sensors and sends it to Firebase.
3. **Autonomous Wheelchair Module:** Uses location identification and obstacle detection to assist wheelchair navigation.

The modules communicate through Firebase and connected ESP32 devices to provide an integrated healthcare solution.

## 📱 Application Workflow

1. Users access the hospital navigation application.
2. QR codes help identify the user's current indoor location.
3. The application calculates the shortest available route.
4. Voice guidance assists users throughout navigation.
5. IoT sensors collect patient health information.
6. Health data is transmitted to Firebase for monitoring.
7. The wheelchair prototype uses location and sensor information to assist movement.

## 🚀 Project Goal

To develop an accessible, intelligent, and connected hospital assistance system by integrating mobile application development, Internet of Things (IoT), cloud computing, and automation.

## 👩‍💻 Project Information

- **Project Name:** NaviGuide+
- **Domain:** Internet of Things (IoT), Healthcare Technology, Mobile Application Development
- **Project Type:** Final Year B.Tech Project
- **Development Team:** 4 Members
- **Institution:** Mohandas College of Engineering and Technology

## 📌 Project Status

Currently under development.

---

*Making healthcare smarter, navigation easier, and patient assistance more accessible.*
