---
description: Process a large array fast, from ordinary game code, with or without a match.
---

# Call native functions

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Cheetah can compile a function to native code, and you call it from ordinary game code. Use it to process a large array right away, such as the heights of a terrain. It needs no running match.
{% endtab %}
{% tab title="Unreal" %}
In Unreal your C++ is already native code, so you don't need Cheetah for this. Write an ordinary function:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Write the function

Mark a static method `[Native]`. This one doubles every height:

{% code title="Heights.cs" %}
```csharp
using Unity.Collections;

public static class Heights
{
    [Native]
    public static void Scale(NativeArray<float> heights)
    {
        for (int i = 0; i < heights.Length; i++)
            heights[i] *= 2f;
    }
}
```
{% endcode %}

## Call it

Build the project with Cheetah, then call it like any other method:

```csharp
Heights.Scale(heights);
```
{% endtab %}
{% tab title="Godot" %}
## Write the function

Write a static function on a simulated script. This one doubles every height:

{% code title="heights.gd" %}
```gdscript
class_name Heights
extends SimulatedSystem


static func scale(heights: PackedFloat32Array) -> void:
	for i in range(heights.size()):
		heights[i] = heights[i] * 2.0
```
{% endcode %}

## Call it

Build the project with Cheetah, then call it through `Simulated.native`:

{% code title="patch.gd" %}
```gdscript
extends Node


func _ready() -> void:
	var heights := PackedFloat32Array([0.25, -2.0, 3.0])
	Simulated.native(Heights.scale, heights)
```
{% endcode %}

Write the function's name in the call, as above, so the build finds it. If you call `Heights.scale(heights)` directly, it runs as ordinary GDScript.
{% endtab %}
{% tab title="Godot C#" %}
## Write the function

Mark a static method `[Native]`. This one doubles every height:

{% code title="Heights.cs" %}
```csharp
public static class Heights
{
    [Native]
    public static void Scale(float[] heights)
    {
        for (int i = 0; i < heights.Length; i++)
            heights[i] *= 2f;
    }
}
```
{% endcode %}

## Call it

Build the project with Cheetah, then call it like any other method:

```csharp
Heights.Scale(heights);
```

Call the method directly. If you need a delegate, use a lambda that calls it.
{% endtab %}
{% tab title="Three.js" %}
## Write the function

Mark a static method `@native`. This one doubles every height:

{% code title="heights.ts" %}
```ts
import { native, type i32 } from "@purrnet/cheetah";

export class Heights {
    @native static scale(heights: Float32Array): void {
        for (let i: i32 = 0; i < heights.length; i++)
            heights[i] = heights[i]! * 2;
    }
}
```
{% endcode %}

## Call it

With `@purrnet/vite`, the compiled code loads together with your module. Call it like any other method, with no `await`:

```ts
const heights = new Float32Array([0.25, -2, 3]);
Heights.scale(heights);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
#include "Containers/ArrayView.h"

static void Scale(TArrayView<float> Heights)
{
	for (float& Height : Heights) Height *= 2.0f;
}
```

If the work can finish later, run it [on another thread](workers.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The same array has the new values when the call returns.

## What it can take
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* A `NativeArray<T>`, or an array such as `float[]`
* Numbers, and structs of ordinary values

It can also return a number or a struct.
{% endtab %}
{% tab title="Godot" %}
Up to eight values of type `float`, `int`, `bool`, `PackedFloat32Array` or `PackedInt32Array`. Always write the return type.
{% endtab %}
{% tab title="Godot C#" %}
Arrays such as `float[]`, and ordinary values.
{% endtab %}
{% tab title="Three.js" %}
`number` (a 32-bit float), `i32`, `boolean`, `Float32Array` and `Int32Array`. One call can take up to 64 MiB.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Inside, use math, loops and the array's items. It can't resize the array, use the match or the engine's objects, or wait.

## Good to know

* **Make one call for the whole array,** not one for each value. The compiler can then often process several values together.
* **The game waits for it.** For work that can finish later, use a [worker](workers.md).
* **You need the compiled build, in the editor too.** After you change the parameters, build again. Without it, the call reports an error.
* **An index out of range is safe.** Reading gives zero, and writing does nothing.
* **In a [Consensus room](../multiplayer/consensus.md),** simulated code can't call one while the match starts.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot" %}
* **In a web build,** wait until the game has loaded before you call one. Each call copies the arrays in and out.
{% endtab %}
{% endtabs %}

## Next

* [Long work on another thread](workers.md): when the work can finish later.
* [Many objects](many-objects.md): simulate thousands of them.
