<div align="center">

# SMART VEHICLE PLATFORM

**Two independent circuits, one project: an automatic accident alert system and an Android-controlled Bluetooth car.**

![Arduino Nano](https://img.shields.io/badge/Arduino-Nano-89CFF0?style=for-the-badge&logo=arduino&logoColor=white&labelColor=0d1117)
![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-89CFF0?style=for-the-badge&logo=espressif&logoColor=white&labelColor=0d1117)
![MPU6050](https://img.shields.io/badge/Sensor-MPU6050-89CFF0?style=for-the-badge&labelColor=0d1117)
![SIM800L](https://img.shields.io/badge/GSM-SIM800L-89CFF0?style=for-the-badge&labelColor=0d1117)
![Dabble](https://img.shields.io/badge/Android_App-Dabble-89CFF0?style=for-the-badge&logo=android&logoColor=white&labelColor=0d1117)
![C++](https://img.shields.io/badge/Language-C++-89CFF0?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=0d1117)
![License](https://img.shields.io/badge/License-MIT-89CFF0?style=for-the-badge&labelColor=0d1117)

</div>

---

## // OVERVIEW

This project is made of **two separate circuits that came together on the same vehicle platform**. Each has its own microcontroller, its own regulators and its own code, so either one can be built, powered and used on its own. They can share one 2×18650 battery pack, but there are **no signal connections between them**.

| | Circuit 1 | Circuit 2 |
|---|---|---|
| **Name** | Accident Detection & Emergency Alert System | Bluetooth-Controlled Car |
| **Controller** | Arduino Nano | ESP32 (WROOM-32) |
| **What it does** | Detects a crash, locates the vehicle and calls for help | Drives the car from an Android phone |
| **Control** | Fully automatic, plus a panic button | Bluetooth, using the **Dabble** Android app |
| **Key parts** | MPU6050, SIM800L, GPS module, 16×2 LCD, buzzer | L298N motor driver, 2 DC motors |

```mermaid
flowchart LR
    BAT["2×18650 pack · 7.4 V<br/>shared or separate"]
    PH["Android phone<br/>Dabble app"]
    CT["Emergency contact"]
    subgraph C1["CIRCUIT 1 · Accident Detection"]
        B1["LM2596 · 5.0 V"] --> NANO["Arduino Nano<br/>MPU6050 · LCD · buzzer · button"]
        B2["LM2596 · 4.0 V"] --> GSM["SIM800L GSM + GPS"]
        NANO --- GSM
    end
    subgraph C2["CIRCUIT 2 · Bluetooth Car"]
        B3["LM2596 · 5.0 V"] --> ESP["ESP32"]
        ESP --> DRV["L298N driver"]
        DRV --> MOT["Left and right motors"]
    end
    BAT --> B1
    BAT --> B2
    BAT --> B3
    BAT --> DRV
    PH -. Bluetooth .-> ESP
    GSM -. SMS and call .-> CT
```

---

## // CIRCUIT 1 · ACCIDENT DETECTION & EMERGENCY ALERT SYSTEM

> An intelligent vehicle accident detection and emergency alert system that uses an MPU6050 accelerometer and gyroscope to analyse sudden acceleration changes, impact forces and vehicle orientation through a detection algorithm. Equipped with GPS and GSM modules, it automatically determines the vehicle's location, sends SMS alerts and initiates emergency calls upon detecting an accident, with an additional panic button for manual distress alerts.

<div align="center">
  <img src="accident-detection-circuit.PNG" alt="Accident detection circuit diagram" width="100%">
</div>

### Features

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

### How it works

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

### Hardware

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

### Wiring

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
- Set each buck output with a multimeter **before** connecting the Nano or the SIM800L.
- The SIM800L draws short current peaks of up to about 2 A, so never power it from the Nano.

---

## // CIRCUIT 2 · ESP32 BLUETOOTH-CONTROLLED CAR

A two-motor car (one motor on the left, one on the right) driven by an L298N motor driver and controlled from an Android phone over Bluetooth. The ESP32 receives the commands from the **Dabble** app's **Gamepad** module, so no custom app is needed.

<div align="center">
  <img src="esp32-car-circuit.PNG" alt="ESP32 Bluetooth car circuit diagram" width="100%">
</div>

### Control app

| | |
|---|---|
| **App** | **Dabble** by STEMpedia (Android) |
| **Module** | Gamepad |
| **Bluetooth name** | `MyBluetoothCar` |
| **Library** | `DabbleESP32` |

| D-pad button | Action |
|---|---|
| Up | Forward |
| Down | Reverse |
| Left / Right | Pivot turn |
| Released | Stop |

### Hardware

| Qty | Component | Purpose |
|:---:|---|---|
| 1 | ESP32 DevKit (38-pin, ESP32-WROOM-32) | Controller with built-in Bluetooth |
| 1 | L298N motor driver | Drives the two motors |
| 2 | DC gear motors (one left, one right) | Drive wheels |
| 1 | LM2596 buck converter, set to 5.0 V | Powers the ESP32 |
| 1 | 2×18650 holder with cells (7.4 V) | Power source |
| 1 | 3 A fuse | Overcurrent protection |
| 1 | ON/OFF switch | Main power switch |
| 2 | 100 nF ceramic capacitors | One across each motor, to reduce noise |
| 1 | 470 µF electrolytic capacitor | Stabilises the ESP32 5 V supply |

### Wiring

| L298N pin | ESP32 pin | Function |
|---|---|---|
| ENA | GPIO22 | Right motor speed (PWM) |
| IN1 | GPIO16 | Right motor direction |
| IN2 | GPIO17 | Right motor direction |
| IN3 | GPIO18 | Left motor direction |
| IN4 | GPIO19 | Left motor direction |
| ENB | GPIO23 | Left motor speed (PWM) |

- **Right motor** on `OUT1` / `OUT2`, **left motor** on `OUT3` / `OUT4`.
- Remove the **ENA and ENB jumpers** on the L298N, because the speed is set by PWM from GPIO22 and GPIO23.
- Keep the **5V-EN jumper** on, and connect the L298N `GND` to the ESP32 `GND`.

**Power**

- 7.4 V battery → fuse → ON/OFF switch → L298N `12V` terminal and the LM2596 input.
- **5.0 V buck** → ESP32 `5V` pin, with the 470 µF capacitor across it.
- Set the buck output with a multimeter **before** connecting the ESP32.
- Do not connect USB and the battery supply to the ESP32 at the same time.

---

## // POWER · SHARING THE BATTERY PACK

- Each circuit has its own regulator(s), switch and wiring, so they work independently.
- To share one pack, wire both circuits to the same 2×18650 (7.4 V) pack through their own switches, with a common ground.
- The shared pack must supply the motor current of the car and the SIM800L peaks together, so use high-discharge cells.
- If one pack is not enough, simply give each circuit its own pack.

---

## // GETTING STARTED

```bash
git clone https://github.com/Munaxxe/Car-Accident-Detection-Munaxxe.git
cd Car-Accident-Detection-Munaxxe
```

**Circuit 1 · Accident detection**

1. Install the **Arduino IDE** and select **Board: Arduino Nano**.
2. Install the libraries used by the sketch: `Wire` and `SoftwareSerial` (built in), `LiquidCrystal_I2C`, an MPU6050 library and a GPS parsing library such as `TinyGPS++`.
3. Set the **emergency phone number** and the detection thresholds in the sketch, then upload.
4. Insert a SIM card with airtime and SMS/call capability and power the system.

**Circuit 2 · Bluetooth car**

1. Install the **ESP32 board package, version 2.x** (the sketch uses `ledcSetup` and `ledcAttachPin`, which were removed in 3.0) and select **ESP32 Dev Module**.
2. Install the **DabbleESP32** library from the Library Manager.
3. Upload the sketch to the ESP32.
4. Install **Dabble** from the Google Play Store on your Android phone.

---

## // USAGE

**Circuit 1 · Accident detection**

- **Automatic mode:** the system monitors the vehicle. On a detected accident it sounds the buzzer, gets the GPS location, sends the SMS and places the emergency call.
- **Manual mode:** press the panic button to send the same alert on demand.

```text
ACCIDENT DETECTED!
Location: https://maps.google.com/?q=<latitude>,<longitude>
```

**Circuit 2 · Bluetooth car**

1. Power the car and enable Bluetooth on the phone.
2. Open **Dabble**, tap the Bluetooth icon and connect to **`MyBluetoothCar`**.
3. Open the **Gamepad** module and drive with the D-pad.

---

## // ROADMAP

- [ ] Accident detection: cancel window to stop false alarms
- [ ] Accident detection: event logging to an SD card
- [ ] Accident detection: web dashboard with live vehicle tracking
- [ ] Car: variable speed control from the Dabble joystick
- [ ] One shared power board for both circuits

---

## // DISCLAIMER

This is an engineering prototype built for learning and demonstration. The accident detection circuit is not a certified safety device and should not replace professional vehicle safety systems. Alerts depend on GSM coverage and a valid GPS fix.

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
