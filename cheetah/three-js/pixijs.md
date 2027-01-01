---
title: "Rollback netcode for PixiJS: PurrNet Cheetah"
description: Add online multiplayer with prediction and rollback to a PixiJS game. Free, open source, with a ready-made package and starter game.
---

# PixiJS

PurrNet Cheetah supports PixiJS with its own package, [`@purrnet/pixi`](https://www.npmjs.com/package/@purrnet/pixi). You write the match in TypeScript, and PixiJS draws it. Each object of the match gets a `Container`, and the package moves it every frame.

You need [Node.js](https://nodejs.org) 24 and PixiJS 8 or newer.

## Start a new game

```sh
npm create purr my-game -- --renderer pixi
cd my-game
npm install
npm run dev
```

Open the address that `npm run dev` prints. A small 2D game is running, and its **Invite** button copies a link for a second player.

`src/runner.ts` is the match, `src/controls.ts` is the player's input, and `src/main.ts` draws it with PixiJS.

## Add it to a Vite project

1. Install the packages:

```sh
npm install @purrnet/cheetah @purrnet/pixi pixi.js
npm install -D @purrnet/vite
```

2. Add the plugin to `vite.config.ts`, beside any plugins you already have:

```ts
import { defineConfig } from "vite";
import purr from "@purrnet/vite";

export default defineConfig({ plugins: [purr()] });
```

[Add Cheetah to a Vite project](install-options.md#add-cheetah-to-a-vite-project-you-have) says more about the plugin.

## Draw the match

This draws the `Runner` of the starter game:

```ts
import { Application, Container, Graphics } from "pixi.js";
import { Simulation } from "@purrnet/pixi";
import { game } from "./game/game.js";   // written by the build
import { Runner } from "./runner.js";

const app = new Application();
await app.init({ resizeTo: window });
document.body.append(app.canvas);
const scene = app.stage.addChild(new Container());
scene.position.set(app.screen.width / 2, app.screen.height * 0.75);

const sim = await Simulation.load(game, { scene, canvas: app.canvas, pixelsPerUnit: 48, start: true });
sim.models(Runner, (runner) => new Graphics().rect(-19, -24, 38, 48).fill(runner.isOwner ? "#f2a33a" : "#6aa7e8"));

app.ticker.add(() => sim.frame());
```

`sim.models` can return any `Container`: a `Sprite`, a `Graphics` or a group of them. Draw it around its middle, and set a sprite's `anchor` to 0.5.

## Good to know

* **The match counts in units, with y up.** PixiJS counts in pixels, with y down. For anything you place yourself, use `x * pixelsPerUnit, -y * pixelsPerUnit`.
* **Top-down games use x and y**, with no gravity. A match on x and z isn't supported in 2D.
* **`scene` is the camera.** Move or scale it to look elsewhere.
* **To animate a model**, move its children. The package sets the position and rotation of what you return.

## Use the rest of the docs

Pick **Three.js** as your engine at the top of a page. Simulated code, input, commands and multiplayer are the same with PixiJS. Only the code that draws is different: use `@purrnet/pixi` where a page uses `@purrnet/three`.

The [package's README](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/pixi#readme) lists its API.

## Next

* [How Cheetah works](../how-it-works.md): ticks, prediction and rollback.
* [2D physics](../world/physics-2d/README.md): bodies that move the same on every machine.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): connect the players.
