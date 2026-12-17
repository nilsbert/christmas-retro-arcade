# 🎄 Santa's Sprint Arcade — 3D Christmas Agile Retrospective Icebreaker

A zero-build, single-file **Three.js 3D Christmas Arcade & Agile Retrospective Tool** engineered specifically to be embedded directly inside **Miro** via iFrame.

🔗 **Live Demo (GitHub Pages):** https://nilsbert.github.io/christmas-retro-arcade/

---

## 📌 How to Embed in Miro (30 Seconds)

1. Open your **Miro** board.
2. Click **`+` (More apps / Tools)** on the left toolbar → search for **Embed iFrame code** (or **Iframe**).
3. Paste this snippet and click **Embed**:

```html
<iframe
  src="https://nilsbert.github.io/christmas-retro-arcade/"
  width="960"
  height="600"
  frameborder="0"
  allowfullscreen
  allow="clipboard-write"
></iframe>
```

> **Tip:** All 3 modes are **100% playable with mouse or touch alone** (no keyboard focus required inside Miro iFrames), feature an instant **`EN | DE`** language toggle, and include a **Mute/Unmute (`🔊`/`🔇`)** button for live Zoom/Teams calls.

---

## 🎮 What's Inside (3 Playable 3D Modes)

### 1. 🛷 Sleigh Sprint (60s 3D Runner)
- Steer Santa's 3D sleigh with your mouse, finger, or `←`/`→` keys.
- Collect **Value Gifts** (`+100`), **Golden Release Gifts** (`+250`), and **Hot Cocoa Shields** (`+1 Shield`).
- Dodge **Scope Creep Snowballs** and **Legacy Code Snowmen**.
- Ends with your **Agile Rank**, a **1-click "Copy Score for Miro Sticky"** button, and a bonus Retro Question.

### 2. ❄️ Snowball Bug Toss (60s 3D Target Gallery)
- Click or tap anywhere in the snowy workshop courtyard to throw 3D parabolic snowballs.
- Hit **Endless Meeting Snowmen** (`+100`), **Scope Creep Grinches** (`+150`), and strafing **Flaky Build Yetis** (`+200`) — while avoiding **Golden Value Gifts** (`-50`).
- Share your accuracy and score straight onto a Miro sticky note!

### 3. 🎁 Mystery Gift Retro (Interactive 3D Retro Unwrapper)
- Click any of the 10 orbiting 3D gifts around the Christmas tree (or hit **🎲 Unwrap Random Gift**).
- **30 curated bilingual (EN/DE) prompts** across 5 categories:
  - 🟢 **Gifts (Glad)** — Wins & Kudos
  - 🔵 **Snowstorms (Sad)** — Impediments & Surprises
  - 🔴 **Fireplace (Mad)** — Frustrations to Leave in 2026
  - 🟡 **North Star (Wish)** — 2027 Agile Experiments
  - 🟣 **Elf Icebreaker** — Fun Holiday Warm-ups
- Includes **1-click "Copy for Miro Sticky"** and a built-in **Retro Timer** (`1m` / `2m` / `5m` + gentle finish chime).

---

## 🧭 Agile Retrospective Facilitation Playbook

### ⚡ 5-Minute Energizer (Before Any Year-End Retro)
1. Embed the game right next to your Miro retro board.
2. Give the team **60 seconds** in **Sleigh Sprint** or **Snowball Bug Toss**.
3. Everyone clicks **"Copy Score for Miro Sticky"** and pastes their score card onto the board for a quick laugh and friendly leaderboard.

### 🎄 15-Minute Full Christmas Retro
1. Open **Mystery Gift Retro** in the embedded frame.
2. Start with 1–2 **🟣 Elf Icebreaker** prompts (`1m` timer) as a warm-up.
3. Draw 1 prompt each from **🟢 Gifts**, **🔵 Snowstorms**, **🔴 Fireplace**, and **🟡 North Star** (`2m`–`5m` timer per category), pasting each prompt card onto Miro as a section header for sticky notes.

---

## 🛠️ Tech Stack
- **Three.js (r147)** — 100% procedural 3D meshes, lighting, snow particles, raycasting, and animations (zero external textures or CORS issues).
- **Web Audio API** — Procedural festive chimes, snowball whoosh, and timer bells.
- **Zero Build** — Single `index.html` file ready for GitHub Pages.
