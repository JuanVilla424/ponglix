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
    RENDERER --> BALL_DRAW[Ball Draw]
    RENDERER --> PADDLE_DRAW[Paddle Draw]
    RENDERER --> SCORE_DRAW[Score Draw]
    RENDERER --> EFFECTS[Neon Glow Effects]

    PHYSICS[Physics Engine] --> BALL_MOVE[Ball Movement]
    PHYSICS --> AABB[AABB Collision Detection]
    PHYSICS --> REFLECT[Angle Reflection]
    PHYSICS --> SCREEN_SHAKE[Screen Shake]

    INPUT[Input Manager] --> KEYBOARD[Keyboard Events]
    INPUT --> TOUCH[Touch Events]
    INPUT --> AI[AI Controller]

    AUDIO[AudioManager] --> OSC[OscillatorNode - Square Wave]
    OSC --> HIT_SOUND[Paddle Hit Sound]
    OSC --> WALL_SOUND[Wall Bounce Sound]
    OSC --> SCORE_SOUND[Score Sound]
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
├── index.html          # Entire game (HTML + CSS + JS)
├── package.json        # Minimal metadata + start script
├── .gitignore
├── README.md
├── ARCHITECT.md
├── CONTEXT.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

## 🧩 Design Decisions

| Decision            | Choice                           | Rationale                                      |
| ------------------- | -------------------------------- | ---------------------------------------------- |
| Single file         | index.html                       | Zero friction — open and play, no build needed |
| No dependencies     | Vanilla JS + Canvas API          | Lightweight, no supply chain risk, long-lived  |
| Web Audio synthesis | OscillatorNode square waves      | No audio files to host; works offline          |
| Canvas 2D           | `shadowBlur` + `shadowColor`     | Neon glow without WebGL complexity             |
| Collision           | AABB (Axis-Aligned Bounding Box) | Sufficient for Pong; simple and fast           |
| Deployment          | GitHub Pages                     | Free static hosting for a single HTML file     |
