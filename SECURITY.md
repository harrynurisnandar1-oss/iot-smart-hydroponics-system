# Security Policy

## Credentials

- The WiFi SSID and password in `firmware/main/setup_mqtt.h` and in the test sketches are
  placeholders. Set them locally and do not commit real values.
- The Python service reads broker settings from `server/.env` (see `server/.env.example`).
  `.env` is listed in `.gitignore`.
- The firmware connects to MQTT on port 1883 without TLS. For deployments outside a lab, use a
  broker with authentication and TLS (port 8883).

## Reporting a vulnerability

Please do not open a public issue for security problems. Contact the maintainers privately
through GitHub, and allow reasonable time for a fix before you disclose the problem.
