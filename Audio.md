# Audio System

Pi Brain's audio system is profile-scoped — each robot has its own library of sounds organised into categories.

---

## Pages

| Page | Purpose |
|---|---|
| `/audio` | Playback — browse by category, play files, stop audio |
| `/audio-library` | Management — upload, rename, tag, delete files |

---

## Audio Playback (`/audio`)

Files are grouped into category tabs across the top.

- **All** tab shows every file grouped by category
- Category tabs (Alarm, Happy, etc.) show only files in that category
- Each card has a **▶ Play** button
- The **Random** button in each section plays a random file from that category
- A **now playing** bar appears at the top when audio is active

Volume is controlled from the speaker icon in the header (available on every page).

---

## Audio Library (`/audio-library`)

Accessible from **Settings → Audio Library** or directly at `/audio-library`.

### Uploading Files

1. Click **Choose File** and select a `.mp3`, `.wav`, or `.ogg` file
2. Enter or select a **category** (uses a datalist of existing categories)
3. Click **Upload**

### Managing Files

Each file row shows:
- Filename
- Category input (auto-saves on blur)
- **Rename** button — edit inline, press Enter to confirm
- **Delete** button — removes file and its tag

### Categories

Categories are created automatically when you assign a tag. You can also manage them explicitly:
- The category input uses a datalist showing all existing categories
- Typing a new name creates a new category on save

---

## Category Tags

Each audio file can have one category tag, stored in `profiles/{id}/audio_tags.json`.

If a file has no tag, the Audio page uses the filename prefix as a fallback (e.g. `happy_beep.mp3` → category `happy`).

Known prefix categories: `alarm`, `happy`, `hum`, `misc`, `quote`, `razz`, `sad`, `sent`, `ooh`, `proc`, `whistle`, `scream`, `theme`

---

## API Endpoints (for scripts)

| Endpoint | Description |
|---|---|
| `GET /profiles/{id}/audio/play/{filename}` | Play a specific file |
| `GET /profiles/{id}/audio/random/{category}` | Play random from category |
| `POST /profiles/{id}/audio/stop` | Stop current playback |
| `GET /volume` | Get current volume (0–100) |
| `PUT /volume/{level}` | Set volume |

These can also be used in `.scr` scripts:
```
audio play r2_happy.mp3
audio random happy
```

---

## Joystick Integration

Buttons on the joystick controller can be bound to:
- **Audio — Play file** (specific file)
- **Audio — Random category** (random from a category)

Configure in **Admin → Controller Config**.
