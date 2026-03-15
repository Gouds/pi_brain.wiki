# Installation

Pi Brain runs in two parts: the **Brain Pi** (main backend + frontend) and optionally a **Controller Pi** (joystick + kiosk screen). This page covers the Brain Pi. For the Controller Pi see [[Controller]].

---

## Brain Pi Setup

### Requirements
- Raspberry Pi (3B+ or later recommended)
- Python 3.9+
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Gouds/pi_brain.git
cd pi_brain
```

### 2. Create a virtual environment

> Newer Pi OS versions enforce an externally-managed Python environment — always use a venv.

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

**On Raspberry Pi (with hardware):**
```bash
pip install -r requirements.txt
pip install -r requirements-pi.txt
```

**On a dev machine (no hardware):**
```bash
pip install -r requirements.txt
```
Hardware libraries (RPi.GPIO, Adafruit ServoKit) are automatically mocked when not available.

### 4. Start the backend

```bash
source venv/bin/activate
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

The API is now available at `http://<pi-ip>:8000`.

### 5. Build and serve the frontend

The frontend is pre-built in `frontend/dist/` and served automatically by FastAPI. After a `git pull` it is always up to date — no Node.js required on the Pi.

Open `http://<pi-ip>:8000` in a browser.

---

## Auto-start on Boot (systemd)

Create `/etc/systemd/system/pi-brain.service`:

```ini
[Unit]
Description=Pi Brain
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/pi_brain
ExecStart=/home/pi/pi_brain/venv/bin/uvicorn app:app --host 0.0.0.0 --port 8000
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable pi-brain
sudo systemctl start pi-brain
```

---

## Updating

```bash
cd ~/pi_brain
git pull
# Restart the backend (or systemd will auto-restart)
sudo systemctl restart pi-brain
```

The built frontend is committed to the repo — no rebuild needed.

---

## Directory Structure

```
pi_brain/
├── app.py                  # Main FastAPI backend
├── requirements.txt        # Python dependencies
├── requirements-pi.txt     # Raspberry Pi hardware libraries
├── start_dev.sh            # Dev startup (backend + Vite frontend)
├── frontend/
│   ├── dist/               # Pre-built frontend (served by FastAPI)
│   └── src/                # React source (edit here, then build)
├── configs/
│   ├── servo_config.json   # Servo and I²C bus config
│   ├── profiles.json       # User-created profiles
│   └── arduino_config.json # Arduino joystick pin mapping
├── profiles/               # Per-profile data (audio, scripts, images)
├── arduino/                # Arduino sketch + template
├── controller/             # Controller Pi service
├── plugins/                # Backend plugin modules
└── mocks/                  # Hardware mocks for dev mode
```

---

## Next Steps

- [[Getting Started]] — create your first profile and test controls
- [[Controller]] — set up the Controller Pi with joystick and kiosk screen
- [[Admin]] — configure servos and I²C buses
