# MODULAR-ADVANCED-KEY-OPERATIONS
MAKO ZERO is a DIY offensive security and wireless reconnaissance platform built using the ESP32 Development Board and Arduino Mega 2560. The system combines Wi-Fi reconnaissance, Bluetooth scanning, and dual RFID technologies into a modular embedded cybersecurity platform.

## Key Features
- Wi-Fi reconnaissance and nearby network scanning
- Bluetooth device detection and monitoring
- Dual RFID reader integration
- RFID UID detection and authentication testing
- Expandable modular hardware architecture
- Embedded wireless experimentation platform

---

## Hardware Components
- ESP32 Development Board
- Arduino Mega 2560
- MFRC522 RFID Reader Module
- EM-18 RFID Reader Module
- Bluetooth Module

---

## Software & Technologies
- Embedded C/C++
- Arduino IDE
- ESP32 Wi-Fi Libraries
- ESP32 BLE Libraries
- Serial Communication Protocols

---

## System Architecture
- ESP32 acts as the primary wireless communication and scanning controller.
- Arduino Mega provides GPIO expansion and peripheral interfacing.
- MFRC522 and EM-18 modules perform RFID detection and UID processing.
- Bluetooth module enables nearby device discovery and monitoring.

---

## Applications
- Wireless reconnaissance
- RFID access-control demonstrations
- Embedded cybersecurity research
- IoT security experimentation
- Educational security projects

---

## Project Status
Active Development

---

## Disclaimer
MAKO ZERO is developed strictly for educational, research, and authorised testing purposes only.


##CODE FOR WIFI
#include <WiFi.h>

void setup() {
  Serial.begin(115200);

  WiFi.mode(WIFI_STA);
  WiFi.disconnect();

  Serial.println("MAKO ZERO STARTED");

  int n = WiFi.scanNetworks();

  for(int i=0;i<n;i++) {
    Serial.println(WiFi.SSID(i));
  }
}

void loop() {
}



