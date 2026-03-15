# Development Guide

This page covers running Pi Brain locally for development, the project structure, and how the pieces fit together.

---

## Running Locally

### Requirements
- Python 3.9+
- Node.js 18+ (for frontend development)
- Git

### Start both servers

```bash
git clone https://github.com/Gouds/pi_brain.git
cd pi_brain
bash start_dev.sh
```

This starts:
- **FastAPI backend** on `http://localhost:8000` (with `--reload`)
- **Vite dev server** on `http://localhost:8100`

Hardware libraries (RPi.GPIO, Adafruit ServoKit) are automatically mocked when not on a Pi — see `mocks/`.

### Manual startup

```bash
# Backend only
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000 --reload

# Frontend only (separate terminal)
cd frontend
npm install
npm run dev
```

---

## Project Structure

```
pi_brain/
├── app.py                      # Main FastAPI backend — all routes
├── requirements.txt            # Python deps (dev + prod)
├── requirements-pi.txt         # RPi hardware deps
├── start_dev.sh                # Dev startup script
│
├── controller/                 # Controller Pi service
│   ├── controller.py           # Serial bridge + kiosk launcher
│   ├── server.py               # Mini FastAPI (port 8001) for Arduino flash
│   ├── start.sh                # Start both controller services
│   └── requirements.txt        # Controller deps (fastapi, pyserial, requests)
│
├── frontend/
│   ├── dist/                   # Pre-built output (committed — served by FastAPI)
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── App.jsx             # Root component + routing
│       ├── config.js           # Exports DEFAULT_API_URL from env
│       ├── api/
│       │   ├── client.js       # All fetch wrappers (~100 functions)
│       │   └── profiles.js     # Profile CRUD API
│       ├── components/
│       │   ├── Header.jsx      # Top bar (menu, profile, volume, icons)
│       │   ├── SideMenu.jsx    # Left/right sliding sidebars
│       │   ├── BottomNav.jsx   # Touch layout bottom navigation
│       │   ├── Footer.jsx
│       │   └── VolumePopup.jsx
│       ├── context/
│       │   ├── ProfileContext.js   # Global profile state
│       │   └── RecordingContext.jsx # Script recording state
│       ├── hooks/
│       │   └── useProfile.js       # Profile loading, CSS injection, persistence
│       ├── pages/
│       │   ├── Home.jsx
│       │   ├── Dome.jsx
│       │   ├── Body.jsx
│       │   ├── Audio.jsx
│       │   ├── AudioLibrary.jsx
│       │   ├── Scripts.jsx
│       │   ├── ScriptEditor.jsx
│       │   ├── Simulation.jsx
│       │   ├── Profiles.jsx
│       │   ├── Settings.jsx
│       │   ├── Debug.jsx
│       │   ├── Shutdown.jsx
│       │   └── admin/
│       │       ├── Admin.jsx
│       │       ├── EditServos.jsx
│       │       ├── EditBuses.jsx
│       │       ├── Connection.jsx
│       │       ├── ControllerConfig.jsx
│       │       └── ArduinoConfig.jsx
│       ├── profiles/
│       │   └── builtins.js         # 5 built-in profile definitions
│       └── styles/
│           └── style.css           # Global CSS + CSS custom property defaults
│
├── plugins/
│   ├── audio/audio_control.py
│   ├── servo/servo_control.py
│   ├── dome/dome_control.py
│   ├── body/body_control.py
│   └── script/script_control.py
│
├── configs/
│   ├── servo_config.json
│   ├── profiles.json
│   └── arduino_config.json
│
├── profiles/                       # Per-profile runtime data
│   └── {profile_id}/
│       ├── audio/
│       ├── scripts/
│       ├── servo_config.json
│       ├── audio_tags.json
│       ├── audio_categories.json
│       └── image.jpg
│
├── arduino/
│   ├── arduino.ino                 # Generated sketch (committed)
│   └── arduino.ino.template        # Template with {{PLACEHOLDER}} values
│
└── mocks/
    └── gpio.py                     # RPi.GPIO mock for dev
```

---

## Backend: app.py

FastAPI application on port 8000. Key areas:

### Profile System
- `GET/POST /profiles` — list/create user profiles
- `GET/PUT/DELETE /profiles/{id}` — manage individual profiles
- `PUT /profiles/{id}/activate` — notify backend of active profile (for joystick routing)
- All profile data stored under `profiles/{id}/`

### Servo Control
- Servos addressed by **name** (string), matched against the active profile's servo config
- `i2c_servo_controls` dict maps bus name → ServoKit instance
- `_move_with_speed()` async helper interpolates between angles

### Joystick Dispatch
- `POST /joystick/{LX-LY-LT-RX-RY-RT-BTN-ESTOP}` — receives from controller.py
- Loads joystick config for active profile
- Dispatches each axis/button to its bound action
- `GET /joystick/stream` — SSE stream for live monitoring and calibration wizard

### Audio Tags & Categories
- Tags stored in `profiles/{id}/audio_tags.json` — maps filename → category
- Categories stored in `profiles/{id}/audio_categories.json`

### Arduino Config
- `GET/PUT /admin/arduino/config` — stored in `configs/arduino_config.json`
- `GET /admin/arduino/flash` — SSE stream, but flash actually runs on Controller Pi

---

## Frontend Architecture

- **React 18** with **React Router v6** using `HashRouter`
- **ProfileContext** provides active profile to all components
- **RecordingContext** captures user interactions for script building
- CSS custom properties injected by `useProfile.js` based on profile colours
- Layout toggled via `data-layout` attribute on `body` and `.wrapper`

### Building the Frontend

```bash
cd frontend
npm run build
```

The `dist/` folder is committed to the repo so the Pi can serve it without Node.js.

### Adding a New Page

1. Create `frontend/src/pages/MyPage.jsx`
2. Add a route in `App.jsx`
3. Add navigation link in `SideMenu.jsx` or `BottomNav.jsx`
4. Add to `PAGE_TITLES` in `Header.jsx`
5. Build: `npm run build` and commit `dist/`

---

## Script Format

Scripts are `.scr` plain-text files, one command per line:

```
sleep 1.5
servo open Panel01
servo close Panel01
servo move Panel02 90
audio play r2_happy.mp3
audio random happy
```

The script engine in `plugins/script/script_control.py` parses and executes these sequentially. Scripts can loop and run concurrently.

---

## Controller Mini-Backend

`controller/server.py` is a separate FastAPI app on port 8001 running on the Controller Pi. It handles Arduino flash coordination:

1. Receives config via `PUT /admin/arduino/config`
2. Generates `arduino/arduino.ino` from the template
3. Creates `/tmp/pi_brain_flash.lock` to signal `controller.py` to release the serial port
4. Waits for `/tmp/pi_brain_flash_ready.lock` from `controller.py`
5. Runs `arduino-cli compile --upload` and streams output via SSE

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8000` | Backend URL used by the frontend |

Set in `frontend/.env` (or `.env` in the project root for controller.py).

---

## API Documentation

FastAPI auto-generates interactive docs:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
