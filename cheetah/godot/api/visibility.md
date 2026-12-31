---
description: "API reference of Cheetah for Godot. What each player is sent: hidden state, and chunks that load around players."
---

# Visibility and endless worlds

To learn how to use this, read [Hide information from players](../../multiplayer/hiding-state.md) or [Endless worlds](../../world/endless-worlds.md).

## Visibility

`class Visibility extends RefCounted`

Controls which players receive entities and components. Hidden state is never sent to other players. Simulated code only.

| Method | What it does |
|---|---|
| `static create_group(audience: Audience) -> VisibilityGroup` | Creates a visibility group with these players. Entities and components can share it. |
| `static update_group(group: VisibilityGroup, audience: Audience) -> void` | Changes the players of a group, for everything that uses it. |
| `static destroy_group(group: VisibilityGroup) -> void` | Destroys a group. Entities that still use it stay hidden. |
| `static set_group(target: Node, group: VisibilityGroup) -> void` | Sends an entity only to the players in a group. |
| `static set_component(target: Node, component_class: Variant, audience_or_group: Variant) -> void` | Sends one component of an entity only to an [`Audience`](#audience) or [`VisibilityGroup`](#visibilitygroup). Example: `Visibility.set_component(self, SecretVault, Audience.only(owner_id))` |
| `static reset_component(target: Node, component_class: Variant) -> void` | Makes a component visible to everyone who receives its entity again. |

## VisibilityGroup

`class VisibilityGroup extends RefCounted`

A group of players made by [`Visibility.create_group`](#visibility). Change it with [`Visibility.update_group`](#visibility) to update everything that uses it.

## Audience

`class Audience extends RefCounted`

A set of players who receive simulated state. Use it with [`Visibility`](#visibility) to hide entities or components from everyone else.

| Property | What it is |
|---|---|
| `static all: Audience` | Every player in the match. |
| `static none: Audience` | No players. |

| Method | What it does |
|---|---|
| `static only(player: int) -> Audience` | An audience containing only this player. |
| `static from(players: Array[int]) -> Audience` | An audience containing every player in the list. |
| `add(player: int) -> void` | Adds a player to this writable audience. |
| `remove(player: int) -> void` | Removes a player from this writable audience. |
| `contains(player: int) -> bool` | Whether this audience includes the given player. |

## Chunks

`class Chunks extends Object`

Endless worlds, streamed in chunks around each player.

```gdscript
Chunks.size = 16.0
Chunks.linger = 60
Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2))
#@on(Chunks.loading)      # above `func _fill(chunk: Vector3i)`
#@on(Chunks.unloading)    # above `func _save(chunk: Vector3i)`
```

| Property | What it is |
|---|---|
| `static size: float = 16.0` | Side length of a chunk in meters. |
| `static linger: int = 60` | How many ticks a chunk with no viewer near it stays loaded. |
| `static loading: Signal` | Emitted for a chunk on the tick it is created. Handle it with `#@on(Chunks.loading)`, and fill the chunk there. |
| `static unloading: Signal` | Emitted for a chunk after no viewer has been near it for `Chunks.linger` ticks. Save it there. |

| Method | What it does |
|---|---|
| `static chunk_at(pos: Vector3, chunk_size: float) -> Vector3i` | The coordinate of the chunk that contains a position. |
| `static set_viewer(target: Node, player: int, radius: Vector3i = Vector3i(2, 1, 2), dimension: int = 0) -> void` | Loads the chunks around `target`, `radius` chunks each way, and sends them to `player`. Simulated code only. |
| `static remove_viewer(target: Node) -> void` | Stops `target` from loading chunks. Simulated code only. |
| `static attach(target: Node, chunk: Chunk) -> void` | Sends `target` only to players who can see `chunk`. Simulated code only. |

### Chunks.Chunk

`class Chunks.Chunk extends RefCounted`

A loaded chunk.

| Property | What it is |
|---|---|
| `at: Vector3i = Vector3i.ZERO` | Which chunk it is: its coordinate, counted in chunks. |
| `dimension: int = 0` | The world it is in. Players see only the chunks of their own dimension. |
| `seen: int = 0` | The last tick a player was near it. |
| `unloading: bool = false` | Whether it is about to unload. It stays if a player comes back in time. |
| `center: Vector3 = Vector3.ZERO` | The chunk's center in world space. |
| `key: String = ""` | A stable key for saving this chunk, made from its coordinate and dimension. |
