# Pi Brain

Pi Brain is a web-based control interface for Raspberry Pi robots and droids. It runs on a Raspberry Pi and is accessed from any browser on the same network — giving you a touch-friendly dashboard to control servos, audio, scripts, and GPIO — all organised around swappable **profiles**.

---

## Architecture

Pi Brain uses a two-Pi setup:

| Pi | Role | Default Port |
|---|---|---|
| **Brain Pi** | Main FastAPI backend + React frontend | 8000 |
| **Controller Pi** | Arduino joystick bridge + kiosk screen | 8001 (mini backend) |

The two Pis communicate over your local network. The Brain Pi is the source of truth; the Controller Pi forwards joystick input to it and displays the frontend on a local screen in kiosk mode.

A single-Pi setup also works — the Controller features are optional.

---

## Features

### Servo Control
- Open/close/move servos over I²C (PCA9685 via Adafruit ServoKit)
- Per-profile servo configurations — different robots have different servos
- Grouped views: **Dome** and **Body** servo pages
- Speed control and position memory
- Script recording — record manual movements into a replayable script

### Audio
- Profile-scoped audio libraries — each robot has its own sounds
- Category tags for organising files
- Random-by-category playback
- Volume control from the header on every page
- Upload, rename, delete files from the **Audio Library** page

### Scripts
- Automate sequences of servo moves, audio playback, and pauses
- Visual **Script Editor** — build scripts step-by-step, no coding required
- Loop support, run multiple scripts simultaneously

### Joystick Controller
- Arduino Nano reads dual analogue joysticks (6 axes: X/Y/Twist × 2) + 3 buttons + E-Stop
- Per-profile axis/button bindings (servo move, audio play, script run, and more)
- **Calibration wizard** — auto-detects which physical pin each axis is wired to
- In-browser Arduino compile & flash via `arduino-cli` — no terminal needed
- Live joystick monitor for debugging axis values and deadzone

### Profiles
- Each profile = one robot configuration
- Custom colour theme (including button colours), layout, API URL, feature set
- Built-in profiles: Dark Mono, Light Mono, Slate Touch, Dark Touch, Light Touch
- Import/export profiles as JSON

### Simulation
- Test servo movements without hardware using SVG gauges

---

## Pages

| URL | Page |
|---|---|
| `/` | Home dashboard |
| `/dome` | Dome servo control |
| `/body` | Body servo control |
| `/audio` | Audio playback |
| `/scripts` | Script runner |
| `/script-editor` | Visual script builder |
| `/audio-library` | Audio file management |
| `/simulation` | Servo simulator |
| `/profiles` | Profile manager |
| `/settings` | Settings |
| `/admin` | Admin hub |
| `/admin/servos` | Servo configuration |
| `/admin/buses` | I²C bus configuration |
| `/admin/controller` | Joystick axis/button bindings |
| `/admin/arduino` | Arduino pin config + flash |
| `/admin/connection` | Backend connection status |

---

## Wiki Pages

| Page | Description |
|---|---|
| [[Installation]] | Set up the Brain Pi |
| [[Controller]] | Set up the Controller Pi and joystick |
| [[Getting Started]] | First launch walkthrough |
| [[Profiles & Robots]] | Create and manage profiles |
| [[Admin]] | Configure servos, buses, and Arduino |
| [[Audio]] | Audio system guide |
| [[Joystick]] | Joystick calibration and bindings |
| [[Development]] | Running locally and project structure |

---

## Quick Start (Dev)

```bash
git clone https://github.com/Gouds/pi_brain.git
cd pi_brain
bash start_dev.sh
```

Open **http://localhost:8100** in your browser.

> For Raspberry Pi deployment see [[Installation]].
