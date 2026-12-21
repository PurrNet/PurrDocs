---
description: Cut a large or endless world into chunks that load around each player, are filled by your code, and are sent only to the players near them.
---

# Endless worlds

An open world is far too big to keep in the match all at once, and most of it is nowhere near any player. `Chunks`
cuts an endless world into cubes of one size and keeps only the ones near a player.

It works with three ideas:

- **A viewer**, on a player's entity, keeps the chunks around it loaded for that player.
- **A chunk is made** when a viewer comes near it, and your code fills it: islands, trees, enemies.
- **A chunk goes** once nobody has been near it for a while, and your code empties it.

Each player is sent only the chunks near their own viewers, with what you put in them. That keeps the network traffic
down, and it also means players can't read what is happening far away from them.

## A first streamer

The example below makes a world of 16 metre chunks. Each player who joins gets an explorer entity that keeps the
chunks around it loaded, and every chunk on layer zero gets an island.

{% tabs %}
{% tab title="Unity / Godot C#" %}
Put one `WorldStreamer` in the scene. The plain `Spawn` below creates only the components you give it. An empty
`Explorer : SimulatedIdentity` and a `PurrChunkViewer` alone have no position, and load **zero** chunks, so add the
simulation's `Builtins.Transform`, even at the origin. With the radius below, the viewer loads 75 chunks (5 x 3 x 5),
and `Fill` puts islands in the 25 of them on layer zero.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
The explorer and the island are two small simulated classes:

```csharp
public class Island : SimulatedIdentity
{
    public string chunkKey;
}
```

```csharp
public class Explorer : SimulatedIdentity { }
```

And the streamer:

```csharp
public class WorldStreamer : SimulatedIdentity
{
    [On<Events.EarlySpawned>]
    void Configure()
    {
        Chunks.Size = 16f;     // a chunk's side, in metres
        Chunks.Linger = 60;    // ticks a chunk stays after everybody has left it
    }

    [On<Events.PlayerJoined>]
    static void Join(Events.PlayerJoined e)
    {
        // The player's entity: two chunks to each side, one up and down, kept loaded around it
        Spawn(new Explorer(),
            new PurrNet.Cheetah.Builtins.Transform { localPosition = new Unity.Mathematics.float3(0, 0, 0) },
            new PurrChunkViewer { player = e.player, radius = new Vector3Int(2, 1, 2) });
    }

    [On<Chunks.Loading>]
    void Fill(Chunk chunk)
    {
        if (chunk.At.y != 0) return;
        Spawn(new Island { chunkKey = chunk.Key }, inChunk: chunk);   // sent only to players near the chunk
    }

    [On<Chunks.Unloading>]
    void Empty(Chunk chunk)
    {
        foreach (var island in FindAll<Island>())
            if (island.chunkKey == chunk.Key)
                Destroy(island.gameObject);
    }
}
```

For a ship with a view of its own, see [Streaming around a player prefab](#streaming-around-a-player-prefab).
{% endtab %}
{% tab title="Godot" %}
The island is a small script that remembers its chunk:

{% code title="island.gd" %}
```gdscript
class_name Island
extends SimulatedIdentity

var chunk_key := ""
```
{% endcode %}

Make a scene `island.tscn` whose root `Node3D` has `island.gd`, and put a `Node3D` with the streamer below in your main
scene, with `island.tscn` as its **Island Scene**:

{% code title="world_streamer.gd" %}
```gdscript
class_name WorldStreamer
extends SimulatedIdentity

@export var island_scene: PackedScene
static var loaded := 0


func _ready() -> void:
	Simulated.on(early_spawned, _configure)
	Simulated.on(Chunks.loading, _fill)
	Simulated.on(Chunks.unloading, _empty)


func _configure() -> void:
	Chunks.size = 16.0     # a chunk's side, in metres
	Chunks.linger = 60     # ticks a chunk stays after everybody has left it


func _fill(chunk: Chunks.Chunk) -> void:
	if chunk.at.y != 0:
		return
	loaded += 1
	var island := island_scene.instantiate() as Island
	island.position = chunk.center
	island.chunk_key = chunk.key
	Chunks.attach(island, chunk)      # sent only to players near the chunk
	add_child(island)


func _empty(chunk: Chunks.Chunk) -> void:
	loaded -= 1
	for island in Simulated.find_all(Island):
		if island.chunk_key == chunk.key:
			island.queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
The explorer and the island are two small simulated classes:

{% code title="Island.cs" %}
```csharp
public partial class Island : SimulatedIdentity
{
    public string ChunkKey;
}
```
{% endcode %}

{% code title="Explorer.cs" %}
```csharp
public partial class Explorer : SimulatedIdentity { }
```
{% endcode %}

And the streamer:

{% code title="WorldStreamer.cs" %}
```csharp
public partial class WorldStreamer : SimulatedIdentity
{
    [On<Events.EarlySpawned>]
    void Configure()
    {
        Chunks.Size = 16f;     // a chunk's side, in metres
        Chunks.Linger = 60;    // ticks a chunk stays after everybody has left it
    }

    [On<Events.PlayerJoined>]
    static void Join(Events.PlayerJoined e)
    {
        // The player's entity: two chunks to each side, one up and down, kept loaded around it
        Spawn(new Explorer(),
            new PurrNet.Cheetah.Builtins.Transform { localPosition = Vector3.Zero },
            new PurrChunkViewer { Player = e.Player, Radius = new Vector3I(2, 1, 2) });
    }

    [On<Chunks.Loading>]
    void Fill(Chunk chunk)
    {
        if (chunk.At.Y != 0) return;
        Spawn(new Island { ChunkKey = chunk.Key }, inChunk: chunk);   // sent only to players near the chunk
    }

    [On<Chunks.Unloading>]
    void Empty(Chunk chunk)
    {
        foreach (var island in FindAll<Island>())
            if (island.ChunkKey == chunk.Key)
                Destroy(island.Entity);
    }
}
```
{% endcode %}

For a player node made from a scene, see [Streaming around a packed scene](#streaming-around-a-packed-scene).
{% endtab %}
{% tab title="Three.js" %}
The island remembers its chunk:

{% code title="island.ts" %}
```ts
import { Simulated } from "@purrnet/cheetah";

export class Island extends Simulated {
    chunkKey = "";
}
```
{% endcode %}

And the streamer:

{% code title="world-streamer.ts" %}
```ts
import { Chunk, Chunks, Events, on, Simulated } from "@purrnet/cheetah";
import { Explorer } from "./explorer.js";
import { Island } from "./island.js";

export class WorldStreamer extends Simulated {
    @on(Events.Started)
    static start() {
        Chunks.size = 16;      // a chunk's side, in metres
        Chunks.linger = 60;    // ticks a chunk stays after everybody has left it
    }

    @on(Events.PlayerJoined)
    static join(e: Events.PlayerJoined) {
        Explorer.spawn({ owner: e.player });
    }

    @on(Chunks.Loading)
    static fill(chunk: Chunk) {
        if (chunk.at.y !== 0) return;
        Island.spawn({ chunkKey: chunk.key, position: chunk.center, inChunk: chunk });   // sent only to players near the chunk
    }

    @on(Chunks.Unloading)
    static empty(chunk: Chunk) {
        for (const island of Island.findAll())
            if (island.chunkKey === chunk.key) island.destroy();
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
The player's own entity is the viewer, for its owner:

{% code title="explorer.gd" %}
```gdscript
class_name Explorer
extends SimulatedIdentity


func _ready() -> void:
	Simulated.on(early_spawned, _watch)


func _watch() -> void:
	# Two chunks to each side, one up and down, kept loaded around this node
	Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2))
```
{% endcode %}

Spawn `Explorer` as shown in [Spawning, owners and finding objects](../simulated-code/spawning.md), with its owner
given.

In the two functions a chunk calls, count with `static var`s or emit a signal, as `loaded` does above: the node's own
fields can't be changed beside a spawn there.
{% endtab %}
{% tab title="Three.js" %}
The player's own entity is the viewer, for its owner:

{% code title="explorer.ts" %}
```ts
import { Chunks, Events, Int3, on, Simulated } from "@purrnet/cheetah";

export class Explorer extends Simulated {
    @on(Events.EarlySpawned)
    watch() {
        // Two chunks to each side, one up and down, kept loaded around this entity
        Chunks.setViewer(this, this.owner, new Int3(2, 1, 2));
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

The `Fill` and `Empty` handlers are the heart of it: whatever you spawn into a chunk when it loads, you remove when it
unloads.

{% tabs %}
{% tab title="Unity" %}
## Streaming around a player prefab

Here the player is a ship made from a prefab, and islands come from a prefab too. The prefab supplies the transform, at
the position passed to `Instantiate`.

Keep one `WorldStreamer` in the scene. Keep its `Configure` and `Empty` methods from above, and replace `Join` and
`Fill` with the fields and methods below. Make two prefabs, and drag their root components into the matching fields on
the streamer:

1. Put `Ship` and `PurrChunkViewer` on the first prefab's root. Set **Radius** to (2, 0, 2) for one horizontal layer.
   Save the script below as `Ship.cs`.
2. Put `Island` on the second prefab's root. That class needs a `public string chunkKey;` field so `Empty` can find
   it.

```csharp
using PurrNet;
using PurrNet.Cheetah;

public class Ship : SimulatedIdentity
{
    public PlayerID player;

    [On<Events.EarlySpawned>]
    void Watch()
    {
        GetComponent<PurrChunkViewer>().player = player;
    }
}
```

Add the prefab references and the handlers to your streamer:

```csharp
// Inside WorldStreamer
public Ship shipPrefab;
public Island islandPrefab;

[On<Events.PlayerJoined>]
void Join(Events.PlayerJoined e)
{
    var ship = Instantiate(shipPrefab, Vector3.zero, Quaternion.identity);
    ship.player = e.player;
    ship.GiveOwnership(e.player);
}

[On<Chunks.Loading>]
void Fill(Chunk chunk)
{
    if (chunk.At.y != 0) return;
    string key = chunk.Key;
    var shore = chunk.Center;
    shore.y = 0f;
    var island = Instantiate(islandPrefab, shore, Quaternion.identity);
    island.chunkKey = key;
    Chunks.Attach(island, chunk);
}
```

A radius of zero on Y selects one layer. The spawn position's Y is set separately, to put the island on the water.

`GiveOwnership` chooses whose input drives the ship. `Watch` reads the player that `Join` set, and tells the viewer who
receives the nearby chunks.

### Keeping changes when a chunk unloads

To keep edits across unloads, store each island's changed fields in a simulated dictionary on the streamer, under
`island.chunkKey`, before destroying it. In `Fill`, look up `chunk.Key` before `Instantiate`, and assign the restored
values alongside `chunkKey` before attaching. To keep the match across launches of the game,
[save a checkpoint](../simulated-code/saved-data.md).

## Moving an animal between loaded chunks

`Chunks.Attach` gives the animal a `Visibility` component, which decides who is sent it. Moving its transform leaves
that group unchanged, so an animal walking into the next chunk would still only be sent to the players near the old
one. You need to move it to the new chunk's group yourself.

Keep the destination group's handle on the island you already spawn in each chunk. Add `public Vector3Int at;`,
`public int dimension;` and `public VisibilityGroup group;` to `Island`. In `Fill`, assign them from `chunk.At`,
`chunk.Dimension` and `chunk.Group` alongside `island.chunkKey`.

Give the animal its starting `chunkKey` and `dimension`, and attach it at spawn. When its proposed position crosses a
chunk boundary, call this helper from its simulated movement code. This version keeps the animal in place until the
destination island exists:

```csharp
// Inside the animal's SimulatedIdentity
void CrossTo(Vector3 next)
{
    if (!TryGetComponent(out Visibility vis)) return;
    var at = Chunks.ChunkAt(next, Chunks.Size);
    foreach (var island in FindAll<Island>())
    {
        if (island.dimension != dimension || island.at != at) continue;
        vis.group = island.group;
        chunkKey = island.chunkKey;
        transform.localPosition = next;
        return;
    }
}
```

Use world coordinates for `next` here, and keep the animal unparented. In `Empty`, destroy only the animals whose
**current** `chunkKey` matches the unloading chunk. Otherwise, unloading the old island can remove an animal that has
already crossed. For many islands, index the loaded groups by coordinate and dimension on load, and remove those
entries on unload.
{% endtab %}
{% tab title="Godot C#" %}
## Streaming around a packed scene

Use this streamer instead of the first one. Here the player and the islands are made from scenes. Save each class in
its own file. Make two scenes, with `Explorer` and `Island` on their `Node3D` roots, and assign both packed scenes on
the streamer.

The player scene supplies the transform. Set the position and the ownership before `AddSibling`, then add the viewer in
the player's own `EarlySpawned` handler, so it can read that owner:

{% code title="Explorer.cs" %}
```csharp
public partial class Explorer : SimulatedIdentity
{
    [On<Events.EarlySpawned>]
    void Watch()
    {
        AddComponent(new PurrChunkViewer { Player = OwnerId, Radius = new Vector3I(1, 0, 0) });
    }
}
```
{% endcode %}

Keep the chunk key on the island, so the streamer can remove it on unload:

{% code title="Island.cs" %}
```csharp
public partial class Island : SimulatedIdentity
{
    public string ChunkKey;
}
```
{% endcode %}

Call `Chunks.Attach` after adding the island to the scene. Attaching covers that one entity only. If a nested sign has
a simulated identity of its own, attach it to the chunk too: parenting alone can leave the sign visible to players who
can't see the island.

{% code title="WorldStreamer.cs" %}
```csharp
public partial class WorldStreamer : SimulatedIdentity
{
    [Export] public PackedScene ExplorerScene;
    [Export] public PackedScene IslandScene;

    [On<Events.EarlySpawned>]
    void Configure() => Chunks.Size = 16f;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var player = ExplorerScene.Instantiate<Explorer>();
        player.Position = Vector3.Zero;
        player.GiveOwnership(e.Player);
        AddSibling(player);
    }

    [On<Chunks.Loading>]
    void Fill(Chunk chunk)
    {
        var island = IslandScene.Instantiate<Island>();
        island.Position = chunk.Center;
        island.ChunkKey = chunk.Key;
        AddSibling(island);
        Chunks.Attach(island, chunk);
    }

    [On<Chunks.Unloading>]
    void Empty(Chunk chunk)
    {
        foreach (var island in FindAll<Island>())
            if (island.ChunkKey == chunk.Key)
                island.QueueFree();
    }
}
```
{% endcode %}

This loads the player's chunk and its two neighbours along X. To check a private component on a visible island, use
`island.TryGetComponent(out Secret secret)` in a native view on the guest. The listen host has every component. See the
native view example in [Hiding state from players](../multiplayer/hiding-state.md).
{% endtab %}
{% endtabs %}

## What a chunk has

Each chunk's grid coordinate is the floor of the world coordinate divided by the chunk size. With 16 m chunks, chunk
(0, 0, 0) covers `[0, 16)` on each axis and has its center at (8, 8, 8). At X = -0.1 m you are in column -1, and at
X = 16 m you are in column 1.

A viewer with a Y radius of zero follows whatever layer it is on. If you only fill layer 0, a player who dips to
Y = -0.01 m on uneven ground stops seeing it. Give the viewer a Y radius of 1 to keep layer 0 in range while crossing
between layers -1 and 0.

{% tabs %}
{% tab title="Unity" %}
| Member | What it is |
|---|---|
| `chunk.At` | Its place on the grid of chunks (`Vector3Int`) |
| `chunk.Center` | Its middle, in the world |
| `chunk.Dimension` | Its dimension |
| `chunk.Key` | Text that names it, to save and load it by |
| `chunk.Group`, `chunk.Audience` | Its visibility group, and the players near it this tick (see [Hiding state from players](../multiplayer/hiding-state.md)) |
| `chunk.Unloading` | Whether it is going |
| `Chunks.ChunkAt(position, Chunks.Size)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% tab title="Godot" %}
| Member | What it is |
|---|---|
| `chunk.at` | Its place on the grid of chunks (`Vector3i`) |
| `chunk.center` | Its middle, in the world |
| `chunk.dimension` | Its dimension |
| `chunk.key` | Text that names it, to save and load it by |
| `chunk.unloading` | Whether it is going |
| `Chunks.chunk_at(position, Chunks.size)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% tab title="Godot C#" %}
| Member | What it is |
|---|---|
| `chunk.At` | Its place on the grid of chunks (`Vector3I`) |
| `chunk.Center` | Its middle, in the world |
| `chunk.Dimension` | Its dimension |
| `chunk.Key` | Text that names it, to save and load it by |
| `chunk.Group`, `chunk.Audience` | Its visibility group, and the players near it this tick (see [Hiding state from players](../multiplayer/hiding-state.md)) |
| `chunk.Unloading` | Whether it is going |
| `Chunks.ChunkAt(position, Chunks.Size)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% tab title="Three.js" %}
| Member | What it is |
|---|---|
| `chunk.at` | Its place on the grid of chunks (`Int3`) |
| `chunk.center` | Its middle, in the world |
| `chunk.dimension` | Its dimension |
| `chunk.key` | Text that names it, to save and load it by |
| `chunk.group`, `chunk.audience` | Its visibility group, and the players near it this tick (see [Hiding state from players](../multiplayer/hiding-state.md)) |
| `chunk.unloading` | Whether it is going |
| `Chunks.chunkAt(position, Chunks.size)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% endtabs %}

## Rules

- **A viewer needs its player.** A viewer whose player isn't set keeps nothing loaded.
- **What you put in a chunk is yours to remove.** Putting something in a chunk decides who it is sent to; it doesn't
  destroy it when the chunk goes. Destroy it when the chunk unloads if it should leave the match too.
- **Dimensions are worlds apart.** A viewer only sees its own dimension's chunks. Change a viewer's dimension to move
  its player to another one: the old chunks go after the linger time, and the new ones are made and filled.
- **The server holds every loaded chunk**, and each player only the ones near them. That is why chunks don't work
  together with host migration (see
  [When the host leaves](../multiplayer/where-a-match-is-played/when-the-host-leaves.md)).
- **Count nearby chunks locally** for a debug display. If a streamer that every player can see changes a total
  whenever a distant player loads or unloads chunks, other players can't predict those changes, and their projection
  repairs (see [Hiding state from players](../multiplayer/hiding-state.md)) can rise even while they stand still.

{% tabs %}
{% tab title="Unity / Godot C#" %}
- `PurrChunkViewer` works on any entity with a position: a plain object, a body or a character controller. Its
  `dimension` moves it between dimensions.
- `Spawn(..., inChunk: chunk)` puts a new entity in a chunk, and `Chunks.Attach(entity, chunk)` puts one that already
  exists there.
- In a match that hides the world from players, commands run on the server alone, and the local and verified events
  and `View(...)` lambdas they cause reach each player who may see them.
{% endtab %}
{% tab title="Godot" %}
- `Chunks.set_viewer(node, player, radius, dimension)` makes a node a viewer, or changes it, and
  `Chunks.remove_viewer(node)` stops it. The dimension is `0` unless you give one, as in
  `Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2), dimension)`, and `chunk.dimension` says a chunk's.
- `Chunks.attach(node, chunk)` puts a node in a chunk: call it before `add_child` for a node you spawn.
{% endtab %}
{% tab title="Three.js" %}
- `Chunks.setViewer(entity, player, radius, dimension)` makes an entity a viewer, or changes it, and
  `Chunks.removeViewer(entity)` stops it.
- `spawn({ ..., inChunk: chunk })` puts a new entity in a chunk, and `Chunks.attach(entity, chunk)` puts one that
  already exists there.
{% endtab %}
{% endtabs %}

## Rooms, areas and levels

A match is one world: its scene, and whatever code spawns into it. What a game calls rooms or areas are parts of that
world, and an endless world of chunks is just one way to divide it. Pick the tool that matches what you want:

| You want | In the match |
|---|---|
| Rooms of a level, a house, an arena split into parts | Parts of the scene. Walls keep bodies apart, and collision layers keep one part's bodies from touching another's ([Layers](physics/layers.md)) |
| To know who is in which room | A trigger for each room, and what touches it ([Collisions and triggers](physics/touches.md)) |
| A room that players outside can't see into | A visibility group for what's inside ([Hiding state from players](../multiplayer/hiding-state.md)) |
| A big world, with only the parts near players | Chunks, as on this page |
| Separate worlds in one match (an instance per team) | Chunk dimensions: each team's viewers in a dimension of its own |
| Another level | A scene loaded by simulated code ([Restarting, the next level, and scenes side by side](scene-loads.md)) |

Dimensions decide who is sent what, not what collides. Keep dimensions apart in space too, or put them on different
collision layers.

A room on PurrNet's relay is something else: a whole match. One relay room is one match (see
[Where a match is played](../multiplayer/where-a-match-is-played.md)).

{% tabs %}
{% tab title="Godot" %}
A trigger is a `SimulatedArea3D` (or `SimulatedArea2D`), with `body_entered` and `body_exited`.
{% endtab %}
{% endtabs %}
