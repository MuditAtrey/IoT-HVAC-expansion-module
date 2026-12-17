# IoT HVAC Expansion Module

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Compatible-orange.svg)](https://platformio.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com/)

I turned an ordinary infrared-remote air conditioner into a networked one: an Arduino with two OLED screens and a knob for local control, an ESP8266 that drives the AC over infrared, and a Flask server with a web dashboard, scheduling and a REST API.

## Why it matters

Most room AC units can only be controlled with their IR remote. This module adds a room sensor, a local control panel, phone and browser control, and on/off scheduling without touching the AC itself. It is a complete small embedded system end to end: two microcontrollers talking over serial, Wi-Fi, a REST backend and a web front end, with settings kept in sync whichever side changes them.

## Features

What the code in this repository does:

- **Room monitoring.** The Arduino reads a DHT22 temperature and humidity sensor every 2 seconds and shows the values on the first OLED display.
- **Local control panel.** The second OLED shows the AC settings. A rotary encoder browses and edits set temperature (16 to 30 °C), fan speed (low, medium, high, auto), swing and a timer value (0 to 720 minutes in 15-minute steps); a separate button switches the AC on and off.
- **Infrared control.** The ESP8266 sends power, set temperature, mode, fan speed and vertical swing to the AC with the IRremoteESP8266 library, using the Daikin protocol.
- **Web control.** A Flask server serves a dashboard (`/`) and a control page (`/control`) that also sets the mode (cool, heat, fan, dry, auto). Both pages refresh every few seconds and are styled for phones, tablets and e-readers.
- **Two-way sync.** The ESP8266 posts readings and settings to the server every 2 seconds and polls it for web commands every 0.5 seconds. The server records whether the last change came from the Arduino or the web, so the two sides do not overwrite each other.
- **Scheduling.** An on/off schedule set on the web page, including schedules that cross midnight (for example 23:00 to 05:00). The ESP8266 checks it every 30 seconds.
- **Logging.** Every reading is appended to `sensor_data.csv`; the dashboard lists the 50 most recent readings.

Not done yet: the timer value is stored, synced and displayed, but nothing switches the AC off when it runs out.

## Architecture

```
  Arduino Uno R4 Minima                ESP8266 NodeMCU                 Flask server (port 5001)
  DHT22, 2 OLEDs, encoder   <--------> Wi-Fi, IR LED      <--------->  REST API, CSV log,
  local control              Serial     IR to the AC        HTTP        dashboard, schedule
                             9600 baud                                        ^
                                                                              |  HTTP
                                                                       browser on any device
```

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) describes the data flow in detail and [docs/HARDWARE_SETUP.md](docs/HARDWARE_SETUP.md) has the wiring.

## Quick start

### Server (no hardware needed)

```bash
git clone https://github.com/MuditAtrey/IoT-HVAC-expansion-module.git
cd IoT-HVAC-expansion-module/server
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python server.py                     # listens on http://0.0.0.0:5001
```

Open `http://localhost:5001/` for the dashboard and `http://localhost:5001/control` for the control page. You can feed it a reading the way the ESP8266 does:

```bash
curl -X POST http://localhost:5001/api/data -H 'Content-Type: application/json' \
  -d '{"temperature": 25.5, "humidity": 60.2, "hvac": {"power": "on", "set_temp": 24, "mode": "cool", "fan_speed": "medium", "timer": 0, "swing": "on"}}'
curl http://localhost:5001/api/history
```

### Firmware

Both boards are built from the single file `firmware/src/main.cpp`. `platformio.ini` defines two environments, `uno_r4_minima` and `nodemcuv2`, and `#ifdef` blocks pick the code for each board.

1. In the ESP8266 part of `firmware/src/main.cpp`, set your own Wi-Fi name and password, and replace the server address `192.168.29.64` with your server's address. It appears in the three URL constants near the top of that section and once more inside `checkSchedule()`.
2. Flash each board:

```bash
pip install platformio
cd firmware
pio run -e uno_r4_minima --target upload
pio run -e nodemcuv2 --target upload
```

The IR code uses the Daikin protocol (`ir_Daikin.h`, `IRDaikinESP`). For another brand, swap in the matching class from [IRremoteESP8266](https://github.com/crankyoldgit/IRremoteESP8266) and update `applyACSettings()`.

**Wiring note.** The Uno R4 Minima drives its TX pin at 5 V and the ESP8266 RX pin is 3.3 V only. Put a logic level shifter on the Arduino TX to ESP8266 RX line.

## API

| Method | Path | What it does |
|---|---|---|
| POST | `/api/data` | ESP8266 posts temperature, humidity and current AC settings |
| GET | `/api/current` | latest temperature and humidity |
| GET | `/api/hvac` | current AC settings and where the last change came from |
| POST | `/api/hvac/update` | change AC settings from the web |
| GET | `/api/hvac/command` | ESP8266 polls this for web changes |
| GET | `/api/schedule` | current schedule |
| POST | `/api/schedule/update` | set the schedule (`enabled`, `start_time`, `end_time`) |
| GET | `/api/schedule/status` | whether the AC should be on now under the schedule |
| GET | `/api/history` | the 50 most recent readings, newest first |

## Hardware

- Arduino Uno R4 Minima and ESP8266 NodeMCU
- 2 x SSD1306 128x64 OLED displays (SPI)
- DHT22 temperature and humidity sensor
- Rotary encoder with push button, plus one push button for power
- IR LED driven through an NPN transistor (for example 2N2222)
- Bidirectional 5 V to 3.3 V logic level shifter

| Arduino pin | Connected to |
|---|---|
| D11, D13 | MOSI and CLK shared by both displays |
| D10, D9, D8 | display 1 CS, DC, RST |
| D6, D7, D5 | display 2 CS, DC, RST |
| D2 | DHT22 data |
| D3, D4, A1 | encoder CLK, DT, button |
| A0 | power button |
| D1, D0 | serial TX and RX to the ESP8266 |

On the ESP8266 the IR LED signal is on D2 (GPIO4).

## Project structure

```
firmware/
  src/main.cpp          firmware for both boards, split by #ifdef
  platformio.ini        uno_r4_minima and nodemcuv2 build environments and libraries
server/
  server.py             Flask app: REST API, CSV logging, schedule logic
  templates/            index.html (dashboard) and control.html (control page)
  requirements.txt
docs/
  ARCHITECTURE.md       data flow between the boards and the server
  HARDWARE_SETUP.md     wiring guide
QUICKSTART.md           step-by-step setup
CONTRIBUTING.md
```

## Tech used

- **C++ (Arduino framework) with PlatformIO** on the Renesas RA4M1 (Uno R4 Minima) and ESP8266
- **Libraries:** U8g2 (OLED), Adafruit DHT sensor library, ArduinoJson, IRremoteESP8266, ESP8266WiFi and ESP8266HTTPClient
- **Python and Flask** for the server; plain HTML, CSS and JavaScript for the web pages

## Licence

MIT, see [LICENSE](LICENSE).
