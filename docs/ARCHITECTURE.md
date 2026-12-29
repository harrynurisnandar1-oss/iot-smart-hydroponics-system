# System Architecture

## Components

| Layer | Component | Location |
|---|---|---|
| Edge | ESP32 sensor and actuator node | `firmware/main/` |
| Transport | MQTT broker (port 1883) | external |
| Processing | Python fuzzy-logic service | `server/main.py` |
| Analysis | Membership-function notebook | `notebooks/menpro.ipynb` |

## Data Flow

```
Sensors ──▶ ESP32 ──publish──▶ MQTT Broker ──▶ Fuzzy service ──publish──▶ MQTT Broker ──▶ Dashboard
                ▲                    │
                └── relay commands ──┘   (phup / phdown / nuta / nutb)
```

### ESP32 loop (every ~1 s)
1. Reconnect to MQTT if the connection dropped, then re-subscribe to the relay topics.
2. Read pH, TDS, water flow, DS18B20 water temperature, DHT22 air temperature and humidity.
3. Publish each value to its `menpro/esp32/*` topic.
4. Run `client.loop()` to process incoming relay commands.

### Relay command handling
When a relay topic receives `LOW`, the matching PCF8574 output goes active (LOW) for **5 seconds**,
then switches off. Status messages (`... ON`, `... SELESAI`, `... OFF`) are published back to the
same topic. Any other payload switches all four dosing relays off.

## Fuzzy-Logic Pipeline (`server/main.py`)

1. **Input**: the latest values from `menpro/esp32/ph_sensor` and `menpro/esp32/tds_sensor`.
2. **Fuzzification**: membership degrees from trapezoidal functions:
   - pH: low `[0, 5.5]`, normal `[5.5, 6.5]`, high `[6.5, 14]`
   - TDS: low `[0, 1050]`, normal `[1050, 1400]`, high `[1400, 2000]`
3. **Inference**: 9 rules (pH × TDS). The first rule where both degrees are ≥ 0.5 gives the status
   `SEHAT`, `STRES` or `SAKIT`.
4. **Defuzzification**: weighted centroid
   - pH centroids: 2.75 / 6 / 10.25
   - TDS centroids: 525 / 1225 / 1700
5. **Output**: published to `menpro/fuzzy/*`.
