## CODE FOR WIFI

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

## CODE FOR RFID
#include <SPI.h>
#include <MFRC522.h>

#define SS_PIN 5
#define RST_PIN 22

MFRC522 rfid(SS_PIN, RST_PIN);

void setup() {
    Serial.begin(115200);

    SPI.begin();
    rfid.PCD_Init();

    Serial.println("=== MAKO ZERO RFID MODULE INITIALIZED ===");
    Serial.println("Scan RFID Card...");
}

void loop() {

    // Detect New RFID Card
    if (!rfid.PICC_IsNewCardPresent()) {
        return;
    }

    // Read RFID Card
    if (!rfid.PICC_ReadCardSerial()) {
        return;
    }

    Serial.print("RFID UID : ");

    for (byte i = 0; i < rfid.uid.size; i++) {

        Serial.print(rfid.uid.uidByte[i] < 0x10 ? " 0" : " ");
        Serial.print(rfid.uid.uidByte[i], HEX);
    }

    Serial.println();
    Serial.println("Access Token Detected");
    Serial.println("----------------------------");

    rfid.PICC_HaltA();
}

## CODE FOR BLE
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

void setup() {

    Serial.begin(115200);

    SerialBT.begin("MAKO_ZERO");

    Serial.println("=== MAKO ZERO BLE MODULE INITIALIZED ===");
    Serial.println("Bluetooth Device Ready");
}

void loop() {

    // Check Incoming Bluetooth Data
    if (SerialBT.available()) {

        char incoming = SerialBT.read();

        Serial.print("Received via Bluetooth : ");
        Serial.println(incoming);
    }

    // Send Status Message
    SerialBT.println("MAKO ZERO ACTIVE");

    delay(3000);
}
