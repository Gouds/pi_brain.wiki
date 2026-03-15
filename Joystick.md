# Joystick System

Pi Brain supports a physical dual-joystick controller built around an **Arduino Nano** connected to the Controller Pi. Each axis and button can be bound to any action in the active profile.

---

## Hardware Setup

### Arduino Nano Wiring

| Input | Arduino Pin | Default config |
|---|---|---|
| Left stick X (left/right) | Analogue | A0 |
| Left stick Y (up/down) | Analogue | A1 |
| Left stick Twist (rotate) | Analogue | A2 |
| Right stick X (left/right) | Analogue | A3 |
| Right stick Y (up/down) | Analogue | A4 |
| Right stick Twist (rotate) | Analogue | A5 |
| Button 1 | Digital | D2 |
| Button 2 | Digital | D3 |
| Button 3 | Digital | D4 |
| E-Stop | Digital | D5 |

> Pin assignments are configurable — see **Calibration** below.

### Serial Protocol

The Arduino sends one line per update:
```
LX LY LT RX RY RT BTN ESTOP
```
- Values 0–1023 for analogue axes (512 = centre)
- BTN is a bitmask: bit 0 = Button 1, bit 1 = Button 2, bit 2 = Button 3
- ESTOP: 1 = pressed

---

## Arduino Config (Admin → Arduino Config)

Configure the hardware settings and flash the sketch from the browser.

### Board FQBN

The board type used by `arduino-cli`. Common values:

| Board | FQBN |
|---|---|
| Arduino Nano (clone, old bootloader) | `arduino:avr:nano:cpu=atmega328old` |
| Arduino Nano (genuine, new bootloader) | `arduino:avr:nano:cpu=atmega328` |
| Arduino Uno | `arduino:avr:uno` |

### Serial Port

The USB port the Nano is connected to on the Controller Pi. Usually `/dev/ttyUSB0`.

### Pin Assignments

Dropdowns showing available Nano pins:
- **Analogue inputs** (axes): A0–A7
- **Digital inputs** (buttons/E-Stop): D2–D13

### Tuning

| Setting | Default | Description |
|---|---|---|
| Dead zone | 30 | Ignore axis movement within ±30 of centre (512) |
| Change threshold | 8 | Minimum change before sending an update |
| Keepalive interval | 500ms | Send update even if nothing changed |
| Sample rate | 50ms | How often the Arduino reads inputs |

### Compile & Flash

1. Set the **Controller URL** to `http://<controller-pi-ip>:8001`
2. Click **Compile & Flash**
3. The sketch is sent to the Controller Pi, compiled, and uploaded
4. Real-time output appears in the log panel

---

## Pin Calibration Wizard

If you're not sure which physical joystick axis is wired to which analogue pin, use the calibration wizard.

**Admin → Arduino Config → Calibrate Pins…**

The wizard steps through each of the 6 axes:

1. A prompt tells you which axis to move (e.g. "Move LEFT joystick left and right")
2. Live bar graphs show the value on each pin in real time
3. The most-active pin is highlighted and identified automatically
4. Click **Confirm** to assign that pin to the axis, or **Skip** to keep the existing assignment
5. After all 6 steps, pin assignments are updated in the config form
6. Click **Save** then **Compile & Flash** to write the new mapping to the Arduino

> The wizard connects to the Brain Pi's `/joystick/stream` endpoint, so the Controller Pi must be running and forwarding data.

---

## Controller Config (Admin → Controller Config)

Bind joystick axes and buttons to actions, per profile.

### Deadzone

Axis movements within ±deadzone of centre (512) are ignored. Increase this if a joystick is triggering actions at rest.

### Axis Bindings

Each of the 6 axes can be bound to:

| Action | Description |
|---|---|
| — unbound — | No action |
| Servo — Move | Moves a named servo; axis position maps to angle range |

For **Servo Move**, set the servo name, minimum angle, and maximum angle.

### Button Bindings

Each of the 3 buttons (and E-Stop) can trigger:

| Action | Description |
|---|---|
| Servo — Open | Moves servo to open position |
| Servo — Close | Moves servo to close position |
| Servo — Open All | Opens all servos |
| Servo — Close All | Closes all servos |
| Audio — Play file | Plays a specific audio file |
| Audio — Random category | Plays a random file from a category |
| Script — Run | Starts a named script |
| E-Stop | Stops all scripts and halts motion |

> E-Stop always overrides everything regardless of binding.

### Live Monitor

Click **Monitor** in the Controller Config header to open a real-time view of all axis values. Axes outside the deadzone are highlighted. Use this to:
- Verify joystick data is reaching the Brain Pi
- Check which physical axis maps to which channel
- Diagnose deadzone issues (resting value too far from 512)

---

## Troubleshooting

**An axis triggers at rest**
The joystick potentiometer doesn't centre at exactly 512. Increase the deadzone in Controller Config until the axis is stable at rest.

**Wrong servo moves when I move the joystick**
The axis bindings are set to the wrong servo. Check Admin → Controller Config and assign the correct servo to each axis.

**Axes are mapped to wrong channels**
Run the Calibration Wizard to auto-detect the correct pin-to-axis mapping, then Save and Flash.

**No data in live monitor**
- Check the Controller Pi is running (`bash controller/start.sh`)
- Check the Arduino is connected (`ls /dev/ttyUSB*`)
- Check the Brain Pi URL is correct in the controller startup flags
