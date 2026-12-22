# EyeZen — Cinematic Eye Exercise & Relaxation

**Live Website:** [https://manaswi0920-cloud.github.io/eyezen/](https://manaswi0920-cloud.github.io/eyezen/)

A calm, distraction-free web application for smooth eye tracking exercises, 20-20-20 breaks, and guided relaxation routines.

## Features

- **8 Exercise Modes**: Horizontal, Vertical, Diagonal, Rotational (CW/CCW), Figure-8 Infinity, Near-to-Far Focus, 20-20-20 Blink Reset, and Guided Routine (3, 5, or 10 minutes).
- **Cinematic Glassmorphic UI**: Deep obsidian background with auto-hiding controls while playing so you can focus strictly on the light.
- **Customizable Visuals**: Choose between Glowing Orb, Minimal Pulse, Soft Ring, or Firefly Trail styles, 4 eye-safe color palettes, dot size, and movement speed.
- **Gentle Web Audio Chimes**: Soft synthesized audio cues for start, turns, blink pacing, and session completion.
- **Local Progress & Streaks**: Tracks completed sessions, total minutes, and daily streak using `localStorage`.
- **Reminders & Native Alarms**: Browser notification reminders (20/30/45/60 min intervals) and one-click recurring `.ics` calendar alarm export.
- **Keyboard Shortcuts**:
  - `Space` — Play / Pause
  - `R` — Reset exercise
  - `F` — Toggle fullscreen
  - `Esc` — Close open panels

## Files

- `index.html` — Complete self-contained application (HTML, CSS, Canvas engine, Web Audio)
- `favicon.svg` — Vector app icon
- `manifest.webmanifest` — Web app manifest
- `.nojekyll` — Ensures GitHub Pages serves static assets directly without Jekyll processing

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder with any static server.
