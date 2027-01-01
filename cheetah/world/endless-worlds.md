---
description: Make a large or endless world that loads around each player, chunk by chunk.
---

# Endless worlds

Chunks cut your world into cubes, and only the cubes near a player are loaded. Your code fills each one: islands, trees, enemies. Each player receives only what is near them.

## Load chunks around each player

{% tabs %}
{% tab title="Unity" %}
Add a `PurrChunkViewer` to your [player's prefab](../simulated-code/spawning.md#give-each-player-an-object). Its **Radius** is how many chunks it loads in each direction. Then tell it whose it is:

```csharp
public class Player : SimulatedIdentity
{
    [On<Events.EarlySpawned>]
    void Watch() => GetComponent<PurrChunkViewer>().player = owner;
}
```
{% endtab %}
{% tab title="Godot" %}
Make your [player's node](../simulated-code/spawning.md#give-each-player-an-object) a viewer. This one loads two chunks to each side, and one up and down:

{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedIdentity


#@on(early_spawned)
func _watch() -> void:
	Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2))
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Make your [player's node](../simulated-code/spawning.md#give-each-player-an-object) a viewer. This one loads two chunks to each side, and one up and down:

{% code title="Player.cs" %}
```csharp
public partial class Player : SimulatedIdentity
{
    [On<Events.EarlySpawned>]
    void Watch() => AddComponent(new PurrChunkViewer
    {
        Player = OwnerId,
        Radius = new Vector3I(2, 1, 2),
    });
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Make your [player's entity](../simulated-code/spawning.md#give-each-player-an-object) a viewer. This one loads two chunks to each side, and one up and down:

{% code title="player.ts" %}
```ts
import { Chunks, Events, Int3, on, Simulated } from "@purrnet/cheetah";

export class Player extends Simulated {
    @on(Events.EarlySpawned) watch() {
        Chunks.setViewer(this, this.owner, new Int3(2, 1, 2));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Add a **Purr Chunk Viewer** to your [player's Actor](../simulated-code/spawning.md#give-each-player-an-object), in its Blueprint or in C++. This one loads two chunks to each side, and one up and down:

{% code title="Explorer.h" %}
```cpp
UCLASS()
class AExplorer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere)
	TObjectPtr<UPurrChunkViewerComponent> Viewer;

	AExplorer()
	{
		Viewer = CreateDefaultSubobject<UPurrChunkViewerComponent>(
			TEXT("Viewer"));
		Viewer->Radius = FIntVector(2, 2, 1);
	}
};
```
{% endcode %}

It loads chunks for the player who owns the Actor.
{% endtab %}
{% endtabs %}

## Fill each chunk

{% tabs %}
{% tab title="Unity" %}
Give your island's prefab a script that remembers its chunk:

```csharp
public class Island : SimulatedIdentity
{
    public string chunkKey;
}
```

Then put one of these in your scene. It adds an island to every chunk at sea level, and removes it when nobody is near:

```csharp
public class WorldStreamer : SimulatedIdentity
{
    public Island islandPrefab;

    [On<Events.EarlySpawned>]
    void Configure()
    {
        Chunks.Size = 16;     // the side of a chunk, in meters
        Chunks.Linger = 60;   // ticks it stays after everyone left
    }

    [On<Chunks.Loading>]
    void Fill(Chunk chunk)
    {
        if (chunk.At.y != 0) return;

        string key = chunk.Key;
        var center = chunk.Center;
        var island = Instantiate(islandPrefab, center, Quaternion.identity);
        island.chunkKey = key;
        Chunks.Attach(island, chunk);   // only sent to players near it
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
{% endtab %}
{% tab title="Godot" %}
Give your island's scene a script that remembers its chunk:

{% code title="island.gd" %}
```gdscript
class_name Island
extends SimulatedIdentity

var chunk_key := ""
```
{% endcode %}

Then put one of these in your main scene. It adds an island to every chunk at sea level, and removes it when nobody is near:

{% code title="world_streamer.gd" %}
```gdscript
class_name WorldStreamer
extends SimulatedIdentity

@export var island_scene: PackedScene


#@on(early_spawned)
func _configure() -> void:
	Chunks.size = 16.0   # the side of a chunk, in meters
	Chunks.linger = 60   # ticks it stays after everyone left


#@on(Chunks.loading)
func _fill(chunk: Chunks.Chunk) -> void:
	if chunk.at.y != 0:
		return
	var island := island_scene.instantiate() as Island
	island.position = chunk.center
	island.chunk_key = chunk.key
	Chunks.attach(island, chunk)   # only sent to players near it
	add_child(island)


#@on(Chunks.unloading)
func _empty(chunk: Chunks.Chunk) -> void:
	for island in Simulated.find_all(Island):
		if island.chunk_key == chunk.key:
			island.queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Give your island's scene a script that remembers its chunk:

{% code title="Island.cs" %}
```csharp
public partial class Island : SimulatedIdentity
{
    public string ChunkKey;
}
```
{% endcode %}

Then put one of these in your main scene. It adds an island to every chunk at sea level, and removes it when nobody is near:

{% code title="WorldStreamer.cs" %}
```csharp
public partial class WorldStreamer : SimulatedIdentity
{
    [Export] public PackedScene IslandScene;

    [On<Events.EarlySpawned>]
    void Configure()
    {
        Chunks.Size = 16;     // the side of a chunk, in meters
        Chunks.Linger = 60;   // ticks it stays after everyone left
    }

    [On<Chunks.Loading>]
    void Fill(Chunk chunk)
    {
        if (chunk.At.Y != 0) return;
        var island = IslandScene.Instantiate<Island>();
        island.Position = chunk.Center;
        island.ChunkKey = chunk.Key;
        AddSibling(island);
        Chunks.Attach(island, chunk);   // only sent to players near it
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
{% endtab %}
{% tab title="Three.js" %}
This adds an island to every chunk at sea level, and removes it when nobody is near:

{% code title="world-streamer.ts" %}
```ts
import { Chunk, Chunks, Events, on, Simulated } from "@purrnet/cheetah";

export class Island extends Simulated {
    chunkKey = "";
}

export class WorldStreamer extends Simulated {
    @on(Events.Started) static configure() {
        Chunks.size = 16;     // the side of a chunk, in meters
        Chunks.linger = 60;   // ticks it stays after everyone left
    }

    @on(Chunks.Loading) static fill(chunk: Chunk) {
        if (chunk.at.y !== 0) return;
        Island.spawn({
            chunkKey: chunk.key,
            position: chunk.center,
            inChunk: chunk,   // only sent to players near it
        });
    }

    @on(Chunks.Unloading) static empty(chunk: Chunk) {
        for (const island of Island.findAll())
            if (island.chunkKey === chunk.key) island.destroy();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Put one of these in the level. It adds an island to every chunk at sea level, and removes it when nobody is near:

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
class AWorldStreamer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ON(EarlySpawned) void Configure()
	{
		Chunks::SetSize(1600);   // the side of a chunk, in centimeters
		Chunks::SetLinger(60);   // ticks it stays after everyone left
	}

	ON(ChunkLoading) void Fill(const FChunkLoading& Loading)
	{
		if (Loading.Chunk.At.Z != 0) return;
		AIslet* Islet = Match::Spawn<AIslet>(Loading.Chunk.Center());
		Islet->Chunk = Loading.Chunk;
		// Only sent to players near it
		Chunks::Attach(Islet, Loading.Chunk);
	}

	ON(ChunkUnloading) void Empty(const FChunkUnloading& Unloading)
	{
		for (AIslet* Islet : Match::FindAll<AIslet>())
		{
			if (Islet->Chunk.Key() == Unloading.Chunk.Key())
				Islet->Destroy();
		}
	}
};
```
{% endcode %}

In a graph, the events are **Match Event Chunk Loading** and **Chunk Unloading**.
{% endtab %}
{% endtabs %}

## Good to know

* **Remove what you spawned.** When a chunk unloads, the objects in it stay in the match until your code destroys them.
* **Chunks count from the world's origin.** With a size of 16 meters, the first chunk covers 0 to 16 on each axis. Its center is at (8, 8, 8).
* **Load one chunk up and down too.** With 0, a player who dips below sea level no longer sees the islands.
* **Chunks don't work with host migration.** Only the server has every chunk. See [When the host leaves](../multiplayer/where-a-match-is-played/when-the-host-leaves.md).

{% tabs %}
{% tab title="Unity" %}
* **Does nothing load?** Check that the viewer's `player` is set.
{% endtab %}
{% tab title="Godot" %}
* **The two chunk functions can't change the streamer's own fields** next to a spawn. To count chunks, use a `static var`.
{% endtab %}
{% endtabs %}

## Rooms, areas and levels

Not every world needs chunks:

| You want | Use |
|---|---|
| Rooms of a house, or parts of an arena | One scene, with walls between them |
| To know who is in which room | [A trigger](physics/touches.md) for each room |
| A room that nobody outside can see into | [A visibility group](../multiplayer/hiding-state.md) |
| The next level | [Load a scene](scene-loads.md) |
| Separate worlds in one match, such as one per team | [Dimensions](endless-worlds/details.md#make-separate-worlds) |

## Next

* [More about chunks](endless-worlds/details.md): keep changes, move animals between chunks, and separate worlds.
* [Procedural geometry](geometry.md): build a chunk's ground in code.
* [Hide information from players](../multiplayer/hiding-state.md): choose who receives what.
