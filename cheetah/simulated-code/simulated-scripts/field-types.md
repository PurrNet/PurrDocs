---
description: The types a shared field of a simulated script can have.
---

# What a field can hold

A shared field needs a type that every machine can store and compare exactly. With any other type, you get an error at that line.

{% tabs %}
{% tab title="Unity" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float` and the other number types, `bool`, enums (`[Flags]` too) |
| Text | `string` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color` |
| A player | `PlayerID` ([Ownership](../ownership.md)) |
| Another object | A simulated script, a `GameObject`, a `Transform`, a prefab |
| Any simulated script | `SimulatedIdentity` |
| A body or a wheel | `PurrRigidbody`, `PurrRigidbody2D`, `PurrWheelCollider` |
| An asset | A [`ScriptableObject`](../../unity/scriptable-objects.md) |
| Many of these | `List<T>`, arrays, `Dictionary<K, V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>` ([Lists, maps and sets](../collections.md)) |
| Your own types | Structs and plain classes. Both are copied like values |
| Methods | `Action`, `Func` ([C# events](../../unity/csharp-events.md#keep-a-method-in-a-field)) |

You can use their usual methods, `Mathf` and [LINQ](../../unity/linq.md).

* **Your own operators** such as `+` and `==` work on a struct. For a conversion, an indexer or `++`, write a method instead (PCS0154).
* **An array on a HUD** shows only its starting values. See [Show it on a HUD](../collections.md#show-it-on-a-hud).
{% endtab %}
{% tab title="Godot" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float`, `bool`, enums |
| Text | `String` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector2i`, `Vector3i`, `Quaternion`, `Color` |
| Boxes | `Rect2`, `Rect2i`, `AABB` |
| Another node | The class of a simulated node |
| Any simulated node | `SimulatedIdentity` |
| Many of these | Typed arrays (`Array[Player]`), `PackedInt32Array`, `PackedFloat32Array`, `PackedVector2Array`, `PackedVector3Array`, `PackedColorArray`, typed dictionaries (`Dictionary[String, int]`) ([Lists, maps and sets](../collections.md)) |
| Your own types | A `class Slot:` inside a simulated script |

You can use their usual methods, and a node's `translate`, `rotate_y`, `look_at` and the others.

* **An enum as a number:** where a function takes or returns an `int`, write `int(ZoneKind.REPAIR)`.
* **A `const`** can hold one of these values, a typed array or a typed dictionary. To change its contents, change a copy (`COSTS.duplicate()`).

## Numbers have 32 bits

Godot's own `int` and `float` have 64 bits. In a simulated script they have 32:

| You write | What you get |
|---|---|
| An `int` that grows past 2147483647 | It wraps around to a negative number |
| `3000000000` or `1 << 40` | An error (PGD0103). Use a `float` or smaller units |
| A `float` | About 7 digits: `16777217.0` becomes `16777216.0` |
| An `int` divided by 0 | `0` |
{% endtab %}
{% tab title="Godot C#" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float` and the other number types, `bool`, enums |
| Text | `string` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector4`, `Vector2I`, `Vector3I`, `Quaternion`, `Color`, `Rect2` |
| A player | `PlayerID` ([Ownership](../ownership.md)) |
| Another node | The class of a simulated node |
| Any simulated node | `SimulatedIdentity` |
| Many of these | `List<T>`, arrays, `Dictionary<K, V>`, `HashSet<T>` ([Lists, maps and sets](../collections.md)) |
| Your own types | Structs, and plain classes in a list |
| Methods | `Action`, `Func` ([C# events](../../godot-csharp/csharp-events.md)) |

You can use their usual methods, `Mathf` and [LINQ](../../godot-csharp/linq.md).

* **A `Basis` or a `Transform`** can't be stored in a field or a variable (PCS0510). Store the `Quaternion` and the `Position`. Reading `Basis.Z` and `Transform.Basis * direction` works.
* **Your own operators** such as `+` and `==` work on a struct. For a conversion, an indexer or `++`, write a method instead (PCS0154).
{% endtab %}
{% tab title="Three.js" %}
| Kind | Types |
|---|---|
| Numbers and flags | `number` (a 32-bit float), `i32` for whole numbers, `boolean`, `const enum` |
| Text | `string` ([Text and numbers](../text.md)) |
| Places | `Vec2`, `Vec3`, `Quat`. Their methods return a new value and never change the old one |
| A player | `PlayerID` ([Ownership](../ownership.md)) |
| Another object | A simulated class, such as `Enemy \| null` |
| Any simulated object | `Simulated \| null` |
| Many of these | `T[]`, `Map<K, V>`, `Set<T>` ([Lists, maps and sets](../collections.md)) |
| Your own types | A small class with its methods: `brain = new Machine()` |

* **From a float to an `i32`:** use `Math.floor`, `Math.ceil`, `Math.round` or `Math.trunc`. Dividing two `i32`s gives a float.
* **For a remainder,** give the variable a type. After `const gate: i32 = Math.floor(this.age / 120)` you can write `gate % 2`.
* **A field of an object that may be `null`** needs a fallback before you store it: `this.target?.hp ?? 0`.

## Numbers have 32 bits

JavaScript's numbers have 64 bits. In a simulated class they have 32:

| You write | What you get |
|---|---|
| An `i32` that grows past 2147483647 | It wraps around to a negative number |
| A `number` | About 7 digits |
| `a % b` or `Math.trunc(a / b)` where the `i32` `b` is 0 | `0` |
{% endtab %}
{% tab title="Unreal" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int32`, `int64`, `uint8`, `float`, `double`, `bool`, `UENUM`s |
| Text | `FString` ([Text and numbers](../text.md)) |
| Places and colors | `FVector`, `FVector2D`, `FIntVector`, `FRotator`, `FQuat`, `FLinearColor`, `FColor` |
| A player | `FPlayerID` ([Ownership](../ownership.md)) |
| Another Actor | `TObjectPtr<AHero>` or `AHero*` |
| Any Actor of the level | `AActor`, `ATargetPoint` and others, for their place, tags and collision |
| A simulated component | A pointer to it |
| What to spawn | A `TSubclassOf` of a simulated class ([Spawning](../spawning.md)) |
| An asset | A pointer to a data asset |
| Many of these | `TArray`, `TMap`, `TSet` ([Lists, maps and sets](../collections.md)) |
| Your own types | `USTRUCT`s. They are copied like values |
| A method that waits | `FMatchTask` ([Waiting](../waiting-and-timers.md)) |

You can use their usual methods and `FMath`'s functions.

* **Vectors have 32-bit parts** in the match, so a sum of an `FVector`'s parts keeps about 7 digits. For more, store the parts in `double` fields.
* **An `int32` wraps around** past 2147483647. Set from a `float`, it drops the fraction.
* **A `uint32`** is only for masks and colors. For sums, use an `int64` (PUE0004).
* **C arrays** don't work. Use a `TArray`.
* **An `#if`** can test numbers, your own `#define`s and `WITH_EDITOR`. A platform macro such as `PLATFORM_WINDOWS` gives an error (PUE0002), because players' machines would run different matches.
{% endtab %}
{% endtabs %}

## Next

* [Lists, maps and sets](../collections.md): hold many values in one field.
* [Simulated scripts](../simulated-scripts.md): shared and local fields.
