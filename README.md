# NEON VIPER: OVERDRIVE — APEX OMEGA v4.0

Single-file 60fps HTML5 Canvas arcade engine combining a reactive spring-physics grid, multi-phase boss combat, Rival AI, and zero-asset procedural Web Audio DSP synthesis.

[![Play Live](https://img.shields.io/badge/Play_Live-snakegame--virid--two.vercel.app-00F3FF?style=for-the-badge&logo=vercel&logoColor=03040A)](https://snakegame-virid-two.vercel.app)

---

## Engineering Highlights

- **Reactive Spring-Physics Grid:** 60fps Canvas 2D renderer (`~0.4–0.8ms` draw budget) that warps and ripples dynamically around orb pickups, boosts, and shockwaves—packaged inside a single self-contained `index.html`.
- **Zero-Asset Procedural Web Audio Synthesizer:** Synthesizes all arcade SFX, combo chimes, and overdrive feedback in real time using the browser Web Audio API with zero external MP3/WAV requests.
- **4 Distinct Game Modes:**
  - **OVERDRIVE:** Escalating sectors, portals, lasers, mutators, and the **Prism Warden** boss battle (eat orbs to fire homing counter-bolts).
  - **RIVAL AI:** Head-to-head race against an autonomous crimson AI Viper competing for orbs.
  - **BLITZ 120:** 2-minute high-speed score attack (`-5s` crash penalty).
  - **ZEN FLOW:** Wrap-around walls with zero lethal hazards.
- **Meta-Progression & Cross-Input:** Unlockable chassis skins, Cyber Shop upgrades, 12 unlockable trophies, desktop WASD/Arrow + Snap-Drift controls, and responsive mobile touch controls.

---

## Tech Stack

- **Rendering & Physics:** HTML5 Canvas 2D, Vanilla ES6+ JavaScript, GPU-composited Tailwind CSS (`3.4.17`)
- **Audio:** Native Browser Web Audio API (`AudioContext`)
- **Hosting:** Zero-build single-file Vercel deployment ([snakegame-virid-two.vercel.app](https://snakegame-virid-two.vercel.app))

---

## Local Run

Open `index.html` directly in any browser or serve with:

```bash
npx serve .
```
