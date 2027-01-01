---
description: Give a worker a priority, cancel it, and see what it can take and what happens when its object is destroyed.
---

# More about workers

The usual way is in [Long work on another thread](../workers.md).

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal you use the engine's own threads, so nothing on this page applies.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Set a priority

Urgent work starts before normal work, and background work starts last. Set it for every call of a worker, or for one call:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
// Every call
[Worker(WorkerPriority.Background)]
static PurrTask<int> CountTrees(int seed) { ... }

// One call
var task = BuildPoints(seed, 32).With(WorkerPriority.Urgent);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Every call
Simulated.worker_priority(count_trees, Simulated.BACKGROUND)

# One call
var task := Simulated.start_worker(build_heights, world_seed, 32)
task.priority = Simulated.URGENT
var heights: PackedFloat32Array = await task.done
```

You only need `start_worker` to change the priority or cancel. If the work may finish before you await `done`, read `task.finished` and `task.value`.
{% endtab %}
{% tab title="Three.js" %}
```ts
// Every call
@worker({ priority: "background" })
static async countTrees(seed: i32): Promise<i32> { ... }

// One call
const task = Workers.start(
    Chunk.buildPoints, { priority: "urgent" }, seed, 32);
const points = await task;
```

You only need `Workers.start` to change the priority or cancel. `task.setPriority("urgent")` moves up a task that hasn't started.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Cancel it
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
task.Cancel();
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
task.cancel()
```
{% endtab %}
{% tab title="Three.js" %}
```ts
task.cancel();
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Work that hasn't started never starts, and running work stops soon. Code that awaits a cancelled task doesn't continue.

## What it can take and return
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
Numbers, text, structs, arrays, lists, dictionaries, sets, and `T?` for a value that may be missing. The method returns `PurrTask<T>` and isn't `async`.
{% endtab %}
{% tab title="Godot" %}
* `bool`, `int`, `float`, `String`, enums, vectors, `Quaternion` and `Color`
* A `class` in your script, with fields of those types
* Packed arrays, and `Array[T]` and `Dictionary[K, V]` of those types

It takes up to 8 values.
{% endtab %}
{% tab title="Three.js" %}
* Numbers, booleans, strings, enums, `Vec2`, `Vec3`, `Int3`, `Quat` and `PlayerID`
* Your own types of fields, such as `type ChunkInput = { seed: i32; size: i32 }`
* Arrays, `Map`s and `Set`s of those types

The method is `static async` and has a return type, such as `Promise<Vec3[]>`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Large lists take time to copy, so pass only what the worker needs.

## When the object is destroyed
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
The result is dropped, and the code after `await` doesn't run. If nothing else waits for the work, it is cancelled.

A pooled GameObject can then show another object of the match. Its `[Local]` fields start again, so the view builds for the new one. The GameObject still has the old mesh until you replace it. To clear it earlier, use `OnDisable`. See [Reused GameObjects](../../unity/reused-gameobjects.md).
{% endtab %}
{% tab title="Godot" %}
The result is dropped, and the code after `await` doesn't run.
{% endtab %}
{% tab title="Godot C#" %}
The result is dropped, and the code after `await` doesn't run. If the node then shows another object of the match, its view is called again for that one.
{% endtab %}
{% tab title="Three.js" %}
The code after `await` still runs. Check `this.alive` before you show anything.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Good to know

* **You can also await one in a [local handler](../events.md).** It starts once for each event.
* **Work can continue into a match.** A call you start in a menu may finish after the match starts.
* **After a rebuild,** a running worker starts again with the same values, and your `await` gets the new result.
* **On the web,** turn on cross-origin isolation, so the browser allows threads.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **In a view or a local handler,** mark the method `async PurrTask`. Your own code outside the match can use `async void`.
{% endtab %}
{% tab title="Godot" %}
* **If the compiled worker is missing,** the call reports an error and returns `null`.
{% endtab %}
{% tab title="Three.js" %}
* **If the compiled worker is missing,** the promise is rejected (PWB0018).
* **Before `Simulation.load`,** the first call loads the compiled program.
{% endtab %}
{% endtabs %}

## Next

* [Long work on another thread](../workers.md): split up slow simulated code.
* [Call native functions](../native-functions.md): for fast work that you need right away.
