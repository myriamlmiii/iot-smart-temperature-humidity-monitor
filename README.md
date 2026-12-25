# IoT Temperature & Humidity Monitoring System

**[Run the interactive demo ↗](https://myriamlmiii.github.io/myriamlmiii/#climate)** · [Experiment index](https://github.com/myriamlmiii/myriamlmiii/blob/main/PROJECTS.md)

What should the display do when a sensor misses a reading? Replay twelve simulated samples. The sixth lacks a temperature. The dashboard keeps the last valid reading, counts rejected rows and converts temperature on request.

### Run the example locally

I built this standalone JavaScript example to make the project easy to try. It runs on Node.js 20 or newer with no packages, sign-in or external services. The browser and command line use the same calculation.

```sh
node demo/climate.js '[7, "°C"]'
node --test demo/climate.test.cjs
```

[Implementation](demo/climate.js) · [Tests](demo/climate.test.cjs) · [Example input and output](demo/example.json)

**Original project stack** · Python · Flask · Raspberry Pi · DHT11

---

**CSC 3329 - Introduction to IoT & Big Data Streaming - Fall 2024**

Real-time environmental monitoring system using DHT11 sensor and Raspberry Pi with web dashboard.

## 🎥 Project Demonstration

[![IoT Temperature & Humidity Monitoring System Demo](https://img.youtube.com/vi/CnK53f1SOVg/0.jpg)](https://youtube.com/shorts/CnK53f1SOVg)

*Click the image above to watch the full demonstration*

## 📖 Documentation
- [Report with all steps ](https://github.com/myriamlmiii/iot-smart-temperature-humidity-monitor/blob/main/Report.docx) - Complete technical documentation and implementation details

## 🛠️ Technical Implementation

### Hardware Components
- Raspberry Pi
- DHT11 Temperature/Humidity Sensor
- GPIO Pin connections (VCC, Data, Ground)

### Software Stack
- Python with Flask web framework
- Adafruit DHT library
- HTML/CSS/JavaScript frontend
- Real-time data visualization

### Key Features
- Real-time sensor data collection
- Web-based dashboard
- Temperature unit conversion (Celsius/Fahrenheit)
- Data export to CSV
- Error handling and data validation

## 👥 Team
- Maria CHMITE
- Salim EL GHERSSE  
- Meriem LMOUBARIKI
- Nouamane ZANBOUI
- Abdellahi BEDDI

**Supervised by:** Nabil BENAMAR

## 📝 Project Details
This midterm project for **CSC 3329 - Introduction to IoT & Big Data Streaming** demonstrates practical implementation of IoT principles including sensor integration, data streaming, and real-time web-based monitoring systems.
