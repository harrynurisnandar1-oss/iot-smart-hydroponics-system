# Wiring Guide

Pin assignments for the production firmware (`firmware/main/main.ino`).

## Sensors

| Sensor | Signal | ESP32 GPIO | Notes |
|---|---|---|---|
| pH sensor | Analog out | 35 | ADC1, input only |
| TDS sensor | Analog out | 34 | ADC1, input only |
| DS18B20 | Data | 33 | 4.7 kΩ pull-up to 3.3 V |
| DHT22 | Data | 32 | 10 kΩ pull-up recommended |
| Water flow sensor | Pulse | 4 | `INPUT_PULLUP`, falling-edge interrupt |

## Actuators (PCF8574 at I²C address 0x20)

| PCF8574 pin | Function | MQTT topic |
|---|---|---|
| P0 | pH Up pump | `phup/relay` |
| P1 | pH Down pump | `phdown/relay` |
| P2 | Nutrient A pump | `nuta/relay` |
| P3 | Nutrient B pump | `nutb/relay` |
| P4–P7 | Unused (held HIGH) | — |

The relays are **active-LOW**: HIGH = off, LOW = on.

I²C uses the ESP32 default pins: **SDA = GPIO 21** and **SCL = GPIO 22**.

## Power

- Power the sensors from 3.3 V where the module allows it, so the ADC input stays within range.
- Power the relays and pumps from a separate supply that shares a common ground with the ESP32.

> Note: the sketches in `tests/` were used during bring-up and may use different pins.
> Check the `#define`s at the top of each sketch before you wire.
