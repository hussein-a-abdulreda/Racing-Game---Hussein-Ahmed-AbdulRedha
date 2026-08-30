# Racing-Game---Hussein-Ahmed-AbdulRedha
# Velocity - Cyber Highway 🚀

A high-speed, three-lane cyber-punk arcade racing game built entirely in a single HTML file using native HTML5 Canvas and JavaScript, requiring zero external libraries or assets.

## Features ✨
- **Dynamic Themes & Cars:** Choose from multiple futuristic environments (Cyber Blue, Solar Flare, Toxic Nova, Royal Violet, Crimson Pulse, Arctic Frost), each altering the vehicle model geometry, asphalt texture, and neon road-glow.
- **Special Abilities & Power-ups:** Collect and unleash unique active power-ups during gameplay:
  - 🛡️ **Shield:** Forcefield absorbing a single fatal collision.
  - ⏱️ **Chrono Slow-Mo:** Warps time to smoothly decelerate opponent traffic.
  - ⚡ **EMP Shockwave:** Discharges an electromagnetic pulse to disintegrate all surrounding traffic.
  - 👻 **Ghost Phase:** Shifts your vehicle out of phase to phase freely through cars.
  - 🔥 **Hyper Nitro:** Supercharges speed with full invulnerability and destructive momentum.
  - 🚀 **2X Overdrive:** Doubles distance score accumulation speed.
- **Game Modes:** 
  - **Solo Run:** Push your personal high score and maximize speed.
  - **2 Players (Turn-Based):** Compete on the same device taking alternating turns, comparing final distances to crown the winner.
- **Responsive Controls:** Fully playable via Desktop keyboards (`Arrow Keys` or `WASD`), on-screen touch buttons, or mobile horizontal swipe gestures.
- **Procedural Audio:** Built-in procedural sound generator utilizing the Web Audio API for custom engine pulses, power-up chimes, and retro background synthwave melodies.
- **Live Background Preview:** An automated autopilot gameplay loop rendered directly behind the main menu with customized theme synchronization.

## Technical Architecture & Guardrails 🛠️
- **Delta-Time Physics:** Movement, speed increments, and obstacle generation are calculated strictly using elapsed time (`dt`) between frames, ensuring identical game speed across 60Hz, 120Hz, and 144Hz displays.
- **Single-Loop Enforcement:** Prevents multiple game loops from stacking by clearing active frame handles (`cancelAnimationFrame`) prior to scheduling new frames.
- **Tunneling Prevention:** Enforces a rigid maximum delta time cap (`MAX_DELTA_TIME = 0.1`) so that minimizing the browser tab or switching windows never causes the vehicle to tunnel through obstacles upon return.
- **Fair Procedural Generation:** Guarantees that every generated row of traffic leaves at least one open path/lane for the player to navigate safely.

## Local Installation & Play 🕹️
1. Clone the repository or download the `index.html` file directly.
2. Open `index.html` in any modern web browser (Google Chrome, Safari, Firefox, Edge).
3. Press **Start Game**, select your mode and theme, and hit the highway!
