---
description: "API reference of Cheetah for Godot C#. What each player is sent: hidden state, and chunks that load around players."
---

# Visibility and endless worlds

To learn how to use this, read [Hide information from players](../../multiplayer/hiding-state.md) or [Endless worlds](../../world/endless-worlds.md).

## Visibility

`struct Visibility`

Which players receive an entity. Set its `Group`, and use `Set<T>` and `Reset<T>` to limit single components further.

| Property | What it is |
|---|---|
| `VisibilityGroup Group` | The group of players who receive the entity. |

| Method | What it does |
|---|---|
| `static VisibilityGroup CreateGroup(Audience audience)` | Creates a group with these players. |
| `static void Set(VisibilityGroup group, Audience audience)` | Changes the players of a group, for everything that uses it. |
| `static void DestroyGroup(VisibilityGroup group)` | Destroys a group. Entities that still use it stay hidden. |
| `void Set<T>(Audience audience)` | Sends component or node T only to these players, among those who receive the entity. |
| `void Set<T>(VisibilityGroup group)` | Sends component or node T only to the players in a group. |
| `void Reset<T>()` | Makes component T visible again to everyone who receives the entity. |

## VisibilityGroup

`struct VisibilityGroup`

A group of players that entities and components can share. `Visibility.Set(group, audience)` changes who receives them all.

## Audience

`struct Audience`

A set of players who receive state. Use `All`, `None`, `Only(player)` or `From(players)`.

| Property | What it is |
|---|---|
| `static Audience All` | Every player. |
| `static Audience None` | No players. |

| Method | What it does |
|---|---|
| `static Audience Only(PlayerID player)` | Only this player. |
| `static Audience From(List<PlayerID> players)` | These players. |
| `void Add(PlayerID player)` | Adds a player. |
| `void Remove(PlayerID player)` | Removes a player. |
| `bool Contains(PlayerID player)` | Whether this audience includes the player. |

## Chunk

`struct Chunk`

A loaded chunk.

| Property | What it is |
|---|---|
| `Vector3I At` | Which chunk it is: its coordinate, counted in chunks. |
| `int Dimension` | The world it is in. Players see only the chunks of their own dimension. |
| `VisibilityGroup Group` | The players near it, as a group: what is spawned in the chunk is sent only to them. |
| `Audience Audience` | The players near it this tick. |
| `int Seen` | The last tick a player was near it. |
| `bool Unloading` | Whether it is about to unload. It stays if a player comes back in time. |
| `Vector3 Center` | The chunk's center in world space. |
| `string Key` | A stable key for saving this chunk, made from its coordinate and dimension. |

## Chunks

`static class Chunks`

An endless world, split into chunks that load near players. Each player gets only the chunks near them.

| Property | What it is |
|---|---|
| `float Size` | Side length of a chunk in meters. Default: 16. |
| `int Linger` | How many ticks a chunk with no viewer near it stays loaded. Default: 60. |

| Method | What it does |
|---|---|
| `Vector3I ChunkAt(Vector3 position, float size)` | The coordinate of the chunk that contains `position`. |
| `void Attach(Entity target, Chunk chunk)`<br>`void Attach(Node target, Chunk chunk)` | Sends `target` only to players who can see `chunk`. |

### Chunks.Loading

`struct Chunks.Loading`

Sent to a chunk on the tick it is created. Spawn its entities here with `inChunk: chunk`.

### Chunks.Unloading

`struct Chunks.Unloading`

Sent to a chunk after no viewer has been near it for [`Chunks.Linger`](#chunks) ticks.

## PurrChunkViewer

`class PurrChunkViewer : Node3D`

Loads the chunks around this node for a player, and sends them only those. Put it on the player's node.

| Property | What it is |
|---|---|
| `PlayerID Player` | The player it loads chunks for. Without one, it loads none. |
| `int Dimension` | The world the player is in. They get only the chunks of the same dimension. |
| `Vector3I Radius` | How many chunks away the player sees, on each axis. |
