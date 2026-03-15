# Controller Pi

The Controller Pi is a second Raspberry Pi that sits next to your robot. It:

1. Runs a **kiosk browser** pointed at the Brain Pi frontend
2. Reads an **Arduino Nano joystick** over USB serial and forwards commands to the Brain Pi
3. Runs a **mini backend** (port 8001) that handles Arduino compile and flash from the browser

---

## Hardware

- Raspberry Pi (any model with USB)
- Arduino Nano (or compatible) connected via USB
- Two analogue joysticks wired to the Nano:
  - Left stick: A0 (X), A1 (Y), A2 (Twist)
  - Right stick: A3 (X), A4 (Y), A5 (Twist)
  - Buttons: D2, D3, D4
  - E-Stop: D5
- Screen attached to the Controller Pi (for kiosk mode)

> Axis-to-pin assignments are configurable in **Admin → Arduino Config** and can be auto-detected with the calibration wizard.

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Gouds/pi_brain.git
cd pi_brain
```

### 2. Install arduino-cli

```bash
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
sudo mv ~/bin/arduino-cli /usr/local/bin/
arduino-cli core install arduino:avr
```

### 3. Start the controller

```bash
bash controller/start.sh --url http://<brain-pi-ip>:8000
```

This script:
1. Creates a Python venv if needed
2. Installs controller dependencies (FastAPI, uvicorn, requests, pyserial)
3. Starts the mini backend on **port 8001**
4. Launches the serial bridge and opens **Chromium in kiosk mode**

### Command-line options

| Flag | Default | Description |
|---|---|---|
| `--url` | `http://localhost:8000` | Brain Pi backend URL |
| `--port` | `/dev/ttyUSB0` | Arduino serial port |
| `--baud` | `9600` | Serial baud rate |

The URL can also be set in a `.env` file in the project root:
```
VITE_API_URL=http://192.168.1.100:8000
```

---

## Auto-start on Boot (systemd)

Create `/etc/systemd/system/pi-brain-controller.service`:

```ini
[Unit]
Description=Pi Brain Controller
After=network.target graphical.target

[Service]
User=pi
Environment=DISPLAY=:0
WorkingDirectory=/home/pi/pi_brain
ExecStart=/bin/bash /home/pi/pi_brain/controller/start.sh --url http://192.168.1.100:8000
Restart=always
RestartSec=5

[Install]
WantedBy=graphical.target
```

```bash
sudo systemctl enable pi-brain-controller
sudo systemctl start pi-brain-controller
```

---

## How It Works

### Serial Bridge (`controller/controller.py`)

- Waits for the Brain Pi backend to respond on `/health` before launching the browser
- Opens the Arduino serial port and reads lines of the form:
  ```
  LX LY LT RX RY RT BTN ESTOP
  ```
- Converts spaces to hyphens and POSTs to:
  ```
  POST http://<brain-pi>:8000/joystick/LX-LY-LT-RX-RY-RT-BTN-ESTOP
  ```
- Auto-reconnects if the serial connection drops
- Releases the port during Arduino flash (see below)

### Mini Backend (`controller/server.py`)

Lightweight FastAPI service running on port 8001. Required for in-browser Arduino flashing.

| Endpoint | Description |
|---|---|
| `GET /health` | Health check |
| `GET /admin/arduino/config` | Get Arduino config |
| `PUT /admin/arduino/config` | Save config + regenerate sketch |
| `GET /admin/arduino/flash` | Compile + upload (SSE stream) |

### Flash Coordination

When a flash is triggered from the browser:

1. `server.py` creates `/tmp/pi_brain_flash.lock`
2. `controller.py` detects the lock, closes the serial port, creates `/tmp/pi_brain_flash_ready.lock`
3. `server.py` detects ready, runs `arduino-cli compile --upload`
4. Output streams back to the browser in real time via Server-Sent Events
5. Both lock files are removed — `controller.py` reopens the port automatically

---

## Updating

```bash
cd ~/pi_brain
git pull
# Restart start.sh
```

---

## Troubleshooting

**Browser doesn't open / kiosk fails**
- Check `DISPLAY` is set: `echo $DISPLAY` should return `:0`
- Run `start.sh` from a desktop session or set `Environment=DISPLAY=:0` in systemd

**Serial port not found**
```bash
ls /dev/ttyUSB* /dev/ttyACM*
arduino-cli board list
```

**Flash fails: "not in sync"**
- Confirm the board FQBN in Admin → Arduino Config
- For Arduino Nano (old bootloader clone): `arduino:avr:nano:cpu=atmega328old`
- For genuine Uno: `arduino:avr:uno`

**Port busy during flash**
- The lock-file handshake handles this automatically
- If stuck, kill stale locks: `rm -f /tmp/pi_brain_flash*.lock`
