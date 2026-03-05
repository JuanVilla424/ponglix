# Context — ponglix

## 🎯 What This App Does

Ponglix is a retro neon Pong game playable in any modern browser. It supports 1-player vs AI and 2-player local modes, tracks scores to 11, and persists the high score in localStorage. All rendering uses the HTML5 Canvas 2D API with neon glow effects (`shadowBlur`/`shadowColor`), dual-pass bloom on paddles and ball, a 10-position ball trail, CRT scanlines, screen shake and color flash on score events. Sound effects are synthesized at runtime using the Web Audio API (`OscillatorNode` square waves with `GainNode` exponential decay) — no audio files needed. The `AudioManager` is lazy-initialized on the first user gesture to comply with browser autoplay policy.

## 📄 Single-File Architecture

The entire game lives in `index.html`:

- **`<style>`** — Inline CSS (dark background, canvas centering, responsive layout)
- **`<canvas id="game">`** — The render target (800×600 logical resolution)
- **`<script>`** — All game logic: state machine (TITLE→MODE_SELECT→PLAY→PAUSED/GAME_OVER), renderer, physics, input, AudioManager, screen effects

No build step. No dependencies. No bundler. Deploy by copying the single file.

## 🔑 Key Entry Points

- `index.html` — The game (only source file)

## 🚀 How to Run

```bash
# Open directly in browser
open index.html

# Or serve with npx
npx serve .
# Then visit http://localhost:3000
```

## 🌐 Environment Requirements

- Any modern browser with Canvas 2D and Web Audio API support (Chrome 60+, Firefox 55+, Safari 11+)
- No Node.js, no npm, no build tools required for gameplay
- `npx serve .` optional for local dev server

## 🚀 Deployment

Push to GitHub Pages — the single `index.html` is served as-is.
