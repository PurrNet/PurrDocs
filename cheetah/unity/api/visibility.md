---
description: "API reference of Cheetah for Unity. What each player is sent: hidden state, and chunks that load around players."
---

# Visibility and endless worlds

To learn how to use this, read [Hide information from players](../../multiplayer/hiding-state.md) or [Endless worlds](../../world/endless-worlds.md).

## Visibility

`struct Visibility`

Controls which players can see an entity. A scene root's group limits every entity in that scene.

| Property | What it is |
|---|---|
| `VisibilityGroup group` | The group of players who can see the entity. |

| Method | What it does |
|---|---|
| `static VisibilityGroup CreateGroup(Audience audience)` | Creates an audience that several entities can share. Match code only. |
| `static void Set(VisibilityGroup group, Audience audience)` | Changes the audience of every entity in the group. |
| `static void DestroyGroup(VisibilityGroup group)` | Deletes the group. Entities that still use it stay hidden. |
| `void Set<T>(Audience audience)` | Limits who receives component T, within who can see the entity and its scene. |
| `void Set<T>(VisibilityGroup group)` | Limits component T to a group's audience, within who can see the entity and its scene. |
| `void Reset<T>()` | Removes the limit on component T, so everyone who can see the entity receives it. |

## VisibilityGroup

`struct VisibilityGroup`

An audience that several entities share. `Visibility.Set(group, audience)` changes it for all of them.

## Audience

`struct Audience`

A set of players who can receive state: `All`, `None`, `Only(player)` or `From(players)`.

| Property | What it is |
|---|---|
| `static Audience All` | Every player. |
| `static Audience None` | No player. |

| Method | What it does |
|---|---|
| `static Audience Only(PlayerID player)` | An audience with only this player. |
| `static Audience From(List<PlayerID> players)` | An audience with these players. |
| `void Add(PlayerID player)` | Adds a player to this audience. |
| `void Remove(PlayerID player)` | Removes a player from this audience. |
| `bool Contains(PlayerID player)` | Whether this audience includes the player. |

## Chunk

`struct Chunk`

A loaded chunk.

| Property | What it is |
|---|---|
| `Vector3Int At` | Which chunk it is: its coordinate, counted in chunks. |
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
| `Vector3Int ChunkAt(Vector3 position, float size)` | The coordinate of the chunk that contains `position`. |
| `void Attach(Entity target, Chunk chunk)`<br>`void Attach(SimulatedIdentity target, Chunk chunk)` | Sends `target` only to players who can see `chunk`. |

### Chunks.Loading

`struct Chunks.Loading`

Sent to a chunk on the tick it is created. Spawn its entities here with `inChunk: chunk`.

### Chunks.Unloading

`struct Chunks.Unloading`

Sent to a chunk after no viewer has been near it for [`Chunks.Linger`](#chunks) ticks.

## PurrChunkViewer

`class PurrChunkViewer : MonoBehaviour`

Loads the chunks around this object for a player, and sends them only those. Put it on the player's object.

| Property | What it is |
|---|---|
| `PlayerID player` | The player it loads chunks for. Without one, it loads none. |
| `int dimension` | The world the player is in. They get only the chunks of the same dimension. |
| `Vector3Int radius` | How many chunks away the player sees, on each axis. |

## Shards

`static class Shards`

What a sharded game can ask about the border between shards.

| Property | What it is |
|---|---|
| `int delay` | How many ticks the code running now waited to cross a border between shards. 0 if it didn't. |
| `bool on` | Whether the game is sharded. |

| Method | What it does |
|---|---|
| `bool Owns(Entity entity)` | Whether this shard owns the entity now, so code here can change it without waiting. Always true if the match isn't sharded. |
| `void Together(Entity a, Entity b)` | For libraries: keeps two entities that affect each other on the same shard until `Shards.Apart(a, b)` is called as many times. Does nothing in a game that isn't sharded. |
| `void Spans(Entity entity, float3 center, float3 size)`<br>Also takes `double3`, `float2`, `double2` | For libraries: says which box the entity covers this tick, so every shard near it gets a copy. Call it each tick. Does nothing in a game that isn't sharded; check `Shards.on` before you compute the box. |
| `void Apart(Entity a, Entity b)` | For libraries: undoes one `Shards.Together(a, b)`. Does nothing in a game that isn't sharded. |
| `int Of(Entity entity)` | The number of the shard that owns the entity, from 0, or -1 if this machine doesn't follow it. Use it in views and local handlers. Always 0 in a game that isn't sharded. |
