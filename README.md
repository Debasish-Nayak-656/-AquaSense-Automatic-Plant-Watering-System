# 🌱 AquaSense — Automatic Plant Watering System

> An Arduino-based smart plant watering system that monitors soil moisture in real time and automatically activates a water pump when the soil becomes dry — zero manual effort required.

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Arduino_IDE_2.x-teal?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-~₹800-green?style=for-the-badge)
![Build Time](https://img.shields.io/badge/Build_Time-Under_1_Week-orange?style=for-the-badge)

---

## 📌 Table of Contents
- [About the Project](#about-the-project)
- [Hardware Components](#hardware-components)
- [Circuit & Pin Connections](#circuit--pin-connections)
- [Software & Libraries](#software--libraries)
- [How to Run](#how-to-run)
- [Calibration](#calibration)
- [Serial Monitor Output](#serial-monitor-output)
- [Future Improvements](#future-improvements)

---

## 🔍 About the Project

Plants suffer from overwatering and underwatering due to human error. This system solves that with a simple feedback loop:

```
Read Soil Moisture → Compare vs Threshold → Pump ON (dry) or Pump OFF (moist) → Repeat every 3s
```

**Key features:**
- ✅ Reads soil moisture every 3 seconds
- ✅ Auto-activates pump for 5 seconds when soil is dry
- ✅ Auto-shuts pump off after watering
- ✅ Live Serial Monitor output with moisture % and raw values
- ✅ Built-in LED indicator (ON = pump running)
- ✅ Fully configurable threshold, pump time, and check interval

---

## 🔧 Hardware Components

| Component | Specification | Qty | Cost (INR) |
|---|---|---|---|
| Arduino Uno | ATmega328P, 5V | 1 | ₹350 |
| Soil Moisture Sensor | Analog + Digital output | 1–2 | ₹60 each |
| 5V Relay Module | Single channel, Active LOW | 1 | ₹50 |
| Submersible Mini Pump | 3V–5V DC, 120 L/H | 1 | ₹120 |
| 9V Battery + Connector | Alkaline | 1 | ₹40 |
| Plastic Tubing | 5–6 mm diameter | 30 cm | ₹30 |
| Jumper Wires | Male-to-Male & Male-to-Female | 20+ | ₹40 |
| Breadboard | 830 tie-points | 1 | ₹40 |
| Water Container | Any plastic bottle / tub | 1 | ₹0 |
| **Total** | | | **~₹730–800** |

---

## ⚡ Circuit & Pin Connections

### Arduino Uno Pin Map

| Arduino Pin | Connected To | Notes |
|---|---|---|
| `A0` | Soil sensor `AOUT` | Reads 0–1023 (1023 = dry) |
| `Pin 7` | Relay module `IN` | Active LOW logic |
| `Pin 13` | LED anode (+) | HIGH = pump running |
| `5V` | Sensor VCC + Relay VCC | Power rail |
| `GND` | Sensor GND + Relay GND | Common ground |
| `Vin` | Pump (+) via relay NO terminal | Through relay |

### Relay Wiring

```
Relay COM  ──→  Power supply positive (+)
Relay NO   ──→  Pump positive (+)
Relay NC   ──→  (leave unconnected)
Relay IN   ──→  Arduino Pin 7
Relay VCC  ──→  Arduino 5V
Relay GND  ──→  Arduino GND
```

> **Important:** Relay is **Active LOW** — `Pin 7 = LOW` closes the circuit and starts the pump. `Pin 7 = HIGH` opens the circuit and stops the pump.

---

## 💻 Software & Libraries

### Tools Used

| Tool | Version | Purpose |
|---|---|---|
| Arduino IDE | 2.x (latest) | Write, compile, upload sketch |
| Serial Monitor | Built-in | Live sensor readings & debug |
| Arduino C++ | Built-in | Programming language |

### Libraries

No external libraries required. Uses **Arduino core only:**

| Function | Purpose |
|---|---|
| `analogRead(A0)` | Read soil moisture sensor (0–1023) |
| `map(val, 1023, 0, 0, 100)` | Convert raw value → moisture % |
| `constrain(val, 0, 100)` | Clamp percentage to valid range |
| `digitalWrite(pin, HIGH/LOW)` | Control relay and LED |
| `delay(ms)` | Pump run time + check interval |
| `Serial.print()` | Live output to Serial Monitor |

### Configurable Settings (top of `.ino` file)

```cpp
const int SOIL_SENSOR_PIN = A0;   // Analog pin for sensor
const int RELAY_PIN       = 7;    // Relay signal pin
const int DRY_THRESHOLD   = 600;  // Raw ADC value — above = dry
const int PUMP_ON_TIME    = 5000; // Pump ON duration in ms (5 sec)
const int CHECK_INTERVAL  = 3000; // Soil check interval in ms (3 sec)
```

---

## 🚀 How to Run

1. **Install Arduino IDE** from [arduino.cc/en/software](https://arduino.cc/en/software)
2. **Open** `AutoPlantWatering.ino` in the IDE
3. **Connect** Arduino Uno to your PC via USB
4. Go to `Tools → Board → Arduino Uno`
5. Go to `Tools → Port → select your COM port`
6. Click **Upload** (→ icon) or press `Ctrl + U`
7. Open **Serial Monitor** (`Ctrl + Shift + M`) at **9600 baud**
8. Place sensor in soil and watch live readings!

---

## 🎛️ Calibration

Every sensor behaves slightly differently. Follow these steps:

1. Open Serial Monitor after uploading
2. Insert sensor in **completely dry soil** → note the raw value (typically 700–900)
3. Insert sensor in **fully wet soil** → note the raw value (typically 200–400)
4. Set `DRY_THRESHOLD` to a value between those two readings (e.g. `600`)
5. Re-upload and test

---

## 📟 Serial Monitor Output

```
╔══════════════════════════════════════╗
║   AquaSense — Plant Watering System  ║
╚══════════════════════════════════════╝
Monitoring soil every 3 seconds...

Moisture: 15% | Raw: 868 | DRY  ▶ Activating pump...
  >> Pump ON
Moisture: 71% | Raw: 296 | MOIST ✔ No action needed.
Moisture: 69% | Raw: 314 | MOIST ✔ No action needed.
```

---

## 🔮 Future Improvements

- [ ] Add **ESP32 WiFi** + Blynk app for mobile alerts
- [ ] Add **OLED display** to show moisture % without Serial Monitor
- [ ] Add **DHT11** sensor for temperature & humidity monitoring
- [ ] Add **RTC module** for scheduled watering at set times
- [ ] Add **multiple sensors** for multiple plants
- [ ] Add **solar panel** for outdoor, off-grid operation

---

## 📁 File Structure

```
AquaSense-Project/
├── AutoPlantWatering.ino   ← Upload this to Arduino
└── README.md               ← This file
```

---

*Built as a college hardware + software project | Arduino Uno | Arduino IDE | C++*
