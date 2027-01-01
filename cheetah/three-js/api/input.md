---
description: "API reference of Cheetah for the web. A player's keys, buttons, pointer and camera, as the match has them."
---

# Input and camera

To learn how to use this, read [Player input](../../world/input/README.md).

## Devices

`interface Devices`

The player's devices, read in an input's `sample`.

| Property | What it is |
|---|---|
| `camera: Camera` | The camera the page draws with, on this player's machine. |

## Input

`class Input`

A player's input. Its `sample(devices: Devices)` fills its fields from the player's devices each tick, on their machine, starting from what the page last set with `sim.setInput(controls)`. Leave `sample` out if the page sets every field. A method like `@simulate run(controls: Controls)` gets the input of the entity's owner.

## Button

`interface Button`

A button or key, as of this tick.

| Property | What it is |
|---|---|
| `pressed: boolean` | Held at any point since the last tick, so quick taps aren't missed. |
| `down: boolean` | Pressed this tick. |
| `up: boolean` | Released this tick. |

{% version range=">=0.59.0" %}
## ConsoleKey

`type ConsoleKey = (typeof KEYS)[number]`

A key that can open the dev console (`Simulation.load({ consoleKey })`), as `KeyboardEvent.code` names it.
{% endversion %}

## Camera

`interface Camera`

The camera the page draws the game with, as the player's own machine has it each tick (with `@purrnet/three`, the camera the scene was last drawn with). What `sample` works out with it is sent as the player's input, so every machine uses the owner's answer.

| Property | What it is |
|---|---|
| `position: import("./math.js").Vec3` | Where the camera is in the world, as a Three.js camera's world position. This and the members below read the camera every input carries ([`PlayerCamera`](#playercamera)), as this frame's: rounded to a tenth of a millimetre and 1/16777216 of a turn, so the input's fields set from them are what any machine's [`PlayerCamera.of`](#playercamera) agrees with. |
| `quaternion: import("./math.js").Quat` | The way it's turned in the world: it looks along its own -z, as a Three.js camera's world quaternion. |
| `fov: f32` | The vertical field of view in degrees, as a Three.js PerspectiveCamera's `fov`; 0 for an orthographic one. |
| `aspect: f32` | Width over height. |

| Method | What it does |
|---|---|
| `getWorldDirection(): import("./math.js").Vec3` | The way it looks in the world, a unit vector: its own -z, as Three.js's `camera.getWorldDirection(target)`, given rather than written into a target since a [`Vec3`](math.md#vec3) is a value. |
| `pointerRay(): Ray` | The ray from the camera through the pointer (the mouse, or the finger on a touchscreen). |
| `screenToWorld(screenPoint: import("./math.js").Vec2, depth: f32): import("./math.js").Vec3` | The place in the world at `screenPoint` (pixels from the bottom left, as `mouse.position`), `depth` along the camera's view from the camera. |

## PlayerCamera

`class PlayerCamera`

A player's camera, as their input says: every input carries the camera its player's page draws with, rounded to a tenth of a millimetre and 1/16777216 of a turn, so any machine knows what each player sees. Read it with `PlayerCamera.of(player)` in a [`@simulate`](attributes.md#simulate), [`@on`](attributes.md#on) or [`@command`](attributes.md#command) method's own body (not a method it calls); a remote player's is as late as their input.

| Property | What it is |
|---|---|
| `position: Vec3` | Where the camera is in the world. |
| `quaternion: Quat` | The way it's turned in the world: it looks along its own -z, as a Three.js camera. |
| `fov: f32` | The vertical field of view in degrees, as a Three.js PerspectiveCamera's `fov`; 0 for an orthographic one. |
| `aspect: f32` | Width over height. |
| `size: f32` | Half the height an orthographic camera sees, `(top - bottom) / 2 / zoom`; 0 for a perspective one. |

| Method | What it does |
|---|---|
| `static of(player: PlayerID): PlayerCamera` | `player`'s camera, from their input in the match: zeros before their page has drawn. |

## Ray

`interface Ray`

A ray in the world: where it starts and the way it goes (a unit vector).

| Method | What it does |
|---|---|
| `pointAtHeight(height: f32): import("./math.js").Vec3 \| null` | Where the ray meets the level plane `y = height`, or `null` where it never does: it points away from the plane, runs level with it, or the page hasn't said which camera it draws with yet (as Unity's `Plane.Raycast` gives false). Check it before using it: `const p = ray.pointAtHeight(0); if (p) this.aim = p;`. |

## Screen

`interface Screen`

The game's screen on the player's machine: the canvas, or the page's window.

| Property | What it is |
|---|---|
| `width: f32` | In pixels, as `mouse.position` counts them. |
