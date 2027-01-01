---
description: Build a mesh or a level on another thread, so the game doesn't stutter.
---

# Long work on another thread

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Building a chunk's mesh can take longer than a frame, and then the game stutters. A **worker** does that work on another thread, and `await` gives you the result.
{% endtab %}
{% tab title="Unreal" %}
Building a chunk's mesh can take longer than a frame, and then the game stutters. In Unreal, do that work on the engine's own thread pool. You don't need Cheetah for it.
{% endtab %}
{% endtabs %}

## Build terrain in a worker

{% tabs %}
{% tab title="Unity" %}
A worker is a static method marked `[Worker]`. This one gives a chunk its heights each time the seed changes. The chunk's mesh is a flat grid of 33 × 33 points:

```csharp
using System.Collections.Generic;

public class Chunk : SimulatedIdentity
{
    public int seed = 1;
    public MeshFilter filter;
    [Local] public int built;

    // Runs on another thread
    [Worker]
    static PurrTask<List<Vector3>> BuildPoints(int from, int size)
    {
        var points = new List<Vector3>();
        for (int z = 0; z <= size; z++)
            for (int x = 0; x <= size; x++)
                points.Add(new Vector3(x, Height(from, x, z), z));
        return points;
    }

    static float Height(int from, int x, int z) =>
        Mathf.Sin(from + x * 0.1f) * Mathf.Cos(z * 0.1f) * 4;

    // Runs on the main thread, and waits for the worker
    [View]
    async PurrTask Show()
    {
        if (built == seed) return;
        int from = seed;
        var points = await BuildPoints(from, 32);

        filter.mesh.SetVertices(points);
        filter.mesh.RecalculateNormals();
        built = from;
    }
}
```

A view that waits isn't called again until it is done, so the same work never starts twice.
{% endtab %}
{% tab title="Godot" %}
Any function of a simulated script can be a worker. Start it with `Simulated.worker`. This one builds the heights each time the seed changes:

{% code title="terrain.gd" %}
```gdscript
class_name Terrain
extends SimulatedIdentity

var world_seed := 1
var _built := 0
var _building := false


# Runs on another thread
func build_heights(from: int, size: int) -> PackedFloat32Array:
	var heights: PackedFloat32Array = []
	heights.resize(size * size)
	for z in range(size):
		for x in range(size):
			heights[z * size + x] = (
				sin(from + x * 0.1) * cos(z * 0.1) * 4.0)
	return heights


# Runs on the main thread, and waits for the worker
func _process(_delta: float) -> void:
	if _building or _built == world_seed:
		return
	_building = true
	var from := world_seed
	var heights: PackedFloat32Array = await Simulated.worker(
		build_heights, from, 32)

	($Ground as TerrainModel).show_heights(heights, 32)
	_built = from
	_building = false
```
{% endcode %}

`TerrainModel` is an ordinary script that shows the heights. Godot calls `_process` every frame, even while an earlier call waits, so `_building` keeps the same work from starting twice.
{% endtab %}
{% tab title="Godot C#" %}
A worker is a static method marked `[Worker]`. This one builds the points of a chunk each time the seed changes:

{% code title="Chunk.cs" %}
```csharp
using System.Collections.Generic;

public partial class Chunk : SimulatedIdentity
{
    public int Seed = 1;
    [Local] public int Built;

    // Runs on another thread
    [Worker]
    public static PurrTask<List<Vector3>> BuildPoints(int from, int size)
    {
        var points = new List<Vector3>();
        for (int z = 0; z <= size; z++)
            for (int x = 0; x <= size; x++)
                points.Add(new Vector3(x, Height(from, x, z), z));
        return points;
    }

    static float Height(int from, int x, int z) =>
        Mathf.Sin(from + x * 0.1f) * Mathf.Cos(z * 0.1f) * 4f;

    // Runs on the main thread, and waits for the worker
    [View]
    async PurrTask ShowGround()
    {
        if (Built == Seed) return;
        int from = Seed;
        var points = await BuildPoints(from, 32);

        GetNode<TerrainModel>("Ground").ShowPoints(points, 32);
        Built = from;
    }
}
```
{% endcode %}

`TerrainModel` is an ordinary script that shows the points. A view that waits isn't called again until it is done, so the same work never starts twice.
{% endtab %}
{% tab title="Three.js" %}
A worker is a static method marked `@worker`. This one builds the points of a chunk each time the seed changes:

{% code title="chunk.ts" %}
```ts
import {
    local, Simulated, Vec3, view, worker, type i32,
} from "@purrnet/cheetah";
import type { Object3D } from "three";
import { showPoints } from "./terrain-model.js";

export class Chunk extends Simulated {
    seed: i32 = 1;
    @local built: i32 = 0;

    // Runs on another thread
    @worker static async buildPoints(
        from: i32, size: i32,
    ): Promise<Vec3[]> {
        const points: Vec3[] = [];
        for (let z: i32 = 0; z <= size; z++) {
            for (let x: i32 = 0; x <= size; x++) {
                const y = Math.sin(from + x * 0.1) * Math.cos(z * 0.1);
                points.push(new Vec3(x, y * 4, z));
            }
        }
        return points;
    }

    // Runs on the page's thread, and waits for the worker
    @view async show(model: Object3D) {
        if (this.built === this.seed) return;
        const from = this.seed;
        const points = await Chunk.buildPoints(from, 32);

        if (!this.alive) return;
        showPoints(model, points);
        this.built = from;
    }
}
```
{% endcode %}

`showPoints` is your page's own code. A view that waits isn't called again until it is done, so the same work never starts twice.
{% endtab %}
{% tab title="Unreal" %}
Start the work and keep the future:

```cpp
#include "Async/Async.h"

TFuture<TArray<float>> Built = Async(EAsyncExecution::ThreadPool,
	[Values = MoveTemp(Values)] { return Build(Values); });
```

`Build` is your own function. Read the result in `Tick`, once it is ready:

```cpp
if (Built.IsValid() && Built.IsReady()) Show(Built.Consume());
```

* **Move what the work needs into it,** like `Values` above.
* **Don't use Actors or the match's state in it.** Read what you need first.
* **Don't call `Get()` before `IsReady()` is true.** The game would wait for the work.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Write a worker

* **Pass in all it needs.** It gets a copy, and gives back only what it returns.
* **Use math, vectors, lists and your own helpers.** It can't use the engine's objects, the match, the clock or random numbers.
* **Build the game first,** in the editor too. A worker is compiled code, so rebuild after you change its parameters.

## Start one from other code

You can also call a worker from a button, a menu or a tool. It needs no running match:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
async void OnClick() =>
    preview.SetVertices(await Chunk.BuildPoints(7, 32));
```

For that, make the worker `public`.
{% endtab %}
{% tab title="Godot" %}
```gdscript
var text: String = await Simulated.worker(Terrain.label, "Hills", 7)
```

Here `label` is a `static func` of `Terrain`.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
async void OnPressed() =>
    preview.ShowPoints(await Chunk.BuildPoints(7, 32), 32);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
button.onclick = async () =>
    showPoints(preview, await Chunk.buildPoints(7, 32));
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Simulated code can't start a worker, because each computer would finish it at a different time. If a level has to be the same for everyone, [build it in simulated code](../world/geometry.md) from the match's seed.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* [More about workers](workers/details.md): priority, cancelling and what they can take.
{% endtab %}
{% endtabs %}

* [Call native functions](native-functions.md): for fast work that you need right away.
* [Endless worlds](../world/endless-worlds.md): load and unload chunks.
