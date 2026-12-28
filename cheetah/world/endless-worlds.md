---
description: Cut a large or endless world into chunks that load around each player and are filled by your code.
---

# Endless worlds

You can make a world too big to load all at once. `Chunks` cuts it into cubes of one size and keeps only the ones near a player.

* A **viewer** on a player's entity keeps the chunks around it loaded for that player.
* When a chunk **loads**, your code fills it: islands, trees, enemies.
* When nobody has been near it for a while, the chunk **unloads**, and your code empties it.

Each player is sent only the chunks near them. That keeps the network traffic down, and players can't read what is happening far away.

## Load islands around each player

This world has 16 metre chunks. Each player who joins gets an explorer that keeps the chunks around it loaded. Every chunk on layer zero gets an island.

{% tabs %}
{% tab title="Unity" %}
The explorer and the island are two small simulated classes (classes that are part of the match):

```csharp
public class Island : SimulatedIdentity
{
    public string chunkKey;
}
```

```csharp
public class Explorer : SimulatedIdentity { }
```

Put one `WorldStreamer` in the scene:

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
        if (e.rejoined) return;   // they came back, and their explorer is still there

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

The viewer loads 75 chunks (5 x 3 x 5). `Fill` puts islands in the 25 of them on layer zero.

To use prefabs for the player and the islands, see [Use prefabs](#use-prefabs).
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

1. Make a scene `island.tscn` whose root `Node3D` has `island.gd`.
2. Put a `Node3D` with the streamer below in your main scene.
3. Set its **Island Scene** to `island.tscn`.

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

The explorer is the viewer, for the player who owns it:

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

Spawn an `Explorer` for each player and give it its owner, as [Spawning objects](../simulated-code/spawning.md) shows.
{% endtab %}
{% tab title="Godot C#" %}
The explorer and the island are two small simulated classes (classes that are part of the match):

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

Put one `WorldStreamer` in the scene:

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
        if (e.Rejoined) return;   // they came back, and their explorer is still there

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

The viewer loads 75 chunks (5 x 3 x 5). `Fill` puts islands in the 25 of them on layer zero.

To use scenes for the player and the islands, see [Use packed scenes](#use-packed-scenes).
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

The explorer is the viewer, for the player who owns it:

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
        for (const theirs of Explorer.findAll())
            if (theirs.owner === e.player) return;   // they came back, and still have it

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
{% tab title="Unreal" %}
{% code title="WorldStreamer.h" %}
```cpp
UCLASS()
class AIslet : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FMatchChunk Chunk;
};

UCLASS()
class AExplorer : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrChunkViewerComponent> Viewer;

	AExplorer()
	{
		Viewer = CreateDefaultSubobject<UPurrChunkViewerComponent>(TEXT("Viewer"));   // #include "PurrChunkViewer.h"
		Viewer->Radius = FIntVector(2, 2, 1);                    // two chunks to each side, one up and down
	}
};

UCLASS()
class AWorldStreamer : public ASimulatedActor
{
	GENERATED_BODY()
public:
	ON(EarlySpawned) void Configure()
	{
		Chunks::SetSize(1600);                                   // a chunk's side, in centimeters
		Chunks::SetLinger(60);                                   // ticks a chunk stays after everybody has left it
	}

	ON(PlayerJoined) void Join(FPlayerID Player)
	{
		for (AExplorer* Theirs : Match::FindAll<AExplorer>())
		{
			if (Theirs->OwnerId == Player) return;               // they came back, and still have it
		}

		AExplorer* One = Match::Spawn<AExplorer>(FVector::ZeroVector);
		One->GiveOwnership(Player);                              // whose chunks its viewer keeps
	}

	ON(ChunkLoading) void Fill(const FChunkLoading& Loading)
	{
		if (Loading.Chunk.At.Z != 0) return;
		AIslet* Islet = Match::Spawn<AIslet>(Loading.Chunk.Center());
		Islet->Chunk = Loading.Chunk;
		Chunks::Attach(Islet, Loading.Chunk);                    // sent only to players near the chunk
	}

	ON(ChunkUnloading) void Empty(const FChunkUnloading& Unloading)
	{
		for (AIslet* Islet : Match::FindAll<AIslet>())
		{
			if (Islet->Chunk.Key() == Unloading.Chunk.Key()) Islet->Destroy();
		}
	}
};
```
{% endcode %}

Put one `WorldStreamer` in the level. You can also add a **Purr Chunk Viewer** in a Blueprint, and set its **Radius** and **Dimension** in its Details. It keeps chunks for the player who owns its Actor.

In a graph, the events are **Match Event Chunk Loading** and **Chunk Unloading**.
{% endtab %}
{% endtabs %}

Whatever you spawn into a chunk when it loads, remove when it unloads. Putting something in a chunk only decides who it is sent to. It isn't destroyed when the chunk goes.

{% tabs %}
{% tab title="Unity" %}
## Use prefabs

Here the player is a ship made from a prefab, and the islands come from a prefab too.

1. Save this script as `Ship.cs`:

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

2. Make the ship's prefab. Put `Ship` and `PurrChunkViewer` on its root. Set the viewer's **Radius** to (2, 0, 2) for one horizontal layer.
3. Make the island's prefab, with `Island` on its root. It needs the `public string chunkKey;` field, so `Empty` can find it.
4. In `WorldStreamer`, keep `Configure` and `Empty` from above. Replace `Join` and `Fill` with these fields and methods:

```csharp
// Inside WorldStreamer
public Ship shipPrefab;
public Island islandPrefab;

[On<Events.PlayerJoined>]
void Join(Events.PlayerJoined e)
{
    foreach (var theirs in FindAll<Ship>())
        if (theirs.player == e.player) return;   // they came back, and still have it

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

5. Drag the two prefabs' root components into the matching fields on the streamer.

`GiveOwnership` makes the player the ship's *owner*: their input moves it. `Watch` tells the viewer which player receives the nearby chunks.

`Fill` sets the island's Y itself, to put it on the water. The radius of zero on Y only selects one layer of chunks.

## Keep changes when a chunk unloads

1. In `Empty`, before you destroy an island, store its changed fields in a simulated dictionary on the streamer, under `island.chunkKey`.
2. In `Fill`, look up `chunk.Key` before `Instantiate`.
3. Assign the restored values alongside `chunkKey`, before attaching.

To keep the match across launches of the game, [save a checkpoint](../simulated-code/saved-data.md).

## Move an animal between chunks

`Chunks.Attach` decides who is sent the animal. If the animal walks into the next chunk, it is still only sent to the players near the old one. You move it to the new chunk's group yourself.

1. Add `public Vector3Int at;`, `public int dimension;` and `public VisibilityGroup group;` to `Island`.
2. In `Fill`, set them from `chunk.At`, `chunk.Dimension` and `chunk.Group`, alongside `island.chunkKey`.
3. Give the animal its starting `chunkKey` and `dimension`, and attach it at spawn.
4. When its next position crosses a chunk boundary, call this helper from its simulated movement code:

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

5. In `Empty`, destroy only the animals whose **current** `chunkKey` matches the unloading chunk. Otherwise, unloading the old island can remove an animal that has already crossed.

The animal stays in place until the destination island exists. Use world coordinates for `next`, and keep the animal unparented.

For many islands, index the loaded groups by coordinate and dimension on load, and remove those entries on unload.
{% endtab %}
{% tab title="Godot C#" %}
## Use packed scenes

Here the player and the islands are made from scenes. Use these classes instead of the first ones, each in its own file.

1. The explorer adds its viewer in its own `EarlySpawned` handler, so it can read its *owner*, the player whose input moves it:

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

2. The island keeps the chunk's key, so the streamer can remove it on unload:

{% code title="Island.cs" %}
```csharp
public partial class Island : SimulatedIdentity
{
    public string ChunkKey;
}
```
{% endcode %}

3. The streamer sets the position and the ownership before `AddSibling`. It calls `Chunks.Attach` after adding the island to the scene:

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
        foreach (var theirs in FindAll<Explorer>())
            if (theirs.OwnerId == e.Player) return;   // they came back, and still have it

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

4. Make two scenes, with `Explorer` and `Island` on their `Node3D` roots. Assign both on the streamer.

This loads the player's chunk and its two neighbours along X.

Attaching covers that one entity only. If a nested sign has a simulated identity of its own, attach it to the chunk too. With parenting alone, players who can't see the island can still see the sign.
{% endtab %}
{% endtabs %}

## Read a chunk

{% tabs %}
{% tab title="Unity" %}
| Member | What it is |
|---|---|
| `chunk.At` | Its place on the grid of chunks (`Vector3Int`) |
| `chunk.Center` | Its middle, in the world |
| `chunk.Dimension` | Its dimension |
| `chunk.Key` | Text that names it, to save and load it by |
| `chunk.Group`, `chunk.Audience` | Its visibility group, and the players near it this tick (see [Hide information from players](../multiplayer/hiding-state.md)) |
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
| `chunk.Group`, `chunk.Audience` | Its visibility group, and the players near it this tick (see [Hide information from players](../multiplayer/hiding-state.md)) |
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
| `chunk.group`, `chunk.audience` | Its visibility group, and the players near it this tick (see [Hide information from players](../multiplayer/hiding-state.md)) |
| `chunk.unloading` | Whether it is going |
| `Chunks.chunkAt(position, Chunks.size)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% tab title="Unreal" %}
| Member | What it is |
|---|---|
| `Chunk.At` | Its place on the grid of chunks (`FIntVector`) |
| `Chunk.Center()` | Its middle, in the world |
| `Chunk.Dimension` | Its dimension |
| `Chunk.Key()` | Text that names it, to save and load it by |
| `Chunk.Group`, `Chunk.Audience` | Its visibility group, and the players near it this tick (see [Hide information from players](../multiplayer/hiding-state.md)) |
| `Chunks::ChunkAt(Location)` | The place on the grid of the chunk a point is in |
{% endtab %}
{% endtabs %}

A chunk's place is the world position divided by the chunk size, rounded down. With 16 m chunks, chunk (0, 0, 0) covers `[0, 16)` on each axis and has its center at (8, 8, 8). At X = -0.1 m you are in column -1, and at X = 16 m in column 1.

## Change who is a viewer, and what is in a chunk

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **`PurrChunkViewer`** works on any entity with a position: a plain object, a body or a character controller. Its `dimension` moves it between dimensions.
* **`Spawn(..., inChunk: chunk)`** puts a new entity in a chunk.
* **`Chunks.Attach(entity, chunk)`** puts one that already exists there.
{% endtab %}
{% tab title="Godot" %}
* **`Chunks.set_viewer(node, player, radius, dimension)`** makes a node a viewer, or changes it. The dimension is `0` unless you give one, as in `Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2), dimension)`.
* **`Chunks.remove_viewer(node)`** stops it.
* **`Chunks.attach(node, chunk)`** puts a node in a chunk. Call it before `add_child` for a node you spawn.
{% endtab %}
{% tab title="Three.js" %}
* **`Chunks.setViewer(entity, player, radius, dimension)`** makes an entity a viewer, or changes it.
* **`Chunks.removeViewer(entity)`** stops it.
* **`spawn({ ..., inChunk: chunk })`** puts a new entity in a chunk.
* **`Chunks.attach(entity, chunk)`** puts one that already exists there.
{% endtab %}
{% tab title="Unreal" %}
* **`UPurrChunkViewerComponent`** makes its Actor a viewer. In simulated code, `Viewer->Radius` sets how far its player is sent chunks, and `Viewer->Dimension = 1` moves the player to another dimension.
* **`Chunks::Attach(Actor, Chunk)`** puts an Actor in a chunk. Call it right after the spawn, or later.
{% endtab %}
{% endtabs %}

## Make separate worlds with dimensions

A viewer only sees its own dimension's chunks. Change a viewer's dimension to move its player to another one. The old chunks go after the linger time, and the new ones are made and filled.

Dimensions decide who is sent what, not what collides. Keep dimensions apart in space too, or put them on different collision layers.

## Rooms, areas and levels

Chunks are one way to divide a match. Pick the tool that fits:

| You want | Use |
|---|---|
| Rooms of a level, a house, an arena split into parts | Parts of the scene. Walls keep bodies apart, and collision layers keep one part's bodies from touching another's ([Layers](physics/layers.md)) |
| To know who is in which room | A trigger for each room, and what touches it ([Collisions and triggers](physics/touches.md)) |
| A room that players outside can't see into | A visibility group for what's inside ([Hide information from players](../multiplayer/hiding-state.md)) |
| A big world, with only the parts near players | Chunks, as on this page |
| Separate worlds in one match (an instance per team) | Chunk dimensions: each team's viewers in a dimension of its own |
| Another level | A scene loaded by simulated code ([Load, restart and change levels](scene-loads.md)) |

A room on PurrNet's relay is something else: one relay room is one whole match. See [Host, join and leave](../multiplayer/where-a-match-is-played.md).

{% tabs %}
{% tab title="Godot" %}
A trigger is a `SimulatedArea3D` (or `SimulatedArea2D`), with `body_entered` and `body_exited`.
{% endtab %}
{% endtabs %}

## Limits

* **Chunks don't work together with host migration.** The server holds every loaded chunk, and each player only the ones near them. See [When the host leaves](../multiplayer/where-a-match-is-played/when-the-host-leaves.md).
* **Count nearby chunks locally for a debug display.** Suppose a streamer that every player can see changes a total when a distant player loads chunks. Other players can't predict that change, so their projection repairs can rise even while they stand still. See [Hide information from players](../multiplayer/hiding-state.md).

{% tabs %}
{% tab title="Godot" %}
* **Don't change the node's own fields in a chunk's two functions.** They can't be changed beside a spawn there. Count with `static var`s, as `loaded` does above, or emit a signal.
{% endtab %}
{% tab title="Unity / Godot C#" %}
* **Commands run on the server alone** in a match that hides the world from players. The local and verified events and `View(...)` lambdas they cause reach each player who may see them.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
**Checking what a player can see.** To check a private component on a visible island, use `island.TryGetComponent(out Secret secret)` in a native view on the guest. The listen host has every component. See the native view example in [Hide information from players](../multiplayer/hiding-state.md).
{% endtab %}
{% endtabs %}

## If chunks don't load

* **No player set.** A viewer whose player isn't set keeps nothing loaded.
* **The viewer changed layer.** A viewer with a Y radius of zero follows the layer it is on. If you only fill layer 0, a player who dips to Y = -0.01 m on uneven ground stops seeing it. Give the viewer a Y radius of 1.

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **The viewer has no position.** The plain `Spawn` creates only the components you give it. An `Explorer` and a `PurrChunkViewer` alone load **zero** chunks. Add the simulation's `Builtins.Transform`, even at the origin, as the first example does. A prefab or a scene supplies its own.
{% endtab %}
{% endtabs %}

## Next

* [Hide information from players](../multiplayer/hiding-state.md): choose who is sent what.
* [Procedural geometry](geometry.md): build a chunk's ground in code.
* [Load, restart and change levels](scene-loads.md): move everyone to another level.
