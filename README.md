# 🏓 Ponglix

[![Language](https://img.shields.io/badge/Language-HTML%2FJS-orange.svg)](index.html)
[![Version](https://img.shields.io/badge/Version-0.1.1-blue.svg)](package.json)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue.svg)](https://JuanVilla424.github.io/ponglix/)

A retro neon Pong game built with pure HTML5 Canvas and vanilla JavaScript. Zero dependencies, single file, synthesized sound effects via Web Audio API. **Built entirely by AI** — every line of code, every commit, and every deployment was produced autonomously by [teamoon](https://github.com/JuanVilla424/teamoon) AI autopilot.

**🎮 Live demo:** https://JuanVilla424.github.io/ponglix/

---

## 📚 Table of Contents

- [🌟 Features](#-features)
- [🎮 Iterations](#-iterations)
- [🚀 Getting Started](#-getting-started)
  - [📋 Prerequisites](#-prerequisites)
  - [🔨 Installation](#-installation)
  - [🔧 Environment Setup](#-environment-setup)
  - [🛸 Pre-Commit Hooks](#-pre-commit-hooks)
- [📋 Scripts](#-scripts)
- [🤝 Contributing](#-contributing)
- [📫 Contact](#-contact)
- [📜 License](#-license)

---

## 🌟 Features

- **1P vs AI** — Play against an adaptive computer opponent
- **2P Local** — Two-player mode on the same keyboard
- **Neon glow aesthetic** — Canvas `shadowBlur` + `shadowColor` for retro visuals
- **Web Audio sounds** — Synthesized sound effects via `OscillatorNode` (square waves), no audio files required
- **Screen shake** — Impact feedback for immersive gameplay
- **Mobile touch controls** — Touch zones for left/right paddles, tap center to pause, landscape hint
- **Responsive design** — Canvas scales to fit any viewport while maintaining 800x600 internal resolution
- **Score to 11** — Classic Pong win condition
- **localStorage high score** — Persistent personal best across sessions

---

## 🎮 Iterations

| Game                                                                  | Play                                                                          |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [Stakka](https://github.com/JuanVilla424/stakka) — Tetris             | [juanvilla424.github.io/stakka](https://juanvilla424.github.io/stakka/)       |
| [Invadrix](https://github.com/JuanVilla424/invadrix) — Space Invaders | [juanvilla424.github.io/invadrix](https://juanvilla424.github.io/invadrix/)   |
| [PixelSnek](https://github.com/JuanVilla424/pixelsnek) — Snake        | [juanvilla424.github.io/pixelsnek](https://juanvilla424.github.io/pixelsnek/) |
| [Ponglix](https://github.com/JuanVilla424/ponglix) — Pong             | [juanvilla424.github.io/ponglix](https://juanvilla424.github.io/ponglix/)     |

---

## 🚀 Getting Started

### 📋 Prerequisites

- Any modern browser with Canvas 2D and Web Audio API support (Chrome 60+, Firefox 55+, Safari 11+)
- No Node.js, npm, or build tools required to play the game

### 🔨 Installation

```bash
git clone https://github.com/JuanVilla424/ponglix.git
cd ponglix
```

### 🔧 Environment Setup

Just open `index.html` in any modern browser — no install, no build step.

```bash
# Option 1: Open directly
open index.html

# Option 2: Serve locally
npx serve .
# Then visit http://localhost:3000
```

### 🛸 Pre-Commit Hooks

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

---

## 📋 Scripts

| Script  | Command                     | Description                         |
| ------- | --------------------------- | ----------------------------------- |
| `start` | `npx serve .`               | Serve the game locally on port 3000 |
| `build` | `echo No build step needed` | No compilation required             |
| `test`  | `npm run test`              | Run the test suite                  |

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for our community standards before submitting changes.

---

## 📫 Contact

Maintainer: [JuanVilla424](https://github.com/JuanVilla424)

---

## 📜 License

This project is licensed under the MIT License. You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, provided the original copyright notice and permission notice appear in all copies. See [LICENSE](LICENSE) for full details.
