# 📋 Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 🔓 [Unreleased]

### ✅ Added

- Complete pong game engine in single `index.html` — no dependencies, no build step
- State machine: TITLE → MODE_SELECT → PLAY ↔ PAUSED → GAME_OVER → TITLE
- 1-player vs AI mode with imperfect tracking (random ±30px offset, recalculated every 500ms)
- 2-player local mode with full keyboard input (W/S for P1, Arrow Up/Down for P2)
- AABB collision with angle reflection based on paddle hit offset
- Ball speed escalation on each paddle hit (5% per hit, capped at 700 px/sec)
- Neon glow rendering via Canvas `shadowBlur` + `shadowColor`
- Web Audio API synthesized sound effects (square wave oscillators, no audio files)
- Screen shake on paddle hit and scoring events
- Touch controls for mobile browsers
- localStorage high score persistence across sessions
- Score to 11 win condition with GAME_OVER screen
- Spacebar pause/resume toggle during gameplay
- Blinking "PRESS ENTER TO START" prompt on title screen (500ms toggle)
- Center dashed line and "FIRST TO 11" HUD element
- NaN guard for high score read from localStorage
