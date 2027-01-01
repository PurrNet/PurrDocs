---
description: Keep what players changed in a chunk, move an animal between chunks, and make separate worlds in one match.
---

# More about chunks

## Keep changes when a chunk unloads

Your code fills a chunk again each time it loads. To keep what players changed there:

1. Keep a simulated dictionary on the streamer, with the chunk's key as its key.
2. When a chunk unloads, store what changed before you destroy its objects.
3. When it loads, look up its key and set the values on the new objects.

To keep the world after the match ends, [save a checkpoint](../../simulated-code/saved-data/save-the-match.md).

## Make separate worlds

Each viewer has a dimension, which is 0 by default. It only loads chunks of its own dimension, so two teams can each have their own world. Change the dimension to move a player to another world:

{% tabs %}
{% tab title="Unity" %}
```csharp
GetComponent<PurrChunkViewer>().dimension = 1;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
Chunks.set_viewer(self, owner_id, Vector3i(2, 1, 2), 1)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
GetComponent<PurrChunkViewer>().Dimension = 1;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
Chunks.setViewer(this, this.owner, new Int3(2, 1, 2), 1);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
Viewer->Dimension = 1;
```
{% endtab %}
{% endtabs %}

When a chunk loads, its dimension tells you what to fill it with. Bodies of two dimensions still collide, so keep the worlds apart, or put them on different [layers](../physics/layers.md).

{% tabs %}
{% tab title="Unity" %}
## Move an animal between chunks

An animal that walks into the next chunk is still only sent to the players near its old one. Move it to the new chunk's group yourself. First, let each island remember its chunk's place and group:

```csharp
public class Island : SimulatedIdentity
{
    public string chunkKey;
    public Vector3Int at;           // set to chunk.At
    public VisibilityGroup group;   // set to chunk.Group
}
```

Then look up the island of the chunk that the animal enters:

```csharp
public class Animal : SimulatedIdentity
{
    public string chunkKey;

    public void WalkTo(Vector3 next)
    {
        if (!TryGetComponent(out Visibility visibility)) return;

        var at = Chunks.ChunkAt(next, Chunks.Size);
        foreach (var island in FindAll<Island>())
        {
            if (island.at != at) continue;
            visibility.group = island.group;
            chunkKey = island.chunkKey;
            transform.position = next;
            return;
        }
    }
}
```

Attach the animal to its first chunk when you spawn it. When a chunk unloads, destroy the animals whose `chunkKey` is that chunk's now.
{% endtab %}
{% endtabs %}

## What a chunk has

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Member | What it is |
|---|---|
| `chunk.At` | Its place in the grid |
| `chunk.Center` | Its middle, in the world |
| `chunk.Dimension` | Its dimension |
| `chunk.Key` | A text that names it, for saving |
| `chunk.Group`, `chunk.Audience` | Its [visibility group](../../multiplayer/hiding-state.md), and the players near it |
| `chunk.Unloading` | Whether it is unloading |
| `Chunks.ChunkAt(position, Chunks.Size)` | The place in the grid of any point |
{% endtab %}
{% tab title="Godot" %}
| Member | What it is |
|---|---|
| `chunk.at` | Its place in the grid |
| `chunk.center` | Its middle, in the world |
| `chunk.dimension` | Its dimension |
| `chunk.key` | A text that names it, for saving |
| `chunk.unloading` | Whether it is unloading |
| `Chunks.chunk_at(position, Chunks.size)` | The place in the grid of any point |
{% endtab %}
{% tab title="Three.js" %}
| Member | What it is |
|---|---|
| `chunk.at` | Its place in the grid |
| `chunk.center` | Its middle, in the world |
| `chunk.dimension` | Its dimension |
| `chunk.key` | A text that names it, for saving |
| `chunk.group`, `chunk.audience` | Its [visibility group](../../multiplayer/hiding-state.md), and the players near it |
| `chunk.unloading` | Whether it is unloading |
| `Chunks.chunkAt(position, Chunks.size)` | The place in the grid of any point |
{% endtab %}
{% tab title="Unreal" %}
| Member | What it is |
|---|---|
| `Chunk.At` | Its place in the grid |
| `Chunk.Center()` | Its middle, in the world |
| `Chunk.Dimension` | Its dimension |
| `Chunk.Key()` | A text that names it, for saving |
| `Chunk.Group`, `Chunk.Audience` | Its [visibility group](../../multiplayer/hiding-state.md), and the players near it |
| `Chunks::ChunkAt(Location)` | The place in the grid of any point |
{% endtab %}
{% endtabs %}

## Good to know

* **Attach every object of a chunk.** A child with its own simulated script needs its own call. Otherwise, players far away can still receive it.
* **Commands reach only the players near by.** A command on something in a chunk runs for the players near that chunk, and for the server.
* **Don't count chunks in a field that everyone receives.** Players can't predict chunks that load far away, so the match has to correct them. For a debug display, count on this machine.

{% tabs %}
{% tab title="Godot" %}
* **To stop a viewer,** call `Chunks.remove_viewer(node)`.
{% endtab %}
{% tab title="Three.js" %}
* **To stop a viewer,** call `Chunks.removeViewer(entity)`.
* **To put an existing entity in a chunk,** call `Chunks.attach(entity, chunk)`.
{% endtab %}
{% endtabs %}

## Next

* [Hide information from players](../../multiplayer/hiding-state.md): choose who receives what.
* [Save the match](../../simulated-code/saved-data/save-the-match.md): put it away, and carry on another day.
