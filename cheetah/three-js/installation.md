---
description: Three steps to a web game with Cheetah in it.
---

# Installation

Three steps, about five minutes. You get a small game that runs in your browser.

Already have a Vite project? [Add Cheetah to it](install-options.md#add-cheetah-to-a-vite-project-you-have) instead.

## 1. Install Node.js

You need [Node.js](https://nodejs.org) 24.22.1 or newer. To see which one you have, run `node --version` in a terminal.

## 2. Make a project

Run these in a terminal:

```
npm create purr my-game
cd my-game
npm install
```

This makes a Three.js game. For something else, use another first line:

| Drawn with | First line |
|---|---|
| [React Three Fiber](react-three-fiber.md) | `npm create purr my-game -- --renderer r3f` |
| [Babylon.js](babylon-js.md) | `npm create purr my-game -- --renderer babylon` |
| [Phaser](phaser.md) (2D) | `npm create purr my-game -- --renderer phaser` |
| [PixiJS](pixijs.md) (2D) | `npm create purr my-game -- --renderer pixi` |

## 3. Play it

```
npm run dev
```

Open the address it prints (`http://localhost:5173`). A small example game is running. Cheetah is installed.

Keep `npm run dev` running while you work. It builds the game each time you save. If your code has a mistake, the page shows it, with the line.

The first build also downloads `purr`, the program that builds your match (about 70 MB). The build continues when it finishes.

## Next

**[Make your first game](../getting-started/your-first-game.md)**: two scripts, a page that draws them, and a second player.

For anything else, see [Upgrade, and other ways to install](install-options.md).
