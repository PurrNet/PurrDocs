---
description: Compile a function with Cheetah and call it from ordinary game code to process a buffer of values right away.
---

# Call native functions

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
A native function processes many values fast and gives you the result right away. For example, it can double the heights of a terrain patch before you upload it to a mesh. Cheetah compiles it, and you call it from ordinary game code.

You don't need a running match, or any match at all. For long work that can finish later, use a [worker](workers.md) instead.
{% endtab %}

{% tab title="Unreal" %}
In Unreal you don't need Cheetah for this. A function that processes many values is ordinary C++, which Unreal compiles for you. Write it and call it like any other.

For long work that can finish later, see [Long work on another thread](workers.md).
{% endtab %}
{% endtabs %}

## Write the function

This one doubles every value in an array:

{% tabs %}
{% tab title="Unity" %}
```csharp
using Unity.Collections;

public static class Terrain
{
    [Native]
    public static void Scale(NativeArray<float> xs)
    {
        for (int i = 0; i < xs.Length; i++)
            xs[i] *= 2f;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="terrain.gd" %}
```gdscript
class_name Terrain
extends SimulatedSystem

static func scale(xs: PackedFloat32Array) -> void:
    for i in range(xs.size()):
        xs[i] = xs[i] * 2.0
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Terrain.cs" %}
```csharp
public static class Terrain
{
    [Native]
    public static void Scale(float[] xs)
    {
        for (int i = 0; i < xs.Length; i++)
            xs[i] *= 2f;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="terrain.ts" %}
```ts
import { native, type i32 } from "@purrnet/cheetah";

export class Terrain {
    @native static scale(xs: Float32Array): void {
        for (let i: i32 = 0; i < xs.length; i++) xs[i] = xs[i]! * 2;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
A plain C++ function that takes a `TArrayView<float>`:

```cpp
#include "Containers/ArrayView.h"

static void Scale(TArrayView<float> Xs)
{
	for (float& X : Xs) X *= 2.0f;
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
`[Native]` on a static method tells Cheetah to compile it.
{% endtab %}

{% tab title="Godot" %}
It is a static function on a simulated script. It needs no mark: the build finds it where you call it.
{% endtab %}

{% tab title="Three.js" %}
`@native` on a static method tells Cheetah to compile it.
{% endtab %}
{% endtabs %}

## Call it

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Build the project with Cheetah, then call the function from ordinary game code:
{% endtab %}

{% tab title="Unreal" %}
Call it from any of your code:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
Terrain.Scale(heights);
```
{% endtab %}

{% tab title="Godot" %}
{% code title="patch.gd" %}
```gdscript
extends Node

func _ready() -> void:
    var heights := PackedFloat32Array([0.25, -2.0, 3.0])
    Simulated.native(Terrain.scale, heights)
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
Terrain.Scale(heights);
```
{% endtab %}

{% tab title="Three.js" %}
```ts
const heights = new Float32Array([0.25, -2, 3]);
Terrain.scale(heights);
```
{% endtab %}

{% tab title="Unreal" %}
```cpp
TArray<float> Heights = { 0.25f, -2.0f, 3.0f };
Scale(Heights);   // Heights is now 0.5, -4, 6
```
{% endtab %}
{% endtabs %}

The same array holds the new values as soon as the call returns.

{% tabs %}
{% tab title="Godot" %}
Name the function directly in `Simulated.native`, so the build can find it. If you call `Terrain.scale(heights)` on its own, it runs as ordinary GDScript.
{% endtab %}

{% tab title="Godot C#" %}
Call the static method directly, so the project generator can find the call. If you need a delegate, use a lambda that calls the method.
{% endtab %}

{% tab title="Three.js" %}
This needs `@purrnet/vite`. It loads the compiled WebAssembly when the module loads, so you don't have to await the call.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## What you can pass
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
- A `NativeArray<T>`. It must be alive and writable.
- A one-dimensional managed array, such as `float[]`. Cheetah pins it during the call.
- Single values, and sequential structs of supported plain values. You can return these too.
{% endtab %}

{% tab title="Godot" %}
Up to eight values of type `float`, `int`, `bool`, `PackedFloat32Array` or `PackedInt32Array`. Always write the return type.
{% endtab %}

{% tab title="Godot C#" %}
One-dimensional arrays and plain values. Cheetah pins arrays during the call.
{% endtab %}

{% tab title="Three.js" %}
`number` (a 32-bit float), `i32`, `boolean`, `Float32Array` or `Int32Array`. The page copies buffers into WebAssembly and back. One call can take up to 64 MiB, arguments included.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## What the function can do

Pass in all the data it needs. Inside, it can:

- Use arithmetic, Cheetah math and loops.
- Read and write a buffer by index.
- Return a value, or write many results into a buffer.

It can't:

- Resize or keep the buffer.
- Read or change the match.
- Call engine objects.
- Wait.
{% endtab %}
{% endtabs %}

## Make it fast

Make one call over the whole array, not one call per value. The compiler can then sometimes process several values at once (SIMD). In an optimized build, it decides whether that is safe and worthwhile for the target.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Details

- **It runs on the calling thread** and returns when it's done.
- **You need the compiled build, in the editor too.** If a method is missing or its arguments have changed, rebuild the Cheetah project. The call reports an error. It never runs the original code instead.
- **Out of range.** A read past the end gives the element's zero value. A write past the end does nothing.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
- **A `[View, Native]` method is different.** It still runs in the frame and can read the match.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot" %}
- **In a web export**, wait for the game program to load before you call a native function. The engine and Cheetah have separate WebAssembly memories, so each call copies buffers between them.
{% endtab %}
{% endtabs %}

## Next

- [Long work on another thread](workers.md): when the work can finish later.
