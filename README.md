# 💧 Smart Water Management System

> End-to-end IoT solution for real-time water monitoring and control — from embedded firmware to mobile app.

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=eclipsemosquitto&logoColor=white)

---

## 📌 Overview

This project provides a complete smart water management system that enables users to **monitor water levels, flow, and consumption in real time** through a web dashboard and a mobile app. The ESP32 microcontroller reads sensor data and publishes it via MQTT to a Node.js backend, which stores it in MongoDB and serves it to both the React dashboard and the Flutter app.

---

## 🏗 Architecture

```
[ ESP32 + Sensors ]
        │  MQTT
        ▼
[ Node.js Backend ] ──── [ MongoDB ]
        │
   ┌────┴────┐
   ▼         ▼
[ React   [ Flutter
 Dashboard]  App ]
```

---

## ✨ Features

- 📡 **Real-time monitoring** — live sensor data via MQTT
- 📊 **Web dashboard** — React interface with charts and alerts
- 📱 **Mobile app** — Flutter app for iOS & Android
- 🗄 **Data persistence** — historical data stored in MongoDB
- ⚡ **ESP32 firmware** — low-power embedded code for sensor reading
- 🔔 **Alerts** — notifications when values exceed thresholds

---

## 🛠 Tech stack

| Layer | Technology |
|-------|-----------|
| Embedded | ESP32, C++ (Arduino framework) |
| Communication | MQTT (Mosquitto broker) |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Web frontend | React.js |
| Mobile | Flutter (Dart) |

---

## 📁 Project structure

```
Smart-Water-Management-System/
├── firmware/          # ESP32 Arduino code
├── backend/           # Node.js + Express API
├── dashboard/         # React web app
├── mobile/            # Flutter mobile app
└── docs/              # Architecture & diagrams
```

---

## 🚀 Getting started

### Prerequisites

- Node.js >= 18
- Flutter SDK >= 3.0
- MongoDB (local or Atlas)
- MQTT broker (Mosquitto)
- Arduino IDE + ESP32 board support

### Backend

```bash
cd backend
npm install
cp .env.example .env   # add your MongoDB URI and MQTT config
npm start
```

### React dashboard

```bash
cd dashboard
npm install
npm run dev
```

### Flutter app

```bash
cd mobile
flutter pub get
flutter run
```

### ESP32 firmware

Open `firmware/main.ino` in Arduino IDE, update your Wi-Fi credentials and MQTT broker address, then flash to your ESP32.

---

## 🔌 Environment variables

Create a `.env` file in `/backend`:

```env
MONGODB_URI=your_mongodb_uri
MQTT_BROKER=mqtt://localhost:1883
PORT=3000
```

---

## 📄 License

MIT — see [LICENSE](./LICENSE) for details.

---

<p align="center">Made with ❤️ by <a href="https://github.com/youssefbourtoua1">Youssef Bourtoua</a></p>
