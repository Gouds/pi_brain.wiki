# Getting Started

This page walks you through Pi Brain from first launch to controlling servos and playing audio.

---

## 1. Launch Pi Brain

**Development (any machine with Python + Node.js):**
```bash
bash start_dev.sh
```
Open **http://localhost:8100**

**Raspberry Pi (production):**
```bash
source venv/bin/activate
uvicorn app:app --host 0.0.0.0 --port 8000
```
Open **http://<pi-ip>:8000**

See [[Installation]] for full setup.

---

## 2. Select or Create a Profile

Pi Brain is profile-based — everything (servos, audio, scripts, joystick bindings) belongs to a profile.

On first launch the **Dark Mono** built-in profile is active. To create your own:

1. Go to **Profiles** (header icon or sidebar)
2. Click **New Profile**
3. Enter a name, choose a layout (Sidebar or Touch), and pick a base style
4. Set the **API URL** — this is the address of your Brain Pi backend (e.g. `http://192.168.1.100:8000`)
5. Toggle which features you want (Home, Dome, Body, Audio, Scripts)
6. Click **Create**
7. Click **Activate** on your new profile

> Your profile selection is saved in the browser and persists between visits.

---

## 3. Configure I²C Buses

Before servos will work, you need to define your I²C buses.

1. Go to **Admin → Bus Config**
2. Click **Add Bus**
3. Enter:
   - **Name** — a label (e.g. `dome`)
   - **Address** — I²C address (e.g. `0x40`)
   - **SCL / SDA pins** — usually `SCL` and `SDA`
4. Click **Save**

---

## 4. Add Servos

1. Go to **Admin → Servo Config**
2. Click **Add Servo**
3. Enter:
   - **Name** — unique label (e.g. `Panel01`)
   - **Bus** — select the bus you just created
   - **ID** — channel number on the PCA9685 (0–15)
   - **Open/Close positions** — angles in degrees
   - **Speed** — movement speed percentage
4. Click **Save**

Servos appear on the **Dome** or **Body** pages based on which group they are assigned to.

---

## 5. Test Servo Control

Go to **Dome** or **Body** and try the open/close buttons. If hardware is connected the servo should move.

Use **Simulation** (`/simulation`) to test without hardware — it shows SVG gauges matching your servo config.

---

## 6. Add Audio

1. Go to **Audio Library** (Settings → Audio Library, or navigate to `/audio-library`)
2. Click **Choose File** and upload a `.mp3`, `.wav`, or `.ogg` file
3. Assign a category (or leave blank for "other")
4. The file appears on the **Audio** page grouped by category

---

## 7. Run a Script

Scripts automate sequences of actions.

**Use the Script Editor** (`/script-editor`) to build one visually:
1. Add steps: servo open/close, audio play, sleep
2. Preview the generated `.scr` text
3. Save with a name

**Or upload** an existing `.scr` file via the Scripts page.

Run it from **Scripts** (`/scripts`) — press play, optionally toggle loop.

---

## 8. Set Up the Joystick (optional)

See [[Controller]] to set up the Controller Pi, then [[Joystick]] to configure axis/button bindings.

---

## Navigation

**Sidebar layout** (default on desktop):
- Left sidebar: main pages (Home, Dome, Body, Audio, Scripts)
- Right sidebar: settings and admin

**Touch layout** (for tablets/touchscreens):
- Bottom navigation bar
- Select in profile settings

**Header**:
- Menu toggle (cycles left sidebar → right sidebar → closed)
- Profile name + robot name
- Volume button
- Refresh button
- Wide mode toggle
