---
description: The types a shared field of a simulated script can have.
---

# What a field can hold

A shared field must be something every machine can store and compare exactly. If a type doesn't fit, you get an error at that line.

{% tabs %}
{% tab title="Unity" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float` and the others, `bool`, enums |
| Text | `string` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color` |
| A player | `PlayerID` ([Ownership](../ownership.md)). Add `using PurrNet;` |
| Another object | A simulated script, a `GameObject`, a `Transform`, a prefab |
| An asset | A [`ScriptableObject`](../../unity/scriptable-objects.md) |
| Many of these | `List<T>`, arrays, `Dictionary<K, V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>` ([Lists, maps and sets](../collections.md)) |
| Your own | Structs and plain classes, kept as values |
| Code | `Action` and `Func` ([C# events](../events/csharp-events.md)) |

Their usual methods work, and so do `Mathf` and [LINQ](../../unity/linq.md).

**An array in a HUD?** Plain C# sees only its starting value. See [Reading collections from a HUD or a view](../collections.md#reading-collections-from-a-hud-or-a-view).
{% endtab %}
{% tab title="Godot" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float`, `bool`, enums |
| Text | `String` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector2i`, `Vector3i`, `Quaternion`, `Color` |
| Another node | A simulated node |
| Many of these | Typed arrays (`Array[Player]`), `Packed*Array`s, typed dictionaries (`Dictionary[String, int]`) ([Lists, maps and sets](../collections.md)) |

Their usual methods work, and so do a node's `translate`, `rotate_y`, `look_at` and the others.

**An enum as a number?** Where a function takes or returns an `int`, write `int(ZoneKind.REPAIR)`.
{% endtab %}
{% tab title="Godot C#" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int`, `float` and the others, `bool`, enums |
| Text | `string` ([Text and numbers](../text.md)) |
| Places and colors | `Vector2`, `Vector3`, `Vector4`, `Vector2I`, `Vector3I`, `Quaternion`, `Basis`, `Color`, `Rect2` |
| A player | `PlayerID` ([Ownership](../ownership.md)) |
| Another node | A simulated node |
| Many of these | `List<T>`, arrays, `Dictionary<K, V>`, `HashSet<T>` ([Lists, maps and sets](../collections.md)) |

Their usual methods work, and so do `Mathf` and [LINQ](../../godot-csharp/linq.md).

**To rotate an offset,** use the quaternion: `Quaternion * new Vector3(0f, -0.45f, 0f)`. Multiplying the whole `Basis` gives an error (PCS0510). Reading one axis, such as `Basis.Z`, works.
{% endtab %}
{% tab title="Three.js" %}
| Kind | Types |
|---|---|
| Numbers and flags | `number` (a 32-bit float), `i32` for whole numbers, `boolean`, `const enum` |
| Text | `string` ([Text and numbers](../text.md)) |
| Places | `Vec2`, `Vec3`, `Quat`. They never change in place: each method gives a new one |
| A player | `PlayerID` ([Ownership](../ownership.md)) |
| Another object | A simulated object, such as `Enemy \| null` |
| Many of these | `T[]`, `Map<K, V>`, `Set<T>` ([Lists, maps and sets](../collections.md)) |

**Whole numbers.** Dividing two `i32`s gives a float. To put a float in an `i32`, use `Math.floor`, `Math.ceil`, `Math.round` or `Math.trunc`. For a remainder, give the local a type: `const gate: i32 = Math.floor(this.age / 120)` lets you use `gate % 2`.
{% endtab %}
{% tab title="Unreal" %}
| Kind | Types |
|---|---|
| Numbers and flags | `int32`, `int64`, `uint8`, `float`, `double`, `bool`, `UENUM`s |
| Text | `FString` ([Text and numbers](../text.md)) |
| Places | `FVector`, `FVector2D`, `FRotator`, `FQuat` |
| A player | `FPlayerID` ([Ownership](../ownership.md)) |
| Another Actor | `TObjectPtr<AHero>` or `AHero*` |
| What to spawn | A `TSubclassOf` of a simulated class ([Spawning](../spawning.md)) |
| Many of these | `TArray`, `TMap`, `TSet` ([Lists, maps and sets](../collections.md)) |
| Your own | `USTRUCT`s, kept as values |

Their usual methods work, and so do `FMath`'s functions.

* **Vectors are 32-bit in the match.** A 64-bit `FVector` is rounded as it enters.
* **Numbers behave as in C++.** An `int32` set from a `float` drops the fraction, and a `uint8` wraps.
* **No C arrays.** Write `TArray`.
{% endtab %}
{% endtabs %}

## Next

* [Lists, maps and sets](../collections.md): hold many values in one field.
* [Simulated scripts](../simulated-scripts.md): shared and local fields.
