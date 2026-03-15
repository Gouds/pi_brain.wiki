# Profiles & Robots

A **profile** is the central concept in Pi Brain. Each profile represents one robot and stores everything specific to it.

---

## What a Profile Contains

| Data | Where stored |
|---|---|
| Label, layout, colours, features | `configs/profiles.json` (user profiles) or frontend builtins |
| API URL (Brain Pi address) | Inside the profile definition |
| Servo config | `profiles/{id}/servo_config.json` |
| Audio files | `profiles/{id}/audio/` |
| Audio tags (categories) | `profiles/{id}/audio_tags.json` |
| Scripts | `profiles/{id}/scripts/` |
| Joystick bindings | `profiles/{id}/joystick_config.json` |
| Profile image | `profiles/{id}/image.jpg` |

---

## Built-in Profiles

Five profiles are built into the frontend and cannot be deleted:

| ID | Name | Layout | Accent |
|---|---|---|---|
| `dark` | Dark Mono | Sidebar | White |
| `light` | Light Mono | Sidebar | Black |
| `touch` | Slate Touch | Touch | Blue |
| `dark-touch` | Dark Touch | Touch | White |
| `light-touch` | Light Touch | Touch | Black |

---

## Creating a Profile

1. Go to **Profiles** page
2. Click **New Profile**
3. Fill in:
   - **ID** — URL-safe slug (auto-generated from name)
   - **Name** — Display name
   - **Layout** — `Sidebar` (desktop) or `Touch` (tablet/kiosk)
   - **Base style** — Starting colour scheme
   - **Robot name** — Shown in the header
   - **API URL** — Address of the Brain Pi backend
   - **Features** — Which pages to show (Home, Dome, Body, Audio, Scripts)
4. Click **Create**

---

## Colour Themes

Each profile has a full set of CSS custom properties. Inline colour pickers are shown in the edit form.

| Variable | Usage |
|---|---|
| `--bg-primary` | Main page background |
| `--bg-secondary` | Header / footer background |
| `--bg-surface` | Cards and panels |
| `--bg-hover` | Hover state background |
| `--border` | Default border colour |
| `--accent` | Highlights, active indicators, header text |
| `--accent-dim` | Subtle accent tint for backgrounds |
| `--text-primary` | Main text |
| `--text-secondary` | Subdued text |
| `--text-muted` | Placeholder / label text |
| `--success` | Success state (green tones) |
| `--danger` | Danger/delete state (red tones) |
| `--btn-primary` | Primary action button background |
| `--btn-primary-text` | Primary action button text colour |

> **Note:** `--btn-primary` is separate from `--accent`. This prevents the common issue where a white or light accent colour makes buttons invisible. Set `--btn-primary` to a visible colour like `#2563eb` (blue).

---

## Layouts

### Sidebar Layout
- Left and right sliding sidebars
- Header menu toggle cycles: left → right → closed
- Best for mouse/keyboard use

### Touch Layout
- Full-height content area
- Bottom navigation bar with icons
- No sidebars
- Best for touchscreens and kiosk displays

---

## Profile Image

Upload a `.jpg` or `.png` image to represent the robot. Shown on the Home page.

---

## Import / Export

Profiles can be exported as JSON and imported on another instance.

**Export:** Open a profile for editing → Export button → saves JSON file  
**Import:** Profiles page → Import → paste JSON

Exported profiles include all colour settings and robot config, but **not** audio files, scripts, or servo configs (those live on the filesystem).

---

## Activating a Profile

Click **Activate** on any profile card. The active profile is stored in browser `localStorage` and persists between visits.

When a profile is activated:
- CSS variables are injected into the page
- The API URL is updated (frontend connects to that Brain Pi)
- The backend is notified (`PUT /profiles/{id}/activate`) so joystick bindings work correctly
