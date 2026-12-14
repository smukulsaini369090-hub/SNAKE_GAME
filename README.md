# NEON VIPER: OVERDRIVE — APEX OMEGA v4.0

Single-file 60fps HTML5 Canvas arcade game featuring a reactive spring-physics grid, multi-phase boss combat (`Prism Warden`), autonomous Rival AI, Cyber Shop progression, and zero-asset procedural Web Audio synthesis.

[![Play Live](https://img.shields.io/badge/Play_Live-snakegame--virid--two.vercel.app-00F3FF?style=for-the-badge&logo=vercel&logoColor=03040A)](https://snakegame-virid-two.vercel.app)

---

## Project Overview

**NEON VIPER: OVERDRIVE** runs completely in the browser from a single `index.html` with zero external image sprites or MP3/WAV audio files:
- **Reactive Spring-Physics Grid (`ReactiveGrid`):** Background wireframe deforms and ripples dynamically around orb pickups, boosts, explosions, and boss shockwaves inside a `<1ms` per-frame Canvas 2D budget guarded by `GlowSpriteCache` and `PerformanceGovernor`.
- **Zero-Asset Web Audio DSP (`SoundEngine`):** Procedurally generates retro synth SFX, combo harmonic escalations, and overdrive impact cues directly via `AudioContext`.
- **4 Playable Game Modes:**
  - **OVERDRIVE:** Escalating sectors, portals, lasers, mutators, and the **Prism Warden** boss battle (eating orbs fires homing counter-bolts).
  - **RIVAL AI:** Head-to-head race against an autonomous AI Viper competing for pickups.
  - **BLITZ 120:** 2-minute high-speed time attack (`-5s` collision penalty).
  - **ZEN FLOW:** Wrap-around edges with non-lethal casual flow.
- **Persistent Meta-Progression (`StorageManager`):** Stores unlocked chassis skins (`SKINS`), Cyber Shop upgrades, high scores, and trophies in `localStorage`.

---

## Architecture & Directory Tree

```text
SNAKE_GAME/
├── index.html      # Complete single-file game: Canvas 2D renderer, physics grid, Web Audio DSP, AI rival, boss loop & HUD
├── vercel.json     # Production edge HTTP security headers (strict CSP allowlisting Tailwind CDN & fonts, HSTS, X-Frame-Options)
├── README.md       # Architecture breakdown, OS setup steps & troubleshooting guide
├── llms.txt        # llmstxt.org context file indexing core JS classes and setup commands
└── .gitignore      # Excludes local tool caches, Vercel metadata, and OS temporary files
```

### Core Class Responsibilities (`index.html`)
- `StorageManager`: Reads/writes player coins, high scores, skins, upgrades, and achievement state safely to `localStorage`.
- `SoundEngine`: Initializes Web Audio API oscillators/filters unlocked on user input and synthesizes game SFX procedurally.
- `GlowSpriteCache` & `PerformanceGovernor`: Pre-renders radial glow sprites offscreen and dynamically scales effects if FPS drops.
- `ReactiveGrid` & `EffectsManager`: Simulates spring-mass grid deformations, particle bursts, shockwaves, and screen-shake impulses.
- `NeonViperGame`: Main `requestAnimationFrame` delta-time loop, collision/portal/laser engine, Rival AI pathing, Prism Warden boss AI, and keyboard/touch HUD bindings.

---

## Prerequisites

- **Browser:** Any modern desktop or mobile browser supporting HTML5 Canvas 2D, `localStorage`, and Web Audio API.
- **Local HTTP Server (Optional):** **Node.js 18+** or **Python 3.9+** (you can also double-click `index.html` directly, though HTTP serving is recommended for consistent `localStorage` origin scoping).
- **API keys / Backend:** **None** (`0` secrets required).

---

## Step-by-Step OS Setup Guide

### Windows (PowerShell)
```powershell
git clone https://github.com/smukulsaini369090-hub/SNAKE_GAME.git
cd SNAKE_GAME

# Option A: Open directly in default browser
Start-Process .\index.html

# Option B: Serve via HTTP (recommended for persistent localStorage per localhost port)
npx serve .
# Or with Python:
python -m http.server 8080
```

### Linux / macOS (Bash / Zsh)
```bash
git clone https://github.com/smukulsaini369090-hub/SNAKE_GAME.git
cd SNAKE_GAME

# Option A: Serve via HTTP
npx serve .
# Or with Python 3:
python3 -m http.server 8080
```
Open `http://localhost:3000` (Node) or `http://localhost:8080` (Python) in your browser.

---

## Configuration & Usage

- **Controls (Desktop):** `WASD` or Arrow Keys to steer, `Shift`/`Space` to Boost / Snap-Drift, `P` or `Esc` to Pause.
- **Controls (Mobile):** Built-in responsive touch directional HUD appears automatically on touch viewports.
- **Security Headers (`vercel.json`):** Enforces `Content-Security-Policy` allowlisting Tailwind CDN (`https://cdn.tailwindcss.com`) and Google Fonts, `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- **Environment Variables:** None needed. Progress is saved locally under browser `localStorage`.

---

## Troubleshooting

- **No sound on launch:** Modern browsers suspend `AudioContext` until the first click/keypress. Click **START** or press any movement key to unlock `SoundEngine`.
- **High scores reset when reopening file directly:** Some browsers isolate `localStorage` per `file://` path. Serve the folder over `http://localhost` (`npx serve .` or `python -m http.server 8080`) for reliable save persistence.
- **Low FPS on integrated graphics / battery saver:** Enable Performance Mode inside the game settings HUD or let `PerformanceGovernor` throttle particle density automatically.
