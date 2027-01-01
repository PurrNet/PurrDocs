---
title: "Rollback netcode for Babylon.js: PurrNet Cheetah"
description: Add online multiplayer with prediction and rollback to a Babylon.js game. Free, open source, with a ready-made package and starter game.
---

# Babylon.js

PurrNet Cheetah supports Babylon.js with its own package, [`@purrnet/babylon`](https://www.npmjs.com/package/@purrnet/babylon). You write the match in TypeScript, and Babylon.js draws it. Each object of the match gets a mesh, and the package moves it every frame.

You need [Node.js](https://nodejs.org) 24 and Babylon.js 9 or newer.

## Start a new game

```sh
npm create purr my-game -- --renderer babylon
cd my-game
npm install
npm run dev
```

Open the address that `npm run dev` prints. A small 3D game is running, and its **Invite** button copies a link for a second player.

`src/runner.ts` is the match, `src/controls.ts` is the player's input, and `src/main.ts` draws it with Babylon.js.

## Add it to a Vite project

1. Install the packages:

```sh
npm install @purrnet/cheetah @purrnet/babylon @babylonjs/core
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

This draws the `Runner` of the starter game on a `<canvas id="game">`:

```ts
import { Engine, FreeCamera, HemisphericLight, MeshBuilder, Scene, Vector3 } from "@babylonjs/core";
import { Simulation } from "@purrnet/babylon";
import { game } from "./game/game.js";   // written by the build
import { Runner } from "./runner.js";

const engine = new Engine(document.querySelector<HTMLCanvasElement>("#game")!, true);
const scene = new Scene(engine);
scene.useRightHandedSystem = true;   // before you make anything in the scene
new FreeCamera("camera", new Vector3(0, 9, 9), scene).setTarget(Vector3.Zero());
new HemisphericLight("light", Vector3.Up(), scene);

const sim = await Simulation.load(game, { scene, start: true });
sim.models(Runner, () => MeshBuilder.CreateCapsule("runner", { radius: 0.4, height: 1.4 }, scene));

engine.runRenderLoop(() => {
    sim.frame();
    scene.render();
});
```

`sim.models` can return any `TransformNode`: a mesh, an instance or the root of a loaded model.

## Good to know

* **The scene must be right-handed**, as the match is. `Simulation.load` refuses one that isn't.
* **The match has the physics.** Don't give these meshes a Babylon.js physics body.
* **To animate a mesh**, parent it to a `TransformNode` and return that node. The package sets the position and rotation of what you return.
* **For hundreds that look the same**, `sim.instances(Class, mesh)` draws them in one draw call.
* **Car wheels aren't placed for you yet.** Move their meshes in a `@view` method.
* **For a smaller build**, import each part of Babylon.js from its own file, as the starter game does.

## Use the rest of the docs

Pick **Three.js** as your engine at the top of a page. Simulated code, input, commands and multiplayer are the same with Babylon.js. Only the code that draws is different: use `@purrnet/babylon` where a page uses `@purrnet/three`.

The [package's README](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/babylon#readme) lists its API.

## Next

* [How Cheetah works](../how-it-works.md): ticks, prediction and rollback.
* [Physics](../world/physics/README.md): bodies that move the same on every machine.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): connect the players.
