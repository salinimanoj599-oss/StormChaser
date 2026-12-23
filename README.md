# ⛈ STORM CHASER

A 2D top-down survival game built with **HTML5**, **CSS3**, **Vanilla JavaScript**, and **HTML5 Canvas**.

## Game Description
A dangerous storm is approaching! Navigate through outdoor terrain, avoid moving storm cells and static obstacles, and reach the safe shelters before time runs out or your health drops to zero.

## Game Objectives
- Survive the storm and reach the glowing green **Safe Shelter** zones.
- Avoid red **Storm Cells** (which deal damage and reduce your HP).
- Complete **Level 1** (single shelter) and **Level 2** (dual shelter objectives) as quickly as possible to maximize your score.

## Controls
- **Desktop:** `W`, `A`, `S`, `D` or `Arrow Keys` to move (supports smooth diagonal movement).
- **Mobile / Touch:** On-screen D-Pad controls.
- **UI Controls:** `START GAME`, `INSTRUCTIONS`, `SOUND` toggle, `PAUSE`, `RESTART`, and `MAIN MENU`.

## Level 1 Instructions
- Start on the left side of the map.
- Navigate around obstacles, trees, rocks, and bushes while avoiding the moving storm cell.
- Reach the single **Safe Shelter** on the right side before the 60-second timer expires.

## Level 2 Instructions
- Navigate a denser obstacle layout with multiple moving storm cells.
- Activate **both** Safe Shelters (top-right and bottom-right) before the 75-second timer expires to win.

## Main Features
- **Main Menu & Instructions Modal:** Start Game, Instructions dialog, and Sound toggle.
- **Top-Down 2D Environment:** Grassy terrain, roads, walking paths, trees, rocks, bushes, storm clouds, rain, and lightning flashes.
- **Animated Player Character:** Survival character with idle/walking animations and direction-based orientation.
- **Smooth Collision System:** Axis-separated collision response against obstacles, trees, rocks, bushes, and map boundaries.
- **Health, HUD & Audio:** Dynamic HP, shelter progress, storm proximity warning (`CLEAR` / `WARNING` / `CRITICAL`), score, timer, pause/resume, and Web Audio API sound effects.

## Technologies Used
- HTML5 & HTML5 Canvas
- CSS3 (Responsive desktop & mobile layout)
- Vanilla JavaScript (ES6+) & Web Audio API

## Installation & How to Run
1. Clone or download the project folder.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Click **START GAME** to play!
