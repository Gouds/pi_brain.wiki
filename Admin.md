# Admin

The Admin section manages the hardware configuration. Access it via the sidebar or navigate to `/admin`.

---

## Servo Config (`/admin/servos`)

Add, edit, and delete servo definitions for the active profile.

### Adding a Servo

| Field | Description |
|---|---|
| Name | Unique identifier used in scripts and joystick bindings |
| Bus | I²C bus this servo is on |
| ID | Channel number on the PCA9685 board (0–15) |
| Open position | Angle (°) when servo is "open" |
| Close position | Angle (°) when servo is "closed" |
| Default position | Starting angle on boot |
| Speed | Movement speed (1–100%) |

Changes are saved immediately per-profile in `profiles/{id}/servo_config.json`.

---

## Bus Config (`/admin/buses`)

Define the I²C buses connected to your Pi.

| Field | Description |
|---|---|
| Name | Label used to link servos to this bus |
| Address | I²C address in hex (e.g. `0x40`) |
| SCL pin | Clock pin (usually `SCL`) |
| SDA pin | Data pin (usually `SDA`) |

Multiple buses are supported for complex builds with many servos.

---

## Controller Config (`/admin/controller`)

Bind joystick axes and buttons to actions for the active profile.

See [[Joystick]] for full details.

**Quick summary:**
- **Deadzone** — ignore joystick movement within ±N of centre (512)
- **Axes** — bind each of the 6 axes to a servo move action
- **Buttons** — bind each button to servo/audio/script actions
- **Monitor** button — toggle live joystick value display for debugging

---

## Arduino Config (`/admin/arduino`)

Configure and flash the Arduino Nano joystick firmware from the browser.

### Controller Pi

Set the URL of the controller Pi's mini backend (e.g. `http://192.168.1.50:8001`). This is required for flashing — the Brain Pi sends the config to the Controller Pi which runs `arduino-cli`.

### Serial Settings

| Field | Description |
|---|---|
| Board FQBN | Board type for arduino-cli (e.g. `arduino:avr:nano:cpu=atmega328old`) |
| Serial Port | USB port on the Controller Pi (e.g. `/dev/ttyUSB0`) |
| Baud Rate | Serial communication speed (default 9600) |

### Pin Assignments

Dropdowns for each joystick input showing available Nano pins:
- Analogue axes: A0–A7
- Digital buttons/E-Stop: D2–D13

#### Calibration Wizard

Click **Calibrate Pins…** to auto-detect which pin each physical axis is wired to:

1. Follow the prompts to move each axis
2. The wizard detects the most-active pin
3. Confirm each assignment
4. Click Save → Compile & Flash

### Tuning Parameters

| Parameter | Description |
|---|---|
| Dead zone | Minimum ADC movement before sending a reading |
| Change threshold | Minimum change from last reading to send update |
| Keepalive interval | How often to send a reading even with no change (ms) |
| Sample rate | How often the Arduino polls its inputs (ms) |

### Compile & Flash

Compiles the Arduino sketch using your current config and uploads it to the Nano via `arduino-cli`. Requires:
1. Controller Pi running (`bash controller/start.sh`)
2. Controller URL set above
3. `arduino-cli` installed on the Controller Pi with the `arduino:avr` core

Flash output streams in real time in the log panel below the button.

---

## Connection (`/admin/connection`)

Shows the current backend connection status and lets you change the API URL.

---

## Config Files

| File | Purpose |
|---|---|
| `configs/servo_config.json` | Global servo/bus config (used if no profile active) |
| `configs/profiles.json` | All user-created profiles |
| `configs/arduino_config.json` | Arduino pin assignments and tuning |
| `profiles/{id}/servo_config.json` | Per-profile servo config |
