---
title: "Rollback netcode for Three.js: PurrNet Cheetah"
description: What Cheetah needs on the web, the renderers and browsers it works with, and how to serve your game.
---

# What Cheetah supports on the web

PurrNet Cheetah is free rollback netcode for browser games, with an MIT license. You write your game in TypeScript, and Three.js or another renderer draws it.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## What you need

* [Node.js](https://nodejs.org) 24.22.1 or newer.
* A [Vite](https://vite.dev) project. `npm create purr` makes one.

## Pick a renderer

Your match is the same code with each of them:

| Renderer | Package | New project |
|---|---|---|
| Three.js | `@purrnet/three` | `npm create purr my-game` |
| [React Three Fiber](react-three-fiber.md) | `@purrnet/r3f` | `npm create purr my-game -- --renderer r3f` |
| [Babylon.js](babylon-js.md) | `@purrnet/babylon` | `npm create purr my-game -- --renderer babylon` |
| [Phaser](phaser.md) (2D) | `@purrnet/phaser` | `npm create purr my-game -- --renderer phaser` |
| [PixiJS](pixijs.md) (2D) | `@purrnet/pixi` | `npm create purr my-game -- --renderer pixi` |

Each project also has `@purrnet/cheetah`, which runs the match, and `@purrnet/vite`, which builds it when you save.

Do you use something else? [Connect your own renderer](../custom-engine.md#connect-a-browser-engine).

## Where your game can run

Chrome, Edge, Firefox and Safari. We haven't tested browsers on real phones.

When you put the game on your own server, send two HTTP headers with the page:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

On itch.io, turn on **SharedArrayBuffer support** instead. Without them, the game still runs, but slower, and the browser's console says why. `npm run dev` sends them for you.

## Good to know

* **There is no scene editor.** Your code spawns the objects, and you draw a model for each. Cheetah can read collision shapes from glTF files.
* **Physics is included,** in 3D and 2D. You don't need another physics library. See [Physics](../world/physics/README.md).
* **Agents walk through each other.** They find their way, but they don't avoid other agents.
* **Time can't run faster.** You can slow the match down or [pause it](../simulated-code/time-scale.md).
* **A room holds 2 to 64 players** if [nobody hosts](../multiplayer/consensus.md#what-a-room-can-hold).

## Next

* [Match settings](../multiplayer/settings.md): change the tick rate and the number of players.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): let friends join with a code.
