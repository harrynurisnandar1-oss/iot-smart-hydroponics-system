# Contributing

Thank you for helping improve the Smart Hydroponics System.

## How to contribute

1. Fork the repository and create a branch: `git checkout -b feature/my-change`.
2. Make your change. Keep firmware changes in `firmware/`, test sketches in `tests/`,
   and Python code in `server/`.
3. Test on real hardware where possible, using the matching sketch in `tests/`.
4. Do **not** commit WiFi passwords, MQTT credentials or `.env` files.
5. Open a pull request that explains what changed and how you tested it.

## Style

- Arduino/C++: 2-space indentation, descriptive names, and a comment for every pin definition.
- Python: follow [PEP 8](https://peps.python.org/pep-0008/).
- Commit messages: short imperative summary (e.g. `Add EC sensor test sketch`).

## Reporting issues

Use the issue templates. Include your board, ESP32 core version, wiring and serial output.
