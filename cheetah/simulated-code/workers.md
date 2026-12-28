---
description: Run long work, such as building a chunk's mesh, on another thread, so the game doesn't stutter.
---

# Long work on another thread

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Building a chunk's mesh or a large level can take longer than a frame, and then the game stutters. A *worker* does that work on another thread. You call it, and `await` gives you the result when it's ready.

You start workers from local code (code that runs only on this machine), such as a menu, an editor tool or a view. You don't need a running match.
{% endtab %}

{% tab title="Unreal" %}
Building a chunk's mesh or a large level can take longer than a frame, and then the game stutters. Run that work on Unreal's own thread pool instead. Your work is ordinary C++, so you need nothing from Cheetah for it.

You don't need a running match. This also works in a menu or a loading screen.

## Start the work

Start it with `Async(EAsyncExecution::ThreadPool, ...)` and keep the future it returns:

```cpp
#include "Async/Async.h"

TArray<float> Values = { 1.5f, 2.0f, 4.0f };
auto Built = Async(EAsyncExecution::ThreadPool, [Values = MoveTemp(Values)] {
    return Build(Values);
});
```

`Build` is any function of yours.

## Read the result

Save the future. Call `Built.Get()` once `Built.IsReady()` returns true, for example in `Tick`. If you call `Get()` earlier, the game thread waits until the work is done.

## Keep it safe

- **Move what the work needs into it.** Capture the array by move, as above. If the function wants a `TArrayView<float>`, make the view inside the work, from that array.
- **Leave scene objects and the match's state on the game thread.** The work gets only what you hand it.

Unreal decides when the work runs. Cheetah has no priority or cancel handle for it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Build a chunk

A worker is a static method marked `[Worker]`. This chunk builds its terrain in one each time its seed changes. Then it gives the mesh to Unity:

```csharp
using System.Collections.Generic;

public struct ChunkInput
{
    public int seed;
    public int size;
}

public struct ChunkMesh
{
    public List<Vector3> vertices;
    public List<int> triangles;
}

public class Chunk : SimulatedIdentity
{
    public int seed = 1;
    public MeshFilter filter;
    [Local] public int built;

    // Another thread. It only has what you pass it
    [Worker]
    static PurrTask<ChunkMesh> BuildMesh(ChunkInput input)
    {
        var mesh = new ChunkMesh { vertices = new List<Vector3>(), triangles = new List<int>() };
        for (int z = 0; z <= input.size; z++)
            for (int x = 0; x <= input.size; x++)
                mesh.vertices.Add(new Vector3(x, Mathf.Sin(input.seed + x * 0.1f) * Mathf.Cos(z * 0.1f) * 4f, z));
        for (int z = 0; z < input.size; z++)
            for (int x = 0; x < input.size; x++)
            {
                int i = z * (input.size + 1) + x;
                mesh.triangles.AddRange(new[] { i, i + input.size + 1, i + 1, i + 1, i + input.size + 1, i + input.size + 2 });
            }
        return mesh;
    }

    // This machine's code. A view that waits isn't called again until it is done
    [View]
    async PurrTask Show()
    {
        if (built == seed) return;
        int from = seed;
        var made = await BuildMesh(new ChunkInput { seed = from, size = 32 });

        // Back on Unity's thread, so Unity's objects work again
        var mesh = new Mesh();
        mesh.SetVertices(made.vertices);
        mesh.SetTriangles(made.triangles, 0);
        mesh.RecalculateNormals();
        filter.mesh = mesh;
        built = from;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
## Build a chunk

A worker is a function you start with `Simulated.worker(fn, ...)`. This terrain builds its heights in one each time its seed changes. Then it gives them to a node:

{% code title="terrain.gd" %}
```gdscript
class_name Terrain
extends SimulatedIdentity

var world_seed := 1                      # the match's
var _heights: PackedFloat32Array         # `_`: this machine's
var _built := 0
var _building := false


# Another thread. It only has what you pass it
func build_heights(from_seed: int, size: int) -> PackedFloat32Array:
	var heights: PackedFloat32Array = []
	heights.resize(size * size)
	for z in range(size):
		for x in range(size):
			heights[z * size + x] = sin(from_seed + x * 0.1) * cos(z * 0.1) * 4.0
	return heights


# This machine's code. Godot calls it every frame, also while it waits: `_building` keeps it to one worker
func _process(_delta: float) -> void:
	if _building or _built == world_seed:
		return
	_building = true
	var from := world_seed
	_heights = await Simulated.worker(build_heights, from, 32)

	# Back on Godot's main thread, so nodes work again
	(get_node("Ground") as TerrainModel).show_heights(_heights, 32)
	_built = from
	_building = false
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
## Build a chunk

A worker is a static method marked `[Worker]`. This chunk builds its terrain in one each time its seed changes. Then it gives the points to a node:

{% code title="Chunk.cs" %}
```csharp
using System.Collections.Generic;

public struct ChunkInput
{
    public int Seed;
    public int Size;
}

public partial class Chunk : SimulatedIdentity
{
    public int Seed = 1;
    [Local] public int Built;

    // Another thread. It only has what you pass it
    [Worker]
    public static PurrTask<List<Vector3>> BuildPoints(ChunkInput input)
    {
        var points = new List<Vector3>();
        for (int z = 0; z <= input.Size; z++)
            for (int x = 0; x <= input.Size; x++)
                points.Add(new Vector3(x, Mathf.Sin(input.Seed + x * 0.1f) * Mathf.Cos(z * 0.1f) * 4f, z));
        return points;
    }

    // This machine's code. A view that waits isn't called again until it is done
    [View]
    async PurrTask ShowGround()
    {
        if (Built == Seed) return;
        int from = Seed;
        var points = await BuildPoints(new ChunkInput { Seed = from, Size = 32 });

        // Back on Godot's main thread, so nodes work again
        GetNode<TerrainModel>("Ground").ShowPoints(points, 32);    // a plain Godot script of yours
        Built = from;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
## Build a chunk

A worker is a static method marked `@worker`. This chunk builds its terrain in one each time its seed changes. Then it gives the mesh to the page:

```ts
import { local, Simulated, Vec3, view, worker, type i32 } from "@purrnet/cheetah";
import type { Object3D } from "three";
import { showMesh } from "./mesh.js";

// A struct is a type of fields
export type ChunkInput = { seed: i32; size: i32 };
export type ChunkMesh = { vertices: Vec3[]; triangles: i32[] };

export class Chunk extends Simulated {
    seed: i32 = 1;
    @local built: i32 = 0;

    // Another thread. It only has what you pass it
    @worker static async buildMesh(input: ChunkInput): Promise<ChunkMesh> {
        const mesh: ChunkMesh = { vertices: [], triangles: [] };
        for (let z: i32 = 0; z < input.size; z++) {
            for (let x: i32 = 0; x < input.size; x++) {
                mesh.vertices.push(new Vec3(x, Math.sin(input.seed + x * 0.1) * Math.cos(z * 0.1) * 4, z));
                mesh.triangles.push(z * input.size + x);
            }
        }
        return mesh;
    }

    // This machine's code. A view that waits isn't called again until it is done
    @view async show(model: Object3D) {
        if (this.built === this.seed) return;
        const from = this.seed;
        const made = await Chunk.buildMesh({ seed: from, size: 32 });

        // Back on the page's thread, so the page's objects work again
        showMesh(model, made.vertices, made.triangles);
        this.built = from;
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
- The worker gets a copy of what you pass, so you can reuse your array right away.
- Only what it returns comes back. Its changes to what you passed don't.
- After `await`, you are back on the main thread and can use the engine's objects.

**Build the game first.** A worker needs its compiled code, even in the editor. If the code is missing or the arguments have changed, rebuild the Cheetah game.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Where you can await a worker

- In a `[View]` method.
- In a method marked `[On<T>, Local]`. It runs once for each event this machine hears.
- In your own code outside the match: a button, a menu, a tool.

A `[View]`, `[View, Native]` or `[On<T>, Local]` method that waits is marked `async PurrTask`. Plain Unity code needs no mark:

```csharp
async void OnClick() { preview.mesh = ToMesh(await Chunk.BuildMesh(input)); }
```
{% endtab %}

{% tab title="Godot" %}
## Where you can await a worker

- In `_process`.
- In a function connected with `Simulated.local(<signal>, fn)` in `_ready`. It runs once for each event this machine hears.
- In your own code outside the match: a button, a menu, a tool.

Godot calls `_process` every frame, even while an earlier call is still waiting. Keep a flag, like `_building` above, so the same work doesn't start twice.
{% endtab %}

{% tab title="Godot C#" %}
## Where you can await a worker

- In a `[View]` method, or an unmarked `_Process`.
- In a method marked `[On<T>, Local]`. It runs once for each event this machine hears.
- In your own code outside the match: a button, a menu, a tool.

A `[View]` or `[On<T>, Local]` method that waits is marked `async PurrTask`. Any node's own code needs no mark:

```csharp
public async void OnPressed() { Preview.ShowPoints(await Chunk.BuildPoints(input), 32); }
```

Godot calls `_Process` every frame, even while an earlier call is still waiting. Use a `[View]` for work that must not start twice.
{% endtab %}

{% tab title="Three.js" %}
## Where you can await a worker

- In a `@view` method.
- In a method marked `@on(T) @local`. It runs once for each event this machine hears.
- In your own code outside the match: a button, a menu, a tool.

A `@view` that waits is marked `async`. The page's own code awaits a worker like any promise:

```ts
button.onclick = async () => {
    const made = await Chunk.buildMesh({ seed: 7, size: 32 });
    showMesh(preview, made.vertices, made.triangles);
};
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Simulated code (code that is part of the match) can't start a worker, because each machine would finish it at a different time. If a level must be the same for everyone, build it in simulated code from the match's seed. See [Procedural geometry](../world/geometry.md).

## What a worker can do

Write a worker like simulated code. Math, vectors and logging are fine. It can't use the engine's objects, the match, the clock, random numbers or fields that change. Read what you need first, and pass it in.

If a worker and the match need the same logic, put it in a plain helper that both call. You can only await a worker itself.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
- **It takes and returns values**: numbers, text, structs, arrays, lists, dictionaries, sets, and `T?` for a value that may be missing.
- **It returns `PurrTask<T>` and isn't `async`.** Write `return mesh;`, and the caller awaits it.
- **It can't use Unity's objects or plain C#**, such as an `Animator`, an `AudioSource`, a UI panel or a plain script.
{% endtab %}

{% tab title="Godot" %}
- **It takes and returns values**: `bool`, `int`, `float`, `String`, enums, vectors, `Quaternion`, `Color`, packed arrays, and `Array[T]` and `Dictionary[K, V]` of those. It takes up to 8. It can't take a struct, because GDScript has none.
- **It can be any function of a simulated script.** Name it first in `Simulated.worker(...)`. From another script, start a `static func` by its class: `await Simulated.worker(Terrain.label, "Hills", 7)`.
- **It can't use Godot's nodes**, such as an `AnimationPlayer`, an `AudioStreamPlayer3D` or a `Control`.
{% endtab %}

{% tab title="Godot C#" %}
- **It takes and returns values**: numbers, text, structs, arrays, lists, dictionaries, sets, and `T?` for a value that may be missing.
- **It returns `PurrTask<T>` and isn't `async`.** Write `return points;`, and the caller awaits it.
- **It can't use Godot's nodes or plain C#**, such as an `AnimationPlayer`, an `AudioStreamPlayer3D`, a `Control` or a plain script.
{% endtab %}

{% tab title="Three.js" %}
- **It takes and returns values**: numbers, booleans, strings, enums, `Vec2`, `Vec3`, `Int3`, `Quat`, `PlayerID`, structs, and arrays, `Map`s and `Set`s of them.
- **A struct is a type of fields**, `type ChunkInput = { seed: i32; size: i32 }`. On the page it is a plain object.
- **It is `static async` and declares what it returns**: `Promise<ChunkMesh>`.
- **It can't use the page's objects**, such as a Three.js model, a sound or the DOM.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Set a priority or cancel

You can give a worker a priority, for all its calls or for one call. You can also cancel a call:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
[Worker(WorkerPriority.Background)]                         // every call of this worker, unless one says its own
static PurrTask<int> CountTrees(int seed) { ... }

var task = BuildMesh(input).With(WorkerPriority.Urgent);    // this call
task.Cancel();                                              // one that waits never starts; one that runs stops soon
```
{% endtab %}

{% tab title="Godot" %}
```gdscript
func _ready() -> void:
	Simulated.worker_priority(count_trees, Simulated.BACKGROUND)     # every start of it, unless one says its own

var task := Simulated.start_worker(build_heights, world_seed, 32)    # a handle to this start
task.priority = Simulated.URGENT                                     # this start
task.cancel()                                                        # one that waits never starts; one that runs stops soon
_heights = await task.done                                           # what it made, on a later frame
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
[Worker(WorkerPriority.Background)]                         // every call of this worker, unless one says its own
static PurrTask<int> CountTrees(int seed) { ... }

var task = BuildPoints(input).With(WorkerPriority.Urgent);  // this call
task.Cancel();                                              // one that waits never starts; one that runs stops soon
```
{% endtab %}

{% tab title="Three.js" %}
```ts
@worker({ priority: "background" })                         // every call of this worker, unless one says its own
static async countTrees(seed: i32): Promise<i32> { ... }

const task = Workers.start(Chunk.buildMesh, { priority: "urgent" }, input);   // a task for this call
task.cancel();                                              // one that waits never starts; one that runs stops soon
const made = await task;                                    // a task is awaited like a promise
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
- Urgent work starts before normal work, and background work starts last.
- Cancelled work that hasn't started never starts. Work that is running stops soon.
- Code that awaits a cancelled task never carries on.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
You only need `Simulated.start_worker` to hurry or stop the work. Otherwise use `await Simulated.worker(...)`.

`done` comes on a later frame than the start. If your code didn't await it in time, read `task.finished` and `task.value`.
{% endtab %}

{% tab title="Three.js" %}
You only need `Workers.start` to hurry or stop the work. Otherwise use `await Chunk.buildMesh(input)`.

`task.setPriority("urgent")` moves up a task that is still waiting for a thread. A `@view` that awaited a cancelled task is called again.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Details

- **Large lists take time to copy.** Pass only what the worker needs.
- **A worker never runs on the caller's thread instead.** Without its compiled code, the call fails.
- **A call can outlast a menu.** One you start before a match can finish after the match starts.
- **On the web**, enable cross-origin isolation, so the browser can start WebAssembly threads.
- **If you break a rule**, the error names the line.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### When the object goes away

An object may be destroyed, or start showing another entity, while its view waits. The result is then dropped, and the code after `await` doesn't run. The view is called again for the new entity.

**Pooled objects.** After its own entity goes, an object can show another one from the pool. `built` above is `[Local]`, so it belongs to the new entity and starts at zero. This is true even if both entities need version 1. The view builds once for that version and keeps the marker across frames. A late result from the old view can't set the new entity's marker.

**Unloading.** When a chunk unloads, the view stops waiting. If nothing else waits for the task, pending work is cancelled and a running worker stops at a safe point.

Code after the `await` can't clean up the old view. The GameObject still holds the old `filter.mesh` until you replace it. Release it in `OnDisable`. See [Reused GameObjects](../unity/reused-gameobjects.md).
{% endtab %}

{% tab title="Godot" %}
- **If the node is freed while it waits**, the result is dropped and the code after `await` doesn't run.
- **A missing worker** reports an error and returns `null`. With `Simulated.start_worker`, `done` gives `null` on a later frame.
{% endtab %}

{% tab title="Godot C#" %}
- **If the object is destroyed or starts showing another entity**, the result is dropped and the code after `await` doesn't run. A view is called again for the new entity.
{% endtab %}

{% tab title="Three.js" %}
- **A view carries on after its `await`, even if its object is gone.** Check `this.alive` before you show anything.
- **Before `Simulation.load(game)`**, the first call loads the compiled program. A missing worker rejects the Promise (`PWB0018`).
{% endtab %}
{% endtabs %}

## Next

- [Call native functions](native-functions.md): for work that has to finish right away.
- [Showing the match on screen](views.md): views, and where local code runs.
- [Endless worlds](../world/endless-worlds.md): load and unload chunks.
