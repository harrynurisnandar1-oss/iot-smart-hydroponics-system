<div align="center">

# 🌱 IoT-Based Smart Hydroponics System

**ESP32 sensor node + MQTT + fuzzy-logic plant-health monitoring for hydroponic farming**

![ESP32](https://img.shields.io/badge/ESP32-Arduino%20Core%202.0.17-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D?logo=arduino&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![MQTT](https://img.shields.io/badge/Protocol-MQTT-660066?logo=mqtt&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## 📖 Overview

This project monitors and controls a hydroponic system. An **ESP32** reads water quality and
climate sensors and publishes the readings over **MQTT**. A **Python fuzzy-logic service**
subscribes to the pH and TDS readings, classifies plant health as **SEHAT** (healthy),
**STRES** (stressed) or **SAKIT** (sick), and publishes the result. Dosing pumps
(pH Up, pH Down, Nutrient A, Nutrient B) can be triggered remotely through MQTT.

## ✨ Features

- 📊 **Real-time sensing**: pH, TDS (ppm), water temperature, air temperature and humidity, water flow rate
- 📡 **MQTT telemetry**: readings published every second
- 💧 **Remote dosing control**: 4 relay channels driven through a PCF8574 I²C expander
- 🧠 **Fuzzy-logic engine**: trapezoidal fuzzification, rule-based inference, centroid defuzzification
- 🧪 **Per-sensor test sketches** for bring-up and calibration
- 📓 **Jupyter notebook** with membership-function analysis and calibration data

## 🏗️ System Architecture

```
┌──────────────────────┐        MQTT         ┌──────────────────┐        MQTT        ┌─────────────────────┐
│   ESP32 Sensor Node  │ ──── publish ─────▶ │                  │ ──── subscribe ──▶ │  Python Fuzzy Logic │
│  pH · TDS · DS18B20  │                     │   MQTT Broker    │                    │   Service (main.py) │
│  DHT22 · Water Flow  │ ◀── relay cmds ──── │                  │ ◀──── publish ──── │  Health status      │
│  PCF8574 → 4 Relays  │                     └──────────────────┘                    └─────────────────────┘
└──────────────────────┘                              ▲
                                                      │ dashboard / MQTT client
```

More detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 🔧 Hardware

| Component | Purpose | ESP32 Pin |
|---|---|---|
| ESP32 Dev Module | Main controller | — |
| Analog pH sensor | Nutrient solution pH | GPIO 35 |
| Analog TDS sensor | Total dissolved solids (ppm) | GPIO 34 |
| DS18B20 (waterproof) | Water temperature | GPIO 33 (OneWire) |
| DHT22 | Air temperature and humidity | GPIO 32 |
| YF-S201 / G1/2" flow sensor | Water flow rate | GPIO 4 (interrupt) |
| PCF8574 I²C expander (addr `0x20`) | Relay driver | SDA/SCL (default I²C) |
| 4-channel relay + peristaltic pumps | pH Up / pH Down / Nutrient A / Nutrient B | PCF8574 P0–P3 |

Full wiring in [docs/WIRING.md](docs/WIRING.md).

## 📡 MQTT Topics

### Published by the ESP32

| Topic | Payload |
|---|---|
| `menpro/esp32/ph_sensor` | pH value |
| `menpro/esp32/tds_sensor` | TDS (ppm) |
| `menpro/esp32/waterflow_sensor` | Flow rate (L/min) |
| `menpro/esp32/suhu_air` | Water temperature (°C) |
| `menpro/esp32/suhu_lingkungan` | Air temperature (°C) |
| `menpro/esp32/kelembaban` | Relative humidity (%) |

### Relay control (subscribed by the ESP32)

| Topic | Relay | Payload |
|---|---|---|
| `phup/relay` | P0 – pH Up | `LOW` = dose for 5 s, any other value = all off |
| `phdown/relay` | P1 – pH Down | same |
| `nuta/relay` | P2 – Nutrient A | same |
| `nutb/relay` | P3 – Nutrient B | same |

### Published by the fuzzy-logic service

| Topic | Payload |
|---|---|
| `menpro/fuzzy/fuzzifikasi` | JSON membership degrees |
| `menpro/fuzzy/inference_fuzzy` | JSON `{"STATUS": "SEHAT" \| "STRES" \| "SAKIT"}` |
| `menpro/fuzzy/nilai_crisp_ph` | Defuzzified pH |
| `menpro/fuzzy/nilai_crisp_tds` | Defuzzified TDS |

## 🧠 Fuzzy-Logic Rules

| pH \ TDS | Low (< 1050) | Normal (1050–1400) | High (> 1400) |
|---|---|---|---|
| **Low (< 5.5)** | SAKIT | STRES | STRES |
| **Normal (5.5–6.5)** | STRES | **SEHAT** | STRES |
| **High (> 6.5)** | STRES | STRES | SAKIT |

## 🚀 Getting Started

### 1. Firmware (ESP32)

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Add the ESP32 board manager URL (also in [arduino/preferences.txt](arduino/preferences.txt)):
   ```
   https://espressif.github.io/arduino-esp32/package_esp32_dev_index.json
   ```
3. Install **esp32 by Espressif, version 2.0.17**.
4. Copy the folders in [libraries/](libraries/) into your Arduino `libraries` folder
   (OneWire 2.3.7, DallasTemperature 3.9.0, PubSubClient, Adafruit Unified Sensor, GravityTDS).
5. Install these from the Library Manager too: **DHT sensor library** (Adafruit) and **PCF8574**.
6. Open [firmware/main/main.ino](firmware/main/main.ino) and set your WiFi and broker settings in
   [firmware/main/setup_mqtt.h](firmware/main/setup_mqtt.h):
   ```cpp
   const char* ssid = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";
   const char* mqtt_server = "your.broker.address";
   ```
7. Select **ESP32 Dev Module** and upload.

### 2. Fuzzy-Logic Service (Python)

```bash
cd server
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then edit MQTT_BROKER
python main.py
```

## 📁 Project Structure

```
.
├── firmware/main/          # Production ESP32 firmware (main.ino, setup_mqtt.h)
├── server/                 # Python fuzzy-logic MQTT service
├── tests/                  # Hardware test sketches, one per sensor or actuator
│   ├── test_ph/  test_tds/  test_dsb/  test_dht22/
│   ├── test_waterflow/  test_mqtt/  pump_test/
│   └── sketch_may27a/      # Early prototype (kept for reference)
├── notebooks/              # Fuzzy membership analysis (Jupyter)
├── data/                   # Sensor calibration data (.xlsx)
├── libraries/              # Bundled Arduino libraries
├── arduino/                # Arduino IDE board-manager preferences
└── docs/                   # Architecture and wiring documentation
```

## 📐 Sensor Calibration

The calibration formulas come from [data/menpro_kalibrasi_data.xlsx](data/menpro_kalibrasi_data.xlsx):

- **pH**: `pH = 0.0062 × ADC − 2.1421`
- **TDS**: `ppm = 0.0005 × ADC² − 1.5179 × ADC + 1416.9`
- **Flow**: `L/min = pulses_per_second / 4.5`

Re-calibrate them for your own sensors with the sketches in [tests/](tests/).

## 🔐 Security

WiFi and MQTT credentials in this repository are placeholders. Never commit real credentials.
Keep the Python service's settings in `server/.env`, which git ignores. See [SECURITY.md](SECURITY.md).

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

This project is released under the [MIT License](LICENSE). The libraries in `libraries/` keep
their own licenses.

## 🙏 Acknowledgements

- [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor) and DHT library
- [Arduino-Temperature-Control-Library (DallasTemperature)](https://github.com/milesburton/Arduino-Temperature-Control-Library)
- [OneWire](https://github.com/PaulStoffregen/OneWire)
- [PubSubClient](https://github.com/knolleary/pubsubclient)
- [DFRobot GravityTDS](https://github.com/DFRobot/GravityTDS)
- [Random Nerd Tutorials](https://randomnerdtutorials.com) for the sensor examples
