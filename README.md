# ESCAPE: THE LAST ROUTE — Complete Playable Web Prototype

This package is a substantially expanded, playable 50-room browser prototype:
- 5 phases × 10 rooms
- Boy/girl selection
- 5 faces per gender
- Third-person 3D scene
- Mobile joystick movement
- Right-side camera-look control
- 50-room progression
- Room-specific story phase identity
- Environmental clue interaction
- NPC interaction and player choice
- Consequences (time changes and narrative feedback)
- Countdown pressure
- Procedural 3D environment and character
- Synthesized interaction audio
- Tension cues through time pressure and alarms/toasts
- Final escape condition

IMPORTANT:
This is a self-contained prototype, not a finished AAA commercial game. It uses procedural 3D assets and a Three.js CDN dependency. For the final production-quality version, replace the procedural assets with professionally modeled/animated characters and environments, recorded voice acting, licensed/original music, richer NPC AI, branching story data, and native Android packaging.

Run:
1. Open index.html in a modern browser with internet access (Three.js is loaded from jsDelivr).
2. For best mobile behavior, serve the folder from a local/HTTPS web server rather than file:// if the browser blocks scripts.
3. Select gender and one of five faces, then start.
4. Use the left joystick to move, drag the right side to rotate the camera, and press INTERACT near objects.

The 50 rooms are generated from the same core gameplay architecture so the prototype remains lightweight. A production build should author each room's geometry, puzzle logic, NPC scenes, voice, music, and consequences individually.
