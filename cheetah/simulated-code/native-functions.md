---
description: Compile a function with Cheetah and call it from ordinary game code to process a buffer of values right away.
---

# Calling native functions

Sometimes you have a buffer of values to process and you need the result right away: for example, doubling the heights of a terrain patch before you upload it to a mesh. A native function is made for that. Cheetah compiles it, and you call it from your ordinary game code like any other function.

A native function runs on the calling thread and returns when it's done. It has nothing to do with the match: you can call it before a match starts, or in a project that never starts one. For long work that can finish later, use a [worker](workers.md) instead.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Unreal has no native mark, and needs none: a function that processes a buffer is ordinary C++, which Unreal compiles for you. Write it as you would any C++ function, and call it directly. Nothing needs building with Cheetah first, and the rules below about what a native function can do don't apply.
{% endhint %}
{% endtab %}
{% endtabs %}

## Writing one

Mark a static function as native. This one doubles every value in an array:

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

## Calling it

Build the project with Cheetah, then call the function from ordinary game code. The same array holds the new values as soon as the call returns.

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

{% tabs %}
{% tab title="Godot" %}
Use a static function on a simulated script, and name it directly in `Simulated.native` so the build can find it. Calling `Terrain.scale(heights)` on its own just runs it as GDScript.
{% endtab %}

{% tab title="Godot C#" %}
Call the static method directly in C#, so the project generator can intercept the call. If you need a delegate, use a lambda that calls the method.
{% endtab %}

{% tab title="Three.js" %}
Use `@purrnet/vite`. It loads the compiled WebAssembly when the module loads, so calls are synchronous.
{% endtab %}
{% endtabs %}

## What a native function can do

Keep the work self-contained and pass in all the data it needs. Inside, you can use arithmetic, Cheetah math, loops, and indexed reads and writes. You can return a value, or write many results into a buffer.

A native function can't resize or keep the buffer, reach into the match, call engine objects, or wait. A read out of range gives the element's zero value, and a write out of range has no effect.

{% tabs %}
{% tab title="Unity" %}
You can pass:

- A `NativeArray<T>`, which must be alive and writable.
- A one-dimensional managed array such as `float[]`. Cheetah pins it during the call.
- Scalars, and sequential structs of supported plain values. These can also be returned.

A `[View, Native]` method is different: it still runs in the frame and can read the match.
{% endtab %}

{% tab title="Godot" %}
Pass up to eight values of type `float`, `int`, `bool`, `PackedFloat32Array` or `PackedInt32Array`. The return type must be written out.
{% endtab %}

{% tab title="Godot C#" %}
Use one-dimensional arrays and plain values. Cheetah pins arrays during the call.
{% endtab %}

{% tab title="Three.js" %}
Use `number` (a 32-bit float), `i32`, `boolean`, `Float32Array` or `Int32Array`. The page copies buffers into WebAssembly and back, with a limit of 64 MiB per call, arguments included.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot" %}
In a web export, the engine and Cheetah use separate WebAssembly memories, and calls copy buffers between them. Wait for the game program to load before you call a native function.
{% endtab %}
{% endtabs %}

## Batch your work

Make one call over the whole array rather than one call per value. That gives the compiler a loop it can sometimes vectorize. In an optimized build, the compiler decides whether SIMD is safe and worthwhile for the target.

## Good to know

- **The compiled build is required, in the editor too.** If a method is missing or its argument layout has changed, rebuild the Cheetah project.
- **There's no silent fallback.** A call that can't find its compiled code reports an error instead of quietly running with host math.

## Next

- [Long work on another thread](workers.md): when the work can finish later.
