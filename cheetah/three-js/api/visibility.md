---
description: "API reference of Cheetah for the web. What each player is sent: hidden state, and chunks that load around players."
---

# Visibility and endless worlds

To learn how to use this, read [Hide information from players](../../multiplayer/hiding-state.md) or [Endless worlds](../../world/endless-worlds.md).

## Visibility

`namespace Visibility`

Controls which players receive entities and components. The server never sends hidden state.

| Method | What it does |
|---|---|
| `createGroup(audience: Audience): VisibilityGroup` | Makes a group with these players. |
| `set(group: VisibilityGroup, audience: Audience): void` | Changes who is in a group, for everything that uses it. |
| `destroyGroup(group: VisibilityGroup): void` | Destroys a group. Anything still using it stays hidden. |
| `setGroup(target: EntityTarget, group: VisibilityGroup): void` | Sets an entity's group. Only its players receive the entity. |
| `setComponent(target: EntityTarget, component: SimulatedClass, audienceOrGroup: Audience \| VisibilityGroup): void` | Sends one component of `target` only to these players. |
| `resetComponent(target: EntityTarget, component: SimulatedClass): void` | Removes a component's own setting, so it follows the entity again. |

## VisibilityGroup

`class VisibilityGroup`

A group of players that entities can share, made with [`Visibility.createGroup`](#visibility).

| Property | What it is |
|---|---|
| `static none: VisibilityGroup` | No group. Use it as a field's starting value. |

## Audience

`class Audience`

A set of players who receive something.

| Property | What it is |
|---|---|
| `static all: Audience` | Every player in the match. |
| `static none: Audience` | No players. |

| Method | What it does |
|---|---|
| `static only(player: PlayerID): Audience` | An audience containing only `player`. |
| `static from(players: readonly PlayerID[]): Audience` | An audience containing every player in `players`. |
| `add(player: PlayerID): void` | Adds `player` to this writable audience. |
| `remove(player: PlayerID): void` | Removes `player` from this writable audience. |
| `contains(player: PlayerID): boolean` | Whether this audience includes `player`. |

## Chunk

`class Chunk`

A loaded chunk passed to `@on(Chunks.Loading)` and `@on(Chunks.Unloading)` handlers.

| Property | What it is |
|---|---|
| `at: Int3` | Which chunk it is: its coordinate, counted in chunks. |
| `dimension: i32` | The world it is in. Players see only the chunks of their own dimension. |
| `group: VisibilityGroup` | The players near it, as a group: what is spawned in the chunk is sent only to them. |
| `audience: Audience` | The players near it this tick. |
| `seen: i32` | The last tick a player was near it. |
| `unloading: boolean` | Whether it is about to unload. It stays if a player comes back in time. |
| `center: Vec3` | The chunk's center in the world. |
| `key: string` | A stable key for saving this chunk, made from its coordinate and dimension. |

## Chunks

`namespace Chunks`

An endless world, split into chunks that load near players. Each player gets only the chunks near them.

| Property | What it is |
|---|---|
| `size: f32` | Side length of each chunk in metres (runtime-mutable match setting; default 16). |
| `linger: i32` | Ticks a chunk lingers with no viewers before unloading (runtime-mutable; default 60). |

| Method | What it does |
|---|---|
| `chunkAt(position: Vec3, chunkSize: f32): Int3` | The chunk coordinates containing [`position`](attributes.md#position) for chunk size `chunkSize`. |
| `setViewer(target: EntityTarget, player: PlayerID, radius?: Int3, dimension?: i32): void` | Marks `target` as a chunk viewer for `player` with chunk `radius` (and optional `dimension`). |
| `removeViewer(target: EntityTarget): void` | Removes the chunk viewer from `target`. |
| `attach(target: EntityTarget, chunk: Chunk): void` | Scopes `target`'s network visibility to `chunk`'s audience. |

### Chunks.Loading

`class Chunks.Loading extends Chunk`

Sent to a chunk entity the tick it is created: fill it.

It has everything [`Chunk`](#chunk) has.

### Chunks.Unloading

`class Chunks.Unloading extends Chunk`

Sent to a chunk entity once nobody has been near it for [`Chunks.linger`](#chunks) ticks: save it.

It has everything [`Chunk`](#chunk) has.

## Int3

`class Int3`

Three integer coordinates (e.g. a chunk index or chunk viewer radius).

| Property | What it is |
|---|---|
| `static zero: Int3` | `(0, 0, 0)`. |
| `x: i32` | Its x. |
| `y: i32` | Its y. |
| `z: i32` | Its z. |
