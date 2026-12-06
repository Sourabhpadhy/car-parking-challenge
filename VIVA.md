# Viva Questions and Answers

1. **Why did you use HTML, CSS, and JavaScript?** HTML structures the interface, CSS draws it, and JavaScript controls gameplay.
2. **Why is there no canvas?** The assignment requires DOM elements for cars, obstacles, slot, and HUD.
3. **What is `requestAnimationFrame`?** It repeatedly schedules a browser-friendly animation update.
4. **Why use delta time?** Movement stays consistent across different frame rates.
5. **What is the central game state?** One object stores score, timer, player physics, level, lives, and progress.
6. **How are levels represented?** `LEVELS` is a plain array of readable JavaScript objects.
7. **How does steering work?** Steering changes the angle only while the car is moving; reverse flips its direction.
8. **What is SAT collision detection?** The separating axis theorem projects rotated rectangles on axes to find a gap.
9. **What happens after a crash?** The car rolls back, bounces, loses 50 points and one life, and the screen shakes.
10. **How is parking validated?** All four rotated car corners must be inside the slot, aligned, slow, and stable for one second.
11. **How is the score calculated?** It is 500 base points plus time points and a precision bonus.
12. **Why use `localStorage` inside `try/catch`?** Browser storage can be blocked, so the game should still work.
13. **How does pause avoid duplicate loops?** It cancels the current animation frame and schedules one fresh frame on resume.
14. **How is sound generated?** Web Audio creates short oscillator tones; no audio files are needed.
15. **How does responsive design work?** The game uses a fixed logical 800×500 world and CSS scaling/media queries for smaller screens.
