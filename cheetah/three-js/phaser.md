---
title: "Rollback netcode for Phaser: PurrNet Cheetah"
description: Add online multiplayer with prediction and rollback to a Phaser game. Free, open source, with a ready-made package and starter game.
---

# Phaser

PurrNet Cheetah supports Phaser with its own package, [`@purrnet/phaser`](https://www.npmjs.com/package/@purrnet/phaser). You write the match in TypeScript, and Phaser draws it. Each object of the match gets a game object, and the package moves it every frame.

You need [Node.js](https://nodejs.org) 24 and Phaser 4 or newer.

## Start a new game

```sh
npm create purr my-game -- --renderer phaser
cd my-game
npm install
npm run dev
```

Open the address that `npm run dev` prints. A small 2D game is running, and its **Invite** button copies a link for a second player.

`src/runner.ts` is the match, `src/controls.ts` is the player's input, and `src/main.ts` draws it with Phaser.

## Add it to a Vite project

1. Install the packages:

```sh
npm install @purrnet/cheetah @purrnet/phaser phaser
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

Load the match in a scene's `create()`, and run it in `update()`. This draws the `Runner` of the starter game:

```ts
import Phaser from "phaser";
import { Simulation } from "@purrnet/phaser";
import { game } from "./game/game.js";   // written by the build
import { Runner } from "./runner.js";

class Level extends Phaser.Scene {
    private sim: Simulation | null = null;

    async create() {
        this.sim = null;
        const sim = await Simulation.load(game, { scene: this, pixelsPerUnit: 48, start: true });
        sim.models(Runner, (runner) => this.add.rectangle(0, 0, 38, 48, runner.isOwner ? 0xf2a33a : 0x6aa7e8));
        this.cameras.main.centerOn(0, -144);
        this.sim = sim;
    }

    update() {
        this.sim?.frame();   // nothing until the match has loaded
    }
}

new Phaser.Game({ scene: Level });
```

`sim.models` can return any game object with a position: a `Sprite`, a `Container`, a `Text`.

## Good to know

* **The match has the physics.** Leave Phaser's Arcade and Matter physics off for these game objects.
* **The match counts in units, with y up.** Phaser counts in pixels, with y down. For anything you place yourself, use `x * pixelsPerUnit, -y * pixelsPerUnit`.
* **Top-down games use x and y**, with no gravity. A match on x and z isn't supported in 2D.
* **To animate a game object**, put it in a `Container` and return the container. The package sets the position and rotation of what you return.
* **The match closes with its scene.** Start the scene again to load a new one.

## Use the rest of the docs

Pick **Three.js** as your engine at the top of a page. Simulated code, input, commands and multiplayer are the same with Phaser. Only the code that draws is different: use `@purrnet/phaser` where a page uses `@purrnet/three`.

The [package's README](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/phaser#readme) lists its API.

## Next

* [How Cheetah works](../how-it-works.md): ticks, prediction and rollback.
* [2D physics](../world/physics-2d/README.md): bodies that move the same on every machine.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): connect the players.
