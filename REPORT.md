# Car Parking Challenge — Project Report

## 1. Cover Page

- **Student name:** Sourabh Padhy
- **Enrollment no.:** 0818CS241324
- **Game title:** Car Parking Challenge
- **Course/Institute:** RGPV

## 2. Game Introduction

Car Parking Challenge is a top-down browser game in which the player carefully drives a car into a marked parking slot. The objective is to park completely inside the slot, at the correct angle and at a low speed, before the countdown ends. The game becomes harder through tighter parking spaces, more obstacles, and moving traffic.

## 3. Game Rules

The player uses acceleration, reverse, steering, and handbrake controls. A successful park must keep all four car corners inside the slot for one second. The player earns 500 base points, 5 points per remaining second, and a precision bonus up to 200. Every crash removes one heart and 50 points. Three crashes or a timer reaching zero ends the game.

Easy has 90 seconds and ±18° tolerance, Medium has 75 seconds and ±12°, and Hard has 60 seconds and ±8°. Score carries between levels in one session.

## 4. Game Interface Design

The header contains the title. The HUD displays score, high score, time, lives, and level. The central game area is an 800×500 logical parking lot that scales responsively. Buttons below it start, pause, restart, reset, mute, and select difficulty.

```text
┌─────────────────────────────────────────────┐
│ Car Parking Challenge                        │
├─────────────────────────────────────────────┤
│ Score | High Score | Time | Lives | Level    │
├─────────────────────────────────────────────┤
│              PARKING LOT                     │
│       player car • obstacles • slot          │
├─────────────────────────────────────────────┤
│ Start Pause Restart Reset Mute Difficulty    │
├─────────────────────────────────────────────┤
│ How to play / controls / scoring rules       │
└─────────────────────────────────────────────┘
```

## 5. Technology Used

- **HTML:** semantic page structure, HUD, buttons, overlays, instructions, and dynamic game containers.
- **CSS:** responsive layout, parking-lot appearance, CSS-drawn cars, parking lines, transitions, glow, shake, flash, and touch controls.
- **JavaScript:** level objects, central state, DOM creation, keyboard/touch events, delta-time physics, SAT collision detection, timer, parking rules, score, audio, and localStorage.

## 6. Implementation

### Game loop

```javascript
function gameLoop(timestamp) {
  if (gameState !== 'playing') return;
  const deltaTime = Math.min((timestamp - state.lastTime) / 1000, .05);
  state.lastTime = timestamp;
  updatePlayerPhysics(deltaTime);
  updateTraffic(deltaTime);
  if (!handleCollision()) updateParkingProgress(deltaTime);
  updateTimer(deltaTime);
  updateHud();
  animationFrame = requestAnimationFrame(gameLoop);
}
```

The loop uses a capped delta time and updates physics, traffic, collisions, parking, timer, HUD, and the next frame.

### Keyboard handling

```javascript
function handleKeyDown(event) {
  const key = event.key.toLowerCase();
  if (['arrowup','arrowdown','arrowleft','arrowright',' '].includes(key)) {
    event.preventDefault();
  }
  keys[key] = true;
}
```

Held keys allow smooth acceleration and steering together while preventing page scrolling.

### Collision detection

```javascript
function checkOrientedRectangleCollision(first, second) {
  const axes = [];
  [first, second].forEach((item) => {
    axes.push({ x: Math.cos(item.angle), y: Math.sin(item.angle) });
    axes.push({ x: -Math.sin(item.angle), y: Math.cos(item.angle) });
  });
  // Project both rectangles on every axis; a gap means no collision.
  // The complete implementation checks all projections and returns true
  // only when no separating axis exists.
}
```

The real function applies the separating axis theorem to rotated rectangles.

### Parking check

```javascript
function checkParkingCondition() {
  const playerCorners = getCarCorners(state.player);
  const inside = playerCorners.every((point) => point.x >= slotLeft && point.x <= slotRight && point.y >= slotTop && point.y <= slotBottom);
  return inside && angleDifference <= tolerance && Math.abs(state.player.speed) <= PARKING_SPEED_LIMIT;
}
```

All four corners, angle tolerance, and low speed are required before progress can fill.

### Scoring

```javascript
function calculateLevelScore() {
  const precision = Math.max(0, Math.round(200 - centerDistance * 4 - angleError * 10));
  return 500 + Math.ceil(state.timeLeft) * 5 + Math.min(200, precision);
}
```

The score combines the base reward, remaining time, and precision.

### localStorage

```javascript
function saveHighScore() {
  try {
    localStorage.setItem('carParkingHighScores', JSON.stringify(highScores));
  } catch (error) {
    // Storage may be unavailable.
  }
}
```

The try/catch keeps the game usable when browser storage is blocked.

### DOM creation

```javascript
function createEntity(className, data, width, height) {
  const element = document.createElement('div');
  element.className = `entity ${className}`;
  element.style.width = `${width}px`;
  element.style.left = `${data.x}px`;
  element.style.top = `${data.y}px`;
  elements.world.appendChild(element);
  return element;
}
```

Cars, cones, and obstacles are ordinary DOM elements positioned in the logical world.

## 7. Game Screenshots

Add screenshots captured by the student to `screenshots/` and replace these placeholders:

- Start screen: `screenshots/start-screen.png`
- Gameplay: `screenshots/gameplay.png`
- Winning screen: `screenshots/winning-screen.png`
- Losing screen: `screenshots/losing-screen.png`

## 8. Conclusion

This project demonstrates semantic HTML, responsive CSS, JavaScript events, DOM manipulation, physics, collision detection, state management, scoring, Web Audio, and localStorage. Future improvements could include more levels, weather effects, custom car upgrades, a replay system, and accessibility settings.
