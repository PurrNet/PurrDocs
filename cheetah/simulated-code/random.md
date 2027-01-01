---
description: Roll random numbers in simulated code and get the same rolls on every machine.
---

# Random numbers

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Use your engine's random calls in simulated code as you always do. Every machine rolls the same numbers.
{% endtab %}
{% tab title="Unreal" %}
Roll random numbers with the calls in `Match::`, such as `Match::RandRange`. Every machine rolls the same numbers.
{% endtab %}
{% endtabs %}

## Roll a number

This chest fills itself when it spawns:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Chest : SimulatedIdentity
{
    public int coins, skin;
    public bool rare;

    [On<Events.Spawned>]
    void Fill()
    {
        coins = Random.Range(5, 21);    // 5 to 20
        skin = Random.Range(0, 3);      // 0, 1 or 2
        rare = Random.value < 0.05f;    // a 5% chance
    }
}
```

These members of `UnityEngine.Random` work:

| Call | Gives |
|---|---|
| `Random.Range(min, max)` | A number from `min` to `max`. With two `int`s, `max` is left out |
| `Random.value` | A number from 0 to 1 |
| `Random.insideUnitCircle`, `insideUnitSphere`, `onUnitSphere` | A point |
| `Random.rotation`, `rotationUniform` | A rotation |
{% endtab %}
{% tab title="Godot" %}
{% code title="chest.gd" %}
```gdscript
class_name Chest
extends SimulatedIdentity

var coins := 0
var skin := 0
var rare := false


#@on(spawned)
func _fill() -> void:
	coins = randi_range(5, 20)
	skin = randi_range(0, 2)    # 0, 1 or 2
	rare = randf() < 0.05       # a 5% chance
```
{% endcode %}

`randf()`, `randi()`, `randf_range(from, to)` and `randi_range(from, to)` work.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Chest.cs" %}
```csharp
public partial class Chest : SimulatedIdentity
{
    public int Coins, Skin;
    public bool Rare;

    [On<Events.Spawned>]
    void Fill()
    {
        Coins = GD.RandRange(5, 20);
        Skin = GD.RandRange(0, 2);     // 0, 1 or 2
        Rare = GD.Randf() < 0.05f;     // a 5% chance
    }
}
```
{% endcode %}

| Call | Gives |
|---|---|
| `GD.RandRange(from, to)` | A number from `from` to `to`. With two `int`s, both can come up |
| `GD.Randf()` | A `float` from 0 up to 1 |
| `GD.Randi()` | A `uint` from 0 to 2147483647 |
| `Random.InsideUnitCircle`, `InsideUnitSphere`, `OnUnitSphere` | A point |
| `Random.Rotation` | A rotation |

`Random` is `PurrNet.Cheetah.Random`. It also has `Range`, `Value`, `NextFloat` and `NextInt`. `Random.Range(5, 21)` leaves out the 21, as in Unity.
{% endtab %}
{% tab title="Three.js" %}
{% code title="chest.ts" %}
```ts
import { Events, on, Simulated, type i32 } from "@purrnet/cheetah";

export class Chest extends Simulated {
    coins: i32 = 0;
    skin: i32 = 0;
    rare = false;

    @on(Events.Spawned) fill() {
        this.coins = Math.floor(5 + Math.random() * 16);   // 5 to 20
        this.skin = Math.floor(Math.random() * 3);         // 0, 1 or 2
        this.rare = Math.random() < 0.05;                  // a 5% chance
    }
}
```
{% endcode %}

`Math.random()` gives a number from 0 up to 1.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Chest.h" %}
```cpp
UCLASS()
class AChest : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Coins = 0;
	UPROPERTY() int32 Skin = 0;
	UPROPERTY() bool bRare = false;

	ON(Spawned) void Fill()
	{
		Coins = Match::RandRange(5, 20);
		Skin = Match::RandRange(0, 2);      // 0, 1 or 2
		bRare = Match::FRand() < 0.05f;     // a 5% chance
	}
};
```
{% endcode %}

| Call | Gives |
|---|---|
| `Match::RandRange(Min, Max)` | A whole number from `Min` to `Max` |
| `Match::FRandRange(Min, Max)` | A `float` between them |
| `Match::FRand()` | A `float` from 0 up to 1 |
| `Match::VRand()` | A direction of length 1 |

In a Blueprint, use **Match Random Integer** and **Match Random Float**.
{% endtab %}
{% endtabs %}

Each match gets a new seed, so two matches roll differently.

## Roll for an effect

{% tabs %}
{% tab title="Unity" %}
In a `[View]` or an `[On<T>, Local]` method, the same calls give each machine its own numbers. Use them for what only shows on screen, such as which of three hit sounds plays.
{% endtab %}
{% tab title="Godot" %}
In `_process` or an `@local` handler, the same calls give each machine its own numbers. Use them for what only shows on screen, such as which of three hit sounds plays.
{% endtab %}
{% tab title="Godot C#" %}
In a `[View]`, an `[On<T>, Local]` method or `_Process`, the `GD` calls give each machine its own numbers. Use them for what only shows on screen, such as which of three hit sounds plays.
{% endtab %}
{% tab title="Three.js" %}
In a `@view` or an `@on(T) @local` method, `Math.random()` gives each machine its own numbers. Use it for what only shows on screen, such as which of three hit sounds plays.
{% endtab %}
{% tab title="Unreal" %}
In `Tick` or an `ON(Event, Local)` method, use Unreal's own `FMath::RandRange`. Each machine rolls its own numbers there. Use them for what only shows on screen, such as which of three hit sounds plays.
{% endtab %}
{% endtabs %}

## Get a number from a position

To give each tile of a map its own look without storing it, hash its cell. The same cell always gives the same number:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Tile : SimulatedIdentity
{
    public Vector3Int cell;
    public int look;

    [On<Events.Spawned>]
    void Pick() => look = PurrNet.Cheetah.Math.Hash(cell) % 6;   // 0 to 5
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="tile.gd" %}
```gdscript
class_name Tile
extends SimulatedIdentity

var cell := Vector3i.ZERO
var look := 0


#@on(spawned)
func _pick() -> void:
	look = hash(cell) % 6   # 0 to 5
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Tile.cs" %}
```csharp
public partial class Tile : SimulatedIdentity
{
    public Vector3I Cell;
    public int Look;

    [On<Events.Spawned>]
    void Pick() => Look = Cell.GetHashCode() % 6;   // 0 to 5
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="tile.ts" %}
```ts
import { Events, on, Simulated, Vec2, type i32 } from "@purrnet/cheetah";

export class Tile extends Simulated {
    cell = Vec2.zero;
    look: i32 = 0;

    @on(Events.Spawned) pick() {
        this.look = this.cell.hash() % 6;   // 0 to 5
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Tile.h" %}
```cpp
UCLASS()
class ATile : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FIntVector Cell = FIntVector::ZeroValue;
	UPROPERTY() int32 Look = 0;

	ON(Spawned) void Pick() { Look = GetTypeHash(Cell) % 6; }   // 0 to 5
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Hash whole numbers. Two positions that look equal can differ a little, and then their hashes have nothing in common.

## Good to know

* **A cheater can know the next roll,** because their machine rolls it too. For secret cards or dice, see [Keep a secret safe](../multiplayer/hiding-state/keep-it-secret.md).

{% tabs %}
{% tab title="Unity" %}
* **Don't use `System.Random`** in simulated code. Its numbers aren't part of the match.
* **`HashCode.Combine` gives an error** (PCS0200), because .NET changes it every time the game starts. Write `a.GetHashCode() * 31 + b.GetHashCode()`.
* **`GetHashCode()` of a vector works too,** and gives Unity's number. It can be negative, and `% 6` of it can show stripes on a map.
{% endtab %}
{% tab title="Godot" %}
* **The match seeds itself,** so `seed()` and `randomize()` give an error in simulated code (PGD0020). So do `randfn()`, `rand_from_seed()` and `RandomNumberGenerator`.
* **`hash()` gives another number in `_process`** than in simulated code. Keep the result in a field if you show it.
{% endtab %}
{% tab title="Godot C#" %}
* **The match seeds itself,** so `GD.Seed` and `GD.Randomize` give an error in simulated code.
* **In a file with `using System;`,** write `PurrNet.Cheetah.Random` in full.
* **`GetHashCode()` gives another number in a view** than in simulated code. Keep the result in a field if you show it.
* **`HashCode.Combine` gives an error** (PCS0200). Write `a.GetHashCode() * 31 + b.GetHashCode()`.
{% endtab %}
{% tab title="Unreal" %}
* **`FMath::RandRange` and `FRandomStream` give an error** in simulated code, because each machine would roll something else.
* **`GetTypeHash` gives another number in `Tick`** than in simulated code. Keep the result in a field if you show it.
* **`HashCombine(A, B)`** puts two hashes together.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [Give an object its own generator](../unity/random-generator.md): rolls that don't change when other code rolls.
{% endtab %}
{% endtabs %}

* [Lists, maps and sets](collections.md): keep what you rolled, and pick from a list.
* [Cheating](../multiplayer/cheating.md): what players can and can't find out.
