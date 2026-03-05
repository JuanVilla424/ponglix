# Context — ponglix

## 🎯 What This App Does

Ponglix is a retro neon Pong game playable in any modern browser. It supports 1-player vs AI and 2-player local modes, tracks scores to 11, and persists the high score in localStorage. All rendering uses the HTML5 Canvas 2D API with neon glow effects (`shadowBlur`/`shadowColor`), dual-pass bloom on paddles and ball, a 10-position ball trail, CRT scanlines, screen shake and color flash on score events. Sound effects are synthesized at runtime using the Web Audio API (`OscillatorNode` square waves with `GainNode` exponential decay) — no audio files needed. The `AudioManager` is lazy-initialized on the first user gesture to comply with browser autoplay policy.

## 📄 Single-File Architecture

The entire game lives in `index.html`:

- **`<style>`** — Inline CSS (dark background, canvas centering, responsive layout, touch indicator arrows)
- **`<canvas id="game">`** — The render target (800×600 logical resolution, scaled via CSS)
- **`<script>`** — All game logic: state machine (TITLE→MODE_SELECT→PLAY→PAUSED/GAME_OVER), renderer, physics, input, AudioManager, screen effects, touch controls

No build step. No dependencies. No bundler. Deploy by copying the single file.

## 📱 Responsive Scaling & Touch Controls

Canvas internal resolution is fixed at 800×600. Display size is set via CSS using `Math.min(window.innerWidth / 800, window.innerHeight / 600)` to fit any viewport. HiDPI/retina support multiplies `canvas.width/height` by `window.devicePixelRatio` and calls `ctx.scale(dpr, dpr)` so rendering stays crisp.

Touch input uses `touchstart`/`touchmove` on `document`. Touch coordinates are converted to canvas-space via `getBoundingClientRect()` and the CSS scale factor. In 1P mode the full screen controls the left paddle; in 2P mode left/right halves control each paddle. Tapping the center 20% width pauses the game. A landscape rotation hint overlay appears when `innerHeight > innerWidth` on touch devices.

Touch device detection uses CSS `(hover: none) and (pointer: coarse)` media queries (shows `▲▼` indicators) and `'ontouchstart' in window || navigator.maxTouchPoints > 0` for JS logic. The viewport meta includes `maximum-scale=1.0, user-scalable=no` to prevent accidental pinch-zoom. `overscroll-behavior: none` on `html`/`body` prevents pull-to-refresh during play.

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

GitHub Actions workflow (`.github/workflows/deploy.yml`) triggers on push to `main`. It uses `actions/checkout@v4` → `actions/configure-pages@v5` → `actions/upload-pages-artifact@v3` (uploads root `.`) → `actions/deploy-pages@v4`. Permissions: `pages: write`, `id-token: write`, `contents: read`. The live site is served at `https://JuanVilla424.github.io/ponglix/`.
