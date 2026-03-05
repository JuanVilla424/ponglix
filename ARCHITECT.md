# Architecture — ponglix

## 🏗️ Overview

Ponglix is a single-file HTML5 Canvas game with no dependencies and no build step. All logic is embedded in `index.html` — CSS for styling, a `<canvas>` element for rendering, and a `<script>` block containing the full game engine.

## 🛠️ Tech Stack

| Layer      | Technology                     |
| ---------- | ------------------------------ |
| Rendering  | HTML5 Canvas 2D API            |
| Audio      | Web Audio API (OscillatorNode) |
| Input      | Keyboard events + Touch events |
| State      | JavaScript ES6+ (no framework) |
| Storage    | localStorage (high score)      |
| Deployment | GitHub Pages (static file)     |

## 🗺️ Component Diagram

```mermaid
graph TD
    GSM[Game State Machine] --> RENDERER
    GSM --> PHYSICS
    GSM --> INPUT
    GSM --> AUDIO

    GSM -->|TITLE| TITLE_SCREEN[Title Screen]
    GSM -->|PLAY| GAME_LOOP[Game Loop]
    GSM -->|PAUSED| PAUSE_OVERLAY[Pause Overlay]
    GSM -->|GAME_OVER| GAME_OVER_SCREEN[Game Over Screen]

    RENDERER[Renderer] -->|shadowBlur + shadowColor| CANVAS[Canvas 2D Context]
    RENDERER --> BALL_DRAW[Ball Draw - arc + trail]
    RENDERER --> PADDLE_DRAW[Paddle Draw - dual glow pass]
    RENDERER --> SCORE_DRAW[Score Draw - colored glow]
    RENDERER --> EFFECTS[Neon Glow Effects]
    RENDERER --> SCANLINES[CRT Scanlines]
    RENDERER --> SCREEN_SHAKE[Screen Shake - ctx.translate]
    RENDERER --> SCORE_FLASH[Score Flash Overlay]
    RENDERER --> BALL_TRAIL[Ball Trail - position history]

    PHYSICS[Physics Engine] --> BALL_MOVE[Ball Movement]
    PHYSICS --> AABB[AABB Collision Detection]
    PHYSICS --> REFLECT[Angle Reflection]

    INPUT[Input Manager] --> KEYBOARD[Keyboard Events]
    INPUT --> TOUCH[Touch Events - touchstart/touchmove]
    INPUT --> TOUCH_ZONES[Touch Zones - left/right halves]
    INPUT --> AI[AI Controller]
    INPUT --> RESPONSIVE[Responsive Scaling - CSS + devicePixelRatio]

    AUDIO[AudioManager] --> OSC[OscillatorNode - Square Wave]
    OSC --> HIT_SOUND[Paddle Hit 440Hz 50ms]
    OSC --> WALL_SOUND[Wall Bounce 220Hz 30ms]
    OSC --> SCORE_SOUND[Score Arpeggio 330-440-660Hz]
    OSC --> GAMEOVER_SOUND[Game Over Sweep 440-110Hz]
    OSC --> MENU_SOUND[Menu Select 880Hz 80ms]
```

## 🔄 Data Flow Diagram

```mermaid
flowchart LR
    KB[Keyboard / Touch] --> INPUT_MGR[Input Manager]
    INPUT_MGR --> PADDLE_VEL[Paddle Velocity]
    AI_CTRL[AI Controller] --> PADDLE_VEL

    PADDLE_VEL --> PHYSICS_ENGINE[Physics Engine]
    PHYSICS_ENGINE --> GAME_STATE[Game State]

    GAME_STATE --> RENDERER2[Renderer]
    RENDERER2 --> CANVAS2[Canvas Output]

    GAME_STATE --> AUDIO_MGR[AudioManager]
    AUDIO_MGR --> SPEAKER[Web Audio Output]

    GAME_STATE --> LOCAL_STORE[localStorage]
    LOCAL_STORE -->|high score| GAME_STATE
```

## 🎮 Game State Machine

```mermaid
stateDiagram-v2
    [*] --> TITLE
    TITLE --> MODE_SELECT : Enter
    MODE_SELECT --> PLAY : 1 (Single Player) or 2 (Two Players)
    PLAY --> PAUSED : Space
    PAUSED --> PLAY : Space
    PLAY --> GAME_OVER : Score reaches 11
    GAME_OVER --> TITLE : Enter
```

## 📁 File Structure

```
ponglix/
├── index.html                        # Entire game (HTML + CSS + JS)
├── package.json                      # Minimal metadata + start script
├── .github/
│   └── workflows/
│       └── deploy.yml                # GitHub Pages CD workflow (push to main)
├── .gitignore
├── README.md
├── ARCHITECT.md
├── CONTEXT.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## 🧩 Design Decisions

| Decision            | Choice                                   | Rationale                                                |
| ------------------- | ---------------------------------------- | -------------------------------------------------------- |
| Single file         | index.html                               | Zero friction — open and play, no build needed           |
| No dependencies     | Vanilla JS + Canvas API                  | Lightweight, no supply chain risk, long-lived            |
| Web Audio synthesis | OscillatorNode square waves              | No audio files to host; works offline                    |
| Canvas 2D           | `shadowBlur` + `shadowColor`             | Neon glow without WebGL complexity                       |
| Dual draw pass      | Inner glow + outer bloom                 | Layered shadowBlur passes create neon bloom              |
| Ball trail          | 10-position history array                | Decreasing radius + alpha per frame                      |
| Screen shake        | `ctx.translate` with random offset       | Standard game-dev pattern, easy to implement             |
| Score flash         | Full-canvas rect overlay                 | Immediate visual feedback on score events                |
| CRT scanlines       | Horizontal lines globalAlpha=0.03        | Retro aesthetic without performance cost                 |
| AudioContext lazy   | Init on first user gesture               | Browser autoplay policy compliance                       |
| Collision           | AABB (Axis-Aligned Bounding Box)         | Sufficient for Pong; simple and fast                     |
| Responsive scaling  | CSS size via `Math.min(vw/800, vh/600)`  | Internal 800×600 stays fixed; CSS scales display size    |
| HiDPI support       | `canvas.width = 800 * dpr`, `ctx.scale`  | Crisp rendering on retina/high-DPI screens               |
| Touch controls      | `touchstart`/`touchmove` → canvas coords | Smooth paddle targeting via `getBoundingClientRect()`    |
| Touch detection     | `(hover:none) and (pointer:coarse)` CSS  | More reliable than `ontouchstart`; also controls UI show |
| Landscape hint      | Portrait overlay when `innerH > innerW`  | Guides mobile users to best play orientation             |
| Zoom prevention     | `maximum-scale=1.0, user-scalable=no`    | Prevents accidental pinch-zoom during gameplay           |
| Scroll prevention   | `overscroll-behavior: none` on html/body | Prevents pull-to-refresh interfering with touch input    |
| Deployment          | GitHub Actions → GitHub Pages            | Automated CD on push to main; free static hosting        |
