---
description: Start a Cheetah web game with npm create purr, or add Cheetah to a Vite project you already have.
---

# Installation

Cheetah for the web is a set of npm packages and a Vite plugin. The plugin builds your simulated TypeScript into the game each time you save. You can start a new project with everything set up, or add Cheetah to a Vite project you already have.

## What you need

[Node.js](https://nodejs.org) 24.

## A new project

```
npm create purr my-game
cd my-game
npm install
npm run dev
```

That makes a Vite project with Three.js and a small game in it, and plays it: open the address `npm run dev` prints (`http://localhost:5173`).

Keep `npm run dev` running while you work. It builds the game each time you save, and shows a mistake over the page, at its line.

## A Vite project you have

Install the packages:

```
npm install @purrnet/cheetah @purrnet/three three
npm install -D @purrnet/vite
```

Then add the plugin to `vite.config.ts`, beside any plugins you already have:

```ts
import { defineConfig } from "vite";
import purr from "@purrnet/vite";

export default defineConfig({ plugins: [purr()] });
```

The plugin builds the game when the dev server starts, on each save, and before `vite build`. The [settings](../multiplayer/settings.md) of your game, such as its tick rate, are options of `purr()` here.

## The purr download

`purr` is the program that builds your game. Each version of the packages fits one version of `purr`, so the plugin fetches its own (about 70 MB) the first time a build needs it. A build that asks for it while it is still downloading waits for it.

Each version is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`), so projects on different versions don't get in each other's way.

## Using a purr of your own

A `purr` you built yourself, or a cache of your own on a build server, is named with `purr({ purr: "<path to bin/purr>" })` in `vite.config.ts`, or with the `PURR_COMMAND` environment variable. It must match the packages' version.

`PURR_TOOLCHAINS` names the folder the plugin keeps its downloads in.

## What the build writes

The build writes `src/game`: the game's module and its types, `game.js` and `game.d.ts`. Your page imports the game from there. The folder is kept out of git, changes with your game, and an edit there doesn't last.

On a fresh checkout, run `npm run dev` or `vite build` once before `tsc`, so the types are there.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, a page that draws them, and a second player.
* [Upgrading](../getting-started/upgrading.md): moving to a new version, or from PurrNet Simulation.
