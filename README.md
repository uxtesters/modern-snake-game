# Modern Snake Game

A lightweight browser-based Snake game rendered on an HTML canvas and served with Vite.

## Features

- Smooth snake movement with keyboard, swipe, and on-screen mobile controls.
- Three difficulty modes:
  - **Easy:** wrap around the board edges.
  - **Medium** and **Hard:** hitting a wall ends the game.
- Food respawns when eaten. The game has two food balls at score 30 and three at score 60.
- Your high score is saved in the browser.
- Fill the board to become the **Champion Snake Trojan**.

## Gameplay demo

![Animated gameplay demo](assets/VID.gif)

## Screenshot

![Game start screen](assets/DEMO.png)

## Run locally

Requires Node.js and npm.

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite (by default, <http://localhost:3000>). If that port is in use, run:

```bash
npm run dev -- --port 3001
```

## Controls

- **Move:** Arrow keys or WASD
- **Mobile:** swipe or use the on-screen direction pad
- **Pause/resume:** Space
- **Restart:** R

## Development

```bash
npm run build
npm run typecheck
```

The game itself is in `index.html`; Vite provides the development server and production build.
