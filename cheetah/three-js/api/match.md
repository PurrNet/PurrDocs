---
description: "API reference of Cheetah for the web. The match, what lives in it, and how it runs."
---

# Match, entities and settings

To learn how to use this, read [What every simulated object has](../../simulated-code/simulated-scripts/members.md), [Spawning objects](../../simulated-code/spawning.md) or [Match settings](../../multiplayer/settings.md).

## Match

`constant Match`

The match's clock, waits and match-wide events. Only in simulated code.

| Property | What it is |
|---|---|
| `deltaTime: f32` | Length of this tick in seconds, scaled by `Match.timeScale`. In physics touch handlers, length of the fixed step. |
| `fixedDeltaTime: f32` | Length of a tick in seconds, ignoring `Match.timeScale`. |
| `time: f32` | Seconds since the match started, scaled by `Match.timeScale`. |
| `fixedTime: f32` | Match time at the last fixed step, in seconds. |
| `unscaledDeltaTime: f32` | Unscaled length of this tick in seconds. |
| `unscaledTime: f32` | Unscaled seconds since the match started. |
| `timeScale: f32` | Speed of the match. 0 pauses, 1 is normal speed, and values between slow it down. |
| `tick: i32` | The current tick, counting from 0. |
| `dt: f32` | Length of a tick in seconds. |
| `t: f32` | Seconds since the match started. |

| Method | What it does |
|---|---|
| `send<E extends MatchEvent>(event: abstract new () => E, values?: EventValues<E>): void` | Sends `event` to the whole match, heard by static `@on(...)` methods. |
| `wait(seconds: f32): Promise<void>` | Waits `seconds` of match time, rounded to whole ticks. Use it in `async` simulated methods. |
| `nextTick(): Promise<void>` | Waits one tick. Use it in `async` simulated methods. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `finish(): void` | Ends the match for everyone, once this tick is over. Its result is what the [`@matchResult`](attributes.md#matchresult) static holds then. |
{% endversion %}

## Simulated

`class Simulated`

Base class for the match's entities. Its fields are match state: the same on every machine, rolled back and hashed. [`@simulate`](attributes.md#simulate), `@on(...)` and [`@command`](attributes.md#command) methods run in the match. [`@view`](attributes.md#view) methods and [`@local`](attributes.md#local) fields are only on this machine. The page gets its objects from `sim.entities(Runner)`, with fields as of the last frame.

| Property | What it is |
|---|---|
| `position: Vec3` | World position. Set it in simulated code (`this.position = ...`). The page reads the last frame's. |
| `rotation: Quat` | World rotation. Set it in simulated code. |
| `owner: PlayerID` | The player who owns it, or [`noPlayer`](attributes.md#noplayer). |
| `isOwner: boolean` | True if this machine's player owns it. |
| `alive: boolean` | False once it's destroyed. |

| Method | What it does |
|---|---|
| `static spawn<T extends Simulated>(values?: SpawnValues<T>): T` | Spawns one at the end of the tick with these fields. Only in simulated code. |
| `static findAll<T extends Simulated>(): T[]` | Every entity of this class. Only in simulated code. The page uses `sim.entities(Runner)`. |
| `send<E extends MatchEvent>(event: abstract new () => E, values?: EventValues<E>): void` | Sends it `event`. Its class's `@on(...)` methods run at the end of the tick. Only in simulated code. |
| `giveOwnership(player: PlayerID): void` | Makes `player` the owner, and of its children too. The code that gives it reads the new owner at once, and the rest of the match from the end of the tick. Only in simulated code. |
| `removeOwnership(): void` | Removes its owner at the end of the tick, and its children's with it. Only in simulated code. |
| `snap(): void` | Skips view smoothing for this tick, for teleports and respawns. Only in simulated code. |
| `destroy(): void` | Destroys it at the end of the tick. Only in simulated code. |

## Entity

`interface Entity`

An entity of the match, or a [`local`](attributes.md#local) one that only this machine has.

| Property | What it is |
|---|---|
| `parent: Entity \| null` | What it is attached to, or `null`. |
| `localPosition: import("./math.js").Vec3` | Where it is, seen from its parent. In the world if it has none. |
| `localRotation: import("./math.js").Quat` | How it is turned, seen from its parent. In the world if it has none. |
| `localScale: import("./math.js").Vec3` | How big it is, on top of the size of its parent. |
| `isOwner: boolean` | True if this machine's player owns it. |
| `local: boolean` | True if only this machine has it. Never sent, rolled back or hashed. |
| `alive: boolean` | False once it's destroyed. |

| Method | What it does |
|---|---|
| `setParent(parent: Entity \| null, worldPositionStays?: boolean): void` | Changes the parent at the end of the tick. Pass false to keep the local transform. |

## PlayerID

`type PlayerID = number & { readonly [playerBrand]: true }`

A player's number in the match, from 1. [`noPlayer`](attributes.md#noplayer) (0) means none.

{% version range=">=0.52.0" %}
## TrackedTransform

`interface TrackedTransform`

Where something that's tracked is and how it's turned: a headset, a hand, a controller. In an input it takes about a third of what a [`Vec3`](math.md#vec3) and a [`Quat`](math.md#quat) do to send, and while a player's input is late the others see it go on moving for a moment and then stay, instead of stopping dead or going back to its default. Its place is rounded to a tenth of a millimetre ([`@precision`](attributes.md#precision) for coarser) and its turn to about a hundredth of a degree.
{% endversion %}

## WorkerPriority

`type WorkerPriority = "normal" | "urgent" | "background"`

Which work gets a free thread first: `"urgent"` before `"normal"` before `"background"`. Work that already runs is never interrupted for it.

## Workers

`namespace Workers`

Starts a class's [`@worker`](attributes.md#worker) where a plain call isn't enough: with this call's own priority, and a task to cancel.

| Method | What it does |
|---|---|
| `start<A extends readonly unknown[], R>(worker: (...values: A) => Promise<R>, options: WorkerStartOptions, ...values: A): WorkerTask<R>` | Starts [`worker`](attributes.md#worker) with `values` and returns its task: `Workers.start(Terrain.buildHeights, { priority: "urgent" }, seed, 32)`. `{}` keeps the worker's own priority. The task is awaited like the plain call, and `task.cancel()` stops it. |

## WorkerStartOptions

`interface WorkerStartOptions`

What `@worker({ ... })` and `Workers.start(worker, { ... }, ...)` take.

| Property | What it is |
|---|---|
| `priority?: WorkerPriority` | Without it: the worker's own (`@worker({ priority })`), which is `"normal"` where it says none. |

## WorkerTask

`interface WorkerTask<R> extends PromiseLike<R>`

A worker's work that was started with [`Workers.start`](#workers): awaited like a Promise (`const heights = await task`), and stopped with `cancel()`.

| Method | What it does |
|---|---|
| `cancel(): void` | Stops the work: one that waits for a thread never starts, and one that runs stops soon. What awaits the task never goes on (it isn't rejected), and a `@view async` that awaits it is called again. Does nothing once the work is done or cancelled. |
| `setPriority(priority: WorkerPriority): void` | Changes the priority of work that still waits for a thread. Does nothing once it runs, is done or is cancelled. |

## View

```ts
View(show: () => void): void
View(options: ViewOptions, show: () => void): void
```

Runs page code from simulated code: `View(() => sound.play())`. It runs on each machine after the tick, as predicted. `View({ verified: true }, () => ...)` waits until the server confirms the tick. Values it reads, like `this.hp`, are copied at that line.

## ViewOptions

`interface ViewOptions`

Options for `View(() => ...)`.

| Property | What it is |
|---|---|
| `verified?: boolean` | Wait until the server confirms the tick. |

## Command

`interface Command<Values>`

One of the game's commands, sent with `sim.send(Mark, { at })`. It runs on every machine.

| Property | What it is |
|---|---|
| `kind: "command"` | Tells it from a component, a singleton and an event. |
| `name: string` | Its name in the game. |
| `game: Game` | The game it is part of. |
| `perEntity: boolean` | True if it runs on an entity, so `sim.send` needs one. |
| `texts?: Readonly<Record<string, string>>` | Defaults for text values left out of a send. |

## Component

`interface Component<Value>`

One of the game's components: `import { Runner } from "./game/game.js"`.

| Property | What it is |
|---|---|
| `kind: "component"` | Tells it from a singleton, a command and an event. |
| `name: string` | Its name in the game, with its package's (`Box3D.Body`). |
| `game: Game` | The game it is part of. |

## ComponentOf

```ts
type ComponentOf<V> = Component<V> | (abstract new (...args: never[]) => (Simulated | SharedComponent) & V) | DefinedEntity
```

What `entities`, `get` and a binding's `models` take: one of the module's components, a simulated class, a .purr component, or a defined entity.

## ComponentRows

`class ComponentRows<V>`

A batch of blended values. No entity array, models or per-row records.

{% version range=">=0.47.0" %}
| Constructor | What it function Object() { [native code] } |
|---|---|
| `new ComponentRows(packet: FramePacket, type: number, layout: SchemaType, shapes: readonly SchemaShape[], refresh: () => void)` | @internal |
{% endversion %}

{% version range="<0.47.0" %}
| Constructor | What it function Object() { [native code] } |
|---|---|
| `new ComponentRows(packet: FramePacket, type: number, layout: SchemaType, refresh: () => void)` | @internal |
{% endversion %}

| Property | What it is |
|---|---|
| `count: number` | How many rows there are. |

| Method | What it does |
|---|---|
| `copyTo(destination: Numbers, name: Name<V>): number` | Pack one scalar or vector per row into the start of destination. Returns the row count. |
| `read(visit: (rows: { count: number; field(name: Name<V>): (row: number, axis?: number) => number }) => void): void` | Resolve fields once per batch. A field reader takes a row and an optional zero-based vector axis. The readers never expose writable WASM memory and expire when the callback returns. |

## DefinedEntity

`interface DefinedEntity<D>`

An entity declared with `defineEntity({ ... })`.

| Method | What it does |
|---|---|
| `spawn(values?: EntitySpawnValues<D>): EntityInstance<D>` | Spawns one at the end of the tick. Only in simulated code. |
| `findAll(): EntityInstance<D>[]` | Every entity made from this. Only in simulated code. The page uses `sim.entities(Def)`. |

## EntityDefinition

`type EntityDefinition = Record<string, EntitySlot>`

The named components of an entity in `defineEntity({ ... })`.

## EntityHandle

`interface EntityHandle extends Entity`

An entity handle: a spawned [`defineEntity`](attributes.md#defineentity) instance, a joint or a [`Simulated`](#simulated) object.

It has everything [`Entity`](#entity) has, and:

| Property | What it is |
|---|---|
| `alive: boolean` | False once the entity is destroyed. Simulated code needs a typed reference. The page can use any handle. |

| Method | What it does |
|---|---|
| `snap(): void` | Skips view smoothing for this tick, for teleports and respawns. Only in simulated code. |

## EntityInstance

`type EntityInstance<D> = EntityHandle & { readonly [K in keyof D]: ResolvedSlot<D[K]>; }`

A live entity made from [`defineEntity`](attributes.md#defineentity). Simulated code gets one from `spawn`, the page from `sim.entities(Def)`.

## EntitySlot

`type EntitySlot = (abstract new (...args: never[]) => Simulated) | PhysicsComponent`

One component in `defineEntity({ ... })`: a [`Simulated`](#simulated) class or a built-in component.

## EntitySpawnValues

```ts
type EntitySpawnValues<D> = { readonly [K in keyof D]?: SlotOverride<D[K]>; } & { readonly position?: Vec3 | Vec2; readonly rotation?: Quat; readonly parent?: Simulated | Entity | null; readonly localPosition?: Vec3; readonly localRotation?: Quat; readonly localScale?: Vec3; readonly angle?: f32; readonly owner?: PlayerID; readonly inChunk?: Chunk; }
```

What `EntityDef.spawn(...)` takes: fields for each component, plus position, rotation and owner.

## EntityTarget

`type EntityTarget = Simulated | EntityHandle | PhysicsComponent`

Anything that names an entity in simulated code, for joints, a query's `ignore` and `inside(sensor)`.

{% version range=">=0.38.0" %}
## FieldOf

```ts
type FieldOf<V> = V extends Simulated ? OwnFields<V, Simulated> : V extends SharedComponent ? OwnFields<V, SharedComponent> : keyof V & string
```

The names `get` takes for one field of `V`: a component's fields, or a simulated class's own and those of the classes above it. Not its methods, nor what every object has ([`position`](attributes.md#position), `owner`), which are read from the object itself.
{% endversion %}

## FieldsOf

```ts
type FieldsOf<T> = { -readonly [K in keyof T as K extends keyof Simulated ? never : T[K] extends Function ? never : K]: T[K] }
```

A simulated class's own fields, without its methods.

## Game

`interface Game`

The built game: `import { game } from "./game/game.js"`.

| Property | What it is |
|---|---|
| `name: string` | The game's name. |
| `typesHash: string` | Identifies the build. game.js and the game program must match. |
| `runtime: string` | purr.js, which runs the game in the page. |
| `program: GameFile` | The game itself, as WebAssembly. |
| `pack: GameFile \| null` | The game's assets, or `null` for a game with none. |
| `flags: readonly string[]` | Names of flags enums, whose values are numbers. Other enums use their members' names. |

{% version range=">0.58.0" %}
## GameEvent

`interface GameEvent<Values>`

One of the game's events, heard with `sim.on(Hit, (hit, target) => ...)`.

| Property | What it is |
|---|---|
| `kind: "event"` | Tells it from a component, a singleton and a command. |
| `name: string` | Its name in the game. |
| `game: Game` | The game it is part of. |
{% endversion %}

## GameFile

`interface GameFile`

A file of the game's build.

| Property | What it is |
|---|---|
| `url: string` | Where the page downloads it from. |
| `size: number` | Its size in bytes. |

## PhysicsComponent

`interface PhysicsComponent<O>`

A built-in component, like `new Physics3D.Body(...)`, used in [`defineEntity`](attributes.md#defineentity).

## Rotation

`interface Rotation`

A quaternion. Reads as a Quat. Send anything with x, y, z and w.

| Property | What it is |
|---|---|
| `x: number` | The x of the quaternion, not an angle. |
| `y: number` | The y of the quaternion, not an angle. |
| `z: number` | The z of the quaternion, not an angle. |
| `w: number` | The w of the quaternion. |

{% version range=">0.58.0" %}
## SharedComponent

`class SharedComponent`

A component of the project's .purr files, like `Duel.Player`. The page gets its objects from `sim.entities(Duel.Player)`, with its fields as of the last frame. A command that takes the component is a method of it: `player.heal(20)`.

| Property | What it is |
|---|---|
| `entity: Entity` | The entity that has it: what `sim.on` gives as an event's target. |
| `alive: boolean` | False once its entity is destroyed. |
| `owner: PlayerID` | The player who owns its entity, or [`noPlayer`](attributes.md#noplayer). |
| `isOwner: boolean` | True if this machine's player owns its entity. |
| `position: Vec3` | Its entity's world position, as of the last frame. |
| `rotation: Quat` | Its entity's world rotation, as of the last frame. |
{% endversion %}

## SimulatedClass

```ts
type SimulatedClass<T> = (abstract new (...args: never[]) => T) & Pick<typeof Simulated, keyof typeof Simulated>
```

A class that extends Simulated.

## Singleton

`interface Singleton<Value>`

One of the game's singletons.

| Property | What it is |
|---|---|
| `kind: "singleton"` | Tells it from a component, a command and an event. |
| `name: string` | Its name in the game. |
| `game: Game` | The game it is part of. |

## SlotOverride

```ts
type SlotOverride<S> = S extends abstract new (...args: never[]) => infer T ? Partial<FieldsOf<T>> : S extends PhysicsComponent<infer O> ? O : Record<string, unknown>
```

The fields `spawn` can set on one component.

## SpawnValues

```ts
type SpawnValues<T> = Partial<FieldsOf<T>> & { readonly position?: Vec3; readonly rotation?: Quat; readonly parent?: Simulated | Entity | null; readonly localPosition?: Vec3; readonly localRotation?: Quat; readonly localScale?: Vec3; readonly owner?: PlayerID; readonly inChunk?: Chunk; }
```

What a simulated class's `spawn` takes: its fields, position, rotation and owner.
