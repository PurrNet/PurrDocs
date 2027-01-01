---
title: "Rollback netcode for React Three Fiber: PurrNet Cheetah"
description: Add online multiplayer with prediction and rollback to a React Three Fiber game. Free, open source, with a ready-made package and starter game.
---

# React Three Fiber

PurrNet Cheetah supports React Three Fiber with its own package, [`@purrnet/r3f`](https://www.npmjs.com/package/@purrnet/r3f). You write the match in TypeScript, and React Three Fiber draws it. Each object of the match gets a component. The package moves it every frame without rendering React again.

You need [Node.js](https://nodejs.org) 24 and React Three Fiber 9 or newer. React Three Fiber 9 uses React 19.

## Start a new game

```sh
npm create purr my-game -- --renderer r3f
cd my-game
npm install
npm run dev
```

Open the address that `npm run dev` prints. A small 3D game is running, and its **Invite** button copies a link for a second player.

`src/runner.ts` is the match, `src/controls.ts` is the player's input, and `src/App.tsx` draws it with React Three Fiber.

## Add it to a Vite project

1. Install the packages:

```sh
npm install @purrnet/cheetah @purrnet/three @purrnet/r3f @react-three/fiber three react react-dom
npm install -D @purrnet/vite @vitejs/plugin-react
```

2. Add both plugins to `vite.config.ts`, beside any you already have:

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import purr from "@purrnet/vite";

export default defineConfig({ plugins: [react(), purr()] });
```

[Add Cheetah to a Vite project](install-options.md#add-cheetah-to-a-vite-project-you-have) says more about the plugin.

## Draw the match

Put `<Simulation>` inside `<Canvas>`, with one `<Entities>` for each class you show. This draws the `Runner` of the starter game:

```tsx
import { Canvas } from "@react-three/fiber";
import { Entities, Simulation, useMatch } from "@purrnet/r3f";
import { game } from "./game/game.js";   // written by the build
import { Runner } from "./runner.js";

function Hud() {
    const playing = useMatch((sim) => sim.entities(Runner).length);
    return <div>{playing ?? 0} playing</div>;
}

export function App() {
    return (
        <>
            <Canvas camera={{ position: [0, 9, 9] }}>
                <hemisphereLight args={["#ffffff", "#334455", 3]} />
                <Simulation game={game} start>
                    <Entities of={Runner}>
                        {(runner) => (
                            <mesh>
                                <capsuleGeometry args={[0.4, 0.6]} />
                                <meshStandardMaterial color={runner.isOwner ? "#f2a33a" : "#6aa7e8"} />
                            </mesh>
                        )}
                    </Entities>
                </Simulation>
            </Canvas>
            <Hud />
        </>
    );
}
```

`useMatch` reads the match after every frame, and renders the component again only when the value changes. `useSimulation()` gives you the simulation itself, to send commands. Both also work outside `<Canvas>`.

## Good to know

* **To animate a model**, use `useFrame` with a ref, as in any React Three Fiber game.
* **Return a number or a string from `useMatch`**, or an array of them. A new object each time renders every frame.
* **For thousands of objects**, skip React: call `sim.instances(Class, geometry, material)` on the simulation from `useSimulation()`.
* **Don't set `frameloop="demand"`.** The match needs every frame.

## Use the rest of the docs

Pick **Three.js** as your engine at the top of a page. Simulated code, input, commands and multiplayer are the same with React Three Fiber. Only the code that draws is different: use `<Simulation>` and `<Entities>` where a page uses `Simulation.load` and `sim.models`.

The [package's README](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/r3f#readme) lists its API.

## Next

* [How Cheetah works](../how-it-works.md): ticks, prediction and rollback.
* [Physics](../world/physics/README.md): bodies that move the same on every machine.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): connect the players.
