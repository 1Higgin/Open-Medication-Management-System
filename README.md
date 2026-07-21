# OpenDose

### Modular ESP32 Medication Management Platform

![Status](https://img.shields.io/badge/Status-Concept%20Development-blue)
![Platform](https://img.shields.io/badge/Platform-ESP32-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Overview

**OpenDose** is an open-source ESP32-based medication management platform designed to improve medication adherence while remaining simple, modular, and affordable.

Unlike many commercial products that mechanically dispense medication, OpenDose focuses on **monitoring, reminders, compliance logging, and expandability**. It can operate as a standalone reminder device or integrate with standard pill organisers using interchangeable sensing methods.

The goal is to create a reusable electronic platform rather than a disposable smart pill box.

---

## Project Goals

* Simple and reliable medication reminders
* Record medication compliance
* Modular hardware architecture
* Long battery life
* Offline-first operation
* Open-source hardware and software
* Easy to customise
* Suitable for future expansion

---

## Planned Features

### Core Features

* ESP32-based controller
* Small colour display
* Simple user interface
* Medication reminders
* Audible, visual and vibration alerts
* Local data storage
* Rechargeable battery
* USB-C charging

### Monitoring

* Manual dose confirmation
* Lid-open detection
* Missed dose detection
* Daily, weekly and monthly compliance statistics
* Medication history

### Connectivity (Optional)

* Bluetooth LE
* Wi-Fi
* Home Assistant integration
* CSV data export
* Firmware updates

---

## Sensor Options Under Investigation

OpenDose is designed to support multiple sensing technologies.

* Push-button confirmation
* Reed switch + magnet
* Hall-effect sensor
* Microswitch
* Optical interrupter
* Infrared beam
* Capacitive sensing
* Load-cell (weight detection)
* Accelerometer
* Time-of-Flight proximity sensing
* Camera-based pill recognition
* RFID
* NFC

Each method will be evaluated for:

* Cost
* Accuracy
* Reliability
* Power consumption
* Ease of manufacture

---

## Planned Hardware

### Microcontrollers

* ESP32-C3
* ESP32-C6
* ESP32-S3

### Displays

* IPS TFT
* OLED
* AMOLED
* E-paper

### Other Hardware

* RTC
* RGB status LED
* Piezo buzzer
* Vibration motor
* LiPo battery
* USB-C charging
* Optional microSD storage

---

## Repository Structure

```text
OpenDose/
│
├── docs/
│   ├── Engineering Notebook
│   ├── Design Documents
│   ├── Hardware Notes
│   └── Research
│
├── firmware/
│   ├── Prototype
│   ├── Stable
│   └── Experimental
│
├── hardware/
│   ├── Schematics
│   ├── PCB
│   └── Bill of Materials
│
├── enclosure/
│   ├── STL
│   ├── STEP
│   └── CAD
│
├── images/
│
├── LICENSE
│
└── README.md
```

---

## Development Roadmap

### Phase 1

* Basic reminder device
* Display
* Single button
* Local logging

### Phase 2

* Lid sensing
* Statistics
* Better user interface

### Phase 3

* Bluetooth
* Phone synchronisation
* Home Assistant integration

### Phase 4

* Modular sensor support
* Companion application
* Advanced reporting

### Phase 5

* AI-assisted pill recognition
* Multi-user support
* Caregiver features

---

## Design Philosophy

OpenDose is designed around a few key principles:

* Simplicity over unnecessary complexity.
* Reliability before features.
* Low power consumption.
* Modular hardware.
* User privacy by default.
* Reusable electronics.
* Compatibility with standard medication organisers whenever possible.

---

## Current Status

This project is currently in the concept and design stage.

Research is ongoing into:

* Hardware selection
* Sensor technologies
* User interface
* Power optimisation
* Mechanical design
* Firmware architecture

---

## License

This project is intended to be released under the MIT License unless future requirements suggest a different open-source licence.

---

## Contributions

Suggestions, testing, hardware ideas, firmware improvements and documentation contributions are welcome.

---

## Disclaimer

OpenDose is intended as a medication reminder and monitoring platform. It is **not** a medical device and should not be relied upon as the sole means of ensuring medication is taken correctly. Users should always follow the advice of qualified healthcare professionals.
