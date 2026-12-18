<div align="center">

# VEHICLE ACCIDENT DETECTION & EMERGENCY ALERT SYSTEM

**Detect the crash. Locate the vehicle. Call for help, automatically.**

![Arduino Nano](https://img.shields.io/badge/Arduino-Nano-89CFF0?style=for-the-badge&logo=arduino&logoColor=white&labelColor=0d1117)
![MPU6050](https://img.shields.io/badge/Sensor-MPU6050-89CFF0?style=for-the-badge&labelColor=0d1117)
![GSM](https://img.shields.io/badge/GSM-SIM800L-89CFF0?style=for-the-badge&labelColor=0d1117)
![GPS](https://img.shields.io/badge/GPS-Location_Tracking-89CFF0?style=for-the-badge&labelColor=0d1117)
![C++](https://img.shields.io/badge/Language-C++-89CFF0?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=0d1117)
![License](https://img.shields.io/badge/License-MIT-89CFF0?style=for-the-badge&labelColor=0d1117)

</div>

---

## // OVERVIEW

> An intelligent vehicle accident detection and emergency alert system that uses an MPU6050 accelerometer and gyroscope to analyse sudden acceleration changes, impact forces and vehicle orientation through a detection algorithm. Equipped with GPS and GSM modules, it automatically determines the vehicle's location, sends SMS alerts and initiates emergency calls upon detecting an accident, with an additional panic button for manual distress alerts.

<div align="center">
  <img src="accident-detection-circuit.PNG" alt="Accident detection circuit diagram" width="100%">
</div>

---

## // FEATURES

| | |
|---|---|
| **Crash detection** | MPU6050 accelerometer and gyroscope monitor acceleration changes, impact forces and vehicle orientation |
| **Detection algorithm** | Combines motion, impact and orientation data to decide whether an accident has happened |
| **Automatic location** | GPS module determines the vehicle's position at the moment of the accident |
| **SMS alerts** | SIM800L sends the alert and location to the emergency contact |
| **Emergency call** | Automatically places a call once an accident is detected |
| **Panic button** | Manual distress alert for emergencies that the sensor cannot detect |
| **Live status** | 16×2 I2C LCD shows the system status |
| **Local alarm** | Buzzer gives an audible warning |
| **Self-powered** | Runs from a 2×18650 battery pack with dedicated regulators for the logic and the GSM module |

---

## // HOW IT WORKS

```mermaid
flowchart TD
    A[MPU6050 sampling] --> B[Analyse acceleration change,<br/>impact force and orientation]
    B --> C{Accident detected?}
    C -- No --> A
    C -- Yes --> D[Buzzer and LCD warning]
    P[Panic button pressed] --> D
    D --> E[Read GPS location]
    E --> F[Send SMS alert with location]
    F --> G[Place emergency call]
```

1. The MPU6050 is read continuously.
2. The detection algorithm checks for sudden acceleration changes, a high impact force and an abnormal vehicle orientation.
3. When an accident is detected, or the panic button is pressed, the system raises the local alarm and reads the GPS position.
4. The SIM800L sends an SMS with the location and then places the emergency call.

---

## // HARDWARE

| Qty | Component | Purpose |
|:---:|---|---|
| 1 | Arduino Nano (ATmega328P) | Main controller |
| 1 | MPU6050 (GY-521) | Accelerometer and gyroscope |
| 1 | SIM800L GSM module | SMS and voice calls |
| 1 | GPS module | Vehicle location |
| 1 | 16×2 LCD with I2C backpack | Status display |
| 1 | Buzzer | Local audible alarm |
| 1 | Push button | Panic / manual alert |
| 1 | LM2596 buck converter, set to 5.0 V | Nano, MPU6050 and LCD |
| 1 | LM2596 buck converter, set to 4.0 V | SIM800L supply |
| 1 | 2×18650 holder with cells (7.4 V) | Power source |
| 1 | ON/OFF switch | Main power switch |
| 1 each | 1 kΩ and 2 kΩ resistors | Voltage divider on the SIM800L RX line |
| 1 | 1000 µF electrolytic capacitor | Smooths the SIM800L current spikes |

---

## // WIRING

| Module | Pin | Arduino Nano |
|---|---|---|
| SIM800L | TX | D10 |
| SIM800L | RX | D11, through the 1 kΩ / 2 kΩ divider |
| Panic button | one side | D2 (other side to GND, `INPUT_PULLUP`) |
| Buzzer | + | D4 (− to GND) |
| MPU6050 | SDA / SCL | A4 / A5 |
| 16×2 LCD (I2C) | SDA / SCL | A4 / A5 (shared I2C bus) |
| GPS module | TX / RX | Serial pins defined in the sketch |

**Power**

- 7.4 V battery → ON/OFF switch → both LM2596 modules.
- **5.0 V buck** → Nano `5V` pin, MPU6050 and LCD.
- **4.0 V buck** → SIM800L `VBAT`, with the 1000 µF capacitor across the supply.
- All grounds are common.
- Set each buck output with a multimeter **before** connecting the Nano or the SIM800L.
- The SIM800L draws short current peaks of up to about 2 A, so never power it from the Nano.

---

## // GETTING STARTED

```bash
git clone https://github.com/munaxxe/Vehicle-Accident-Detection-Munaxxe.git
cd Vehicle-Accident-Detection-Munaxxe
```

1. Install the **Arduino IDE**.
2. Install the libraries used by the sketch: `Wire` and `SoftwareSerial` (built in), `LiquidCrystal_I2C`, an MPU6050 library and a GPS parsing library such as `TinyGPS++`.
3. Open the sketch, then set the **emergency phone number** and the detection thresholds.
4. Select **Board: Arduino Nano**, choose the correct port and upload.
5. Insert a SIM card with airtime and SMS/call capability, and power the system.

---

## // USAGE

- **Automatic mode:** the system monitors the vehicle. On a detected accident it sounds the buzzer, gets the GPS location, sends the SMS and places the emergency call.
- **Manual mode:** press the panic button to send the same alert on demand.

Example alert:

```text
ACCIDENT DETECTED!
Location: https://maps.google.com/?q=<latitude>,<longitude>
```

---

## // ROADMAP

- [ ] Cancel window to stop false alarms
- [ ] Event logging to an SD card
- [ ] Web dashboard with live vehicle tracking
- [ ] ESP32 version with Wi-Fi / cloud alerts

---

## // DISCLAIMER

This is an engineering prototype built for learning and demonstration. It is not a certified safety device and should not replace professional vehicle safety systems. Alerts depend on GSM coverage and a valid GPS fix.

---

## // AUTHOR

**Munashe Walter Jojo**, Electronics Engineer, Harare, Zimbabwe

[![GitHub](https://img.shields.io/badge/GitHub-munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/munaxxe)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Munashe_Walter_Jojo-89CFF0?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://linkedin.com/in/munashe-walter-jojo)
[![Portfolio](https://img.shields.io/badge/Portfolio-munaxxe.co.zw-89CFF0?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0d1117)](https://munaxxe.co.zw)

---

<div align="center">

Released under the MIT License. If this project helped you, give it a star.

</div>
