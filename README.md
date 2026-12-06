# Car Parking Challenge

A beginner-friendly browser game for RGPV Assignment 2: Game Designing. Drive the CSS-drawn car into the highlighted parking slot without crashing.

## Run

Double-click `index.html` or open it directly in Chrome, Firefox, or Edge. No server, npm, build step, framework, CDN, image, audio file, or canvas is required.

## Controls

- `W` / `Arrow Up`: accelerate
- `S` / `Arrow Down`: brake and reverse
- `A` / `Arrow Left`, `D` / `Arrow Right`: steer
- `Space`: handbrake
- `P`: pause/resume
- `R`: restart the current level
- Touch arrow buttons appear on small/touch screens.

## Features

- DOM-based top-down parking lot with CSS-drawn cars
- Easy, Medium, and Hard level data in one readable `LEVELS` array
- Delta-time physics and held multi-key controls
- Oriented-rectangle SAT collision detection
- Three lives, crash penalties, countdown timer, parking progress ring
- One-second accurate parking validation with angle and speed rules
- Session scoring, precision bonus, per-difficulty high scores
- Web Audio oscillator feedback and mute toggle
- Pause, restart, next level, and confirmed full reset
- Responsive layout, collision shake/flash, slot glow, and success animation

## Structure

```text
index.html   Semantic interface and game hooks
style.css    Responsive layout, lot, entities, animations
script.js    Levels, state, physics, collisions, rules, UI and audio
README.md    This guide
REPORT.md    Assignment report
VIVA.md      Viva questions and answers
screenshots/ Screenshot location (.gitkeep included)
```

## Verification checklist

- [x] Direct-file HTML/CSS/JavaScript structure created with no dependencies.
- [x] Three difficulty objects, HUD, controls, overlays, and touch controls implemented.
- [x] Keyboard `keydown`/`keyup`, button `click`, resize, and touch events are wired with `addEventListener`.
- [x] DOM entities are created dynamically; no `<canvas>` is used.
- [x] Physics, timer, collision rollback, lives, parking progress, scoring, and game states are implemented.
- [x] Sound, mute, guarded localStorage high scores, and animations are implemented.
- [ ] Student should play each level in a browser and capture screenshots.
- [ ] Student may export `REPORT.md` to PDF/DOCX if required by the instructor.
