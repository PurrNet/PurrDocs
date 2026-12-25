---
description: Roll random numbers in simulated code and get the same rolls on every machine.
---

# Random numbers

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
In simulated code (code that is part of the match), random calls give the same numbers on every machine. You write them the way you usually do in your engine.
{% endtab %}

{% tab title="Unreal" %}
In simulated code (code that is part of the match), the random calls of the `Match` namespace give the same numbers on every machine. They have Unreal's own names, such as `Match::RandRange`.
{% endtab %}
{% endtabs %}

## Roll a number

This wanderer picks a random spot in the arena, a random kind and a 5% chance of a bonus, every *tick* (a fixed step of the match's time):

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Wanderer : SimulatedIdentity
{
    public float arenaHalfSize = 8f;
    public Vector3 target;
    public int kind;
    public bool bonus;

    [Simulate]
    void Pick()
    {
        target = new Vector3(Random.Range(-arenaHalfSize, arenaHalfSize), 0, Random.Range(-arenaHalfSize, arenaHalfSize));
        kind = Random.Range(0, 3);        // 0, 1 or 2: the int form leaves out its max, as Unity's does
        bonus = Random.value < 0.05f;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="wanderer.gd" %}
```gdscript
class_name Wanderer
extends SimulatedIdentity

@export var arena_half_size := 8.0
var target := Vector3.ZERO
var kind := 0
var bonus := false


func _ready() -> void:
	Simulated.on(tick, _pick)


func _pick(_delta: float) -> void:
	target = Vector3(randf_range(-arena_half_size, arena_half_size), 0.0, randf_range(-arena_half_size, arena_half_size))
	kind = randi_range(0, 2)          # 0, 1 or 2: both ends in, as Godot's
	bonus = randf() < 0.05
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Wanderer.cs" %}
```csharp
public partial class Wanderer : SimulatedIdentity
{
    [Export] public float ArenaHalfSize = 8f;
    public Vector3 Target;
    public int Kind;
    public bool Bonus;

    [Simulate]
    void Pick()
    {
        float x = (float)GD.RandRange(-ArenaHalfSize, ArenaHalfSize);
        float z = (float)GD.RandRange(-ArenaHalfSize, ArenaHalfSize);
        Target = new Vector3(x, 0, z);
        Kind = GD.RandRange(0, 2);        // 0, 1 or 2: both ends in, as Godot's
        Bonus = GD.Randf() < 0.05f;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { simulate, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export class Wanderer extends Simulated {
    arenaHalfSize = 8;
    target = Vec3.zero;
    kind: i32 = 0;
    bonus = false;

    @simulate pick() {
        const h = this.arenaHalfSize;
        this.target = new Vec3((Math.random() * 2 - 1) * h, 0, (Math.random() * 2 - 1) * h);
        this.kind = Math.floor(Math.random() * 3);   // 0, 1 or 2
        this.bonus = Math.random() < 0.05;
    }
}
```
{% endtab %}

{% tab title="Unreal" %}
Unreal's units are centimeters and Z is up, so the spot is on X and Y:

```cpp
UCLASS()
class AWanderer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float ArenaHalfSize = 800;
	UPROPERTY() FVector Target = FVector::ZeroVector;
	UPROPERTY() int32 Kind = 0;
	UPROPERTY() bool bBonus = false;

	SIMULATE() void Pick();
};

void AWanderer::Pick()
{
	Target = FVector(Match::FRandRange(-ArenaHalfSize, ArenaHalfSize), Match::FRandRange(-ArenaHalfSize, ArenaHalfSize), 0);
	Kind = Match::RandRange(0, 2);        // 0, 1 or 2: both ends in, as Unreal's FMath::RandRange
	bBonus = Match::FRand() < 0.05f;
}
```
{% endtab %}
{% endtabs %}

The server picks a new seed when each match starts, so two matches can roll differently.

## Choose a call

{% tabs %}
{% tab title="Unity" %}
Use these members of `UnityEngine.Random`:

| Call | Gives |
|---|---|
| `Random.Range(float min, float max)` | A number from `min` to `max` |
| `Random.Range(int min, int max)` | A whole number from `min` up to, but not including, `max`, as in Unity |
| `Random.value` | A number from 0 to 1 |
| `Random.insideUnitCircle`, `Random.insideUnitSphere`, `Random.onUnitSphere` | A random point |
| `Random.rotation`, `Random.rotationUniform` | A random rotation |

Never call `System.Random` in simulated code: its seed and its state are not part of the match.

Nothing in `PurrNet.Cheetah` is named `Random`, so `Random` means Unity's, as in any script.
{% endtab %}

{% tab title="Godot" %}
Use `randf()`, `randi()`, `randf_range(from, to)` and `randi_range(from, to)`.

You don't need to call `randomize()`: the match seeds itself.
{% endtab %}

{% tab title="Godot C#" %}
| Call | Gives |
|---|---|
| `GD.Randf()` | A `float` from 0 up to 1 |
| `GD.RandRange(from, to)` with two `double`s | A `double` between them |
| `GD.RandRange(from, to)` with two `int`s | A whole number from `from` to `to`, both included. `GD.RandRange(1, 6)` rolls a die |
| `GD.Randi()` | Any non-negative `int` |

You can also use `PurrNet.Cheetah.Random`, which has Unity's spelling and rolls the same numbers:

| Call | Gives |
|---|---|
| `Random.NextFloat()` | A number from 0 up to 1 |
| `Random.NextInt()` | Any non-negative `int` |
| `Random.Range(min, max)` with two `float`s | A number between them |
| `Random.Range(min, max)` with two `int`s | A whole number from `min` up to, but not including, `max`. `Random.Range(10, 20)` gives 10 to 19 |

In a file that has `using System;`, write `PurrNet.Cheetah.Random` in full. `System.Random` is a different class.
{% endtab %}

{% tab title="Three.js" %}
`Math.random()` gives a number from 0 up to 1.
{% endtab %}

{% tab title="Unreal" %}
In simulated C++, use the `Match` namespace:

| Call | Gives |
|---|---|
| `Match::RandRange(Min, Max)` | A whole number from `Min` to `Max`, both included |
| `Match::FRandRange(Min, Max)` | A `float` between them |
| `Match::FRand()` | A `float` from 0 to 1 |
| `Match::VRand()` | A direction, an `FVector` of length 1 |

In a simulated Blueprint graph, use **Match Random Integer** and **Match Random Float**, under **Cheetah > Match**.
{% endtab %}
{% endtabs %}

## Roll numbers for effects

Some random things only show on screen, such as a particle's jitter or which of three hit sounds plays. Roll those in local code (code that runs only on this machine). There, the same calls are the engine's own, and each machine rolls its own numbers.

Local code is:

{% tabs %}
{% tab title="Unity" %}
- A `[View]` method.
- A method marked `[On<T>, Local]`.
- A `View(() => ...)` lambda.
{% endtab %}

{% tab title="Godot" %}
- `_process`.
- A function connected with `Simulated.local(<signal>, fn)` in `_ready`.
{% endtab %}

{% tab title="Godot C#" %}
- A `[View]` method, or an unmarked `_Process`.
- A method marked `[On<T>, Local]`.
- A `View(() => ...)` lambda.
{% endtab %}

{% tab title="Three.js" %}
- A `@view` method.
- A method marked `@on(T) @local`.
- A `View(() => ...)` lambda.
{% endtab %}

{% tab title="Unreal" %}
- `Tick` and `BeginPlay`.
- A method marked `ON(Event, Local) UFUNCTION()`.
- A `VIEW_CALL()` method.

There, use Unreal's own `FMath::RandRange` and the rest.
{% endtab %}
{% endtabs %}

See [Showing the match on screen](views.md).

{% tabs %}
{% tab title="Unity" %}
## Give an object its own generator

Sometimes an object should roll its own sequence. Loot is one example. Another is an AI whose rolls shouldn't change when other code rolls. Keep a `PurrNet.Cheetah.Builtins.Random` in a field:

```csharp
using SimRandom = PurrNet.Cheetah.Builtins.Random;

public class LootChest : SimulatedIdentity
{
    public SimRandom rng;   // no `= new SimRandom(1)` here: see below
    public int coins;
    public float bonus;

    [On<Events.EarlySpawned>]
    void Seed()
    {
        rng = new SimRandom(Random.Range(1, int.MaxValue)); // a seed of its own, the same on every machine
    }

    [Command, WithOwnership]
    public void Open()
    {
        coins += rng.NextInt(1, 7);          // 1 to 6
        bonus = rng.NextFloat(0.5f, 1.5f);
    }
}
```

{% hint style="warning" %}
Create the generator in `[On<Events.EarlySpawned>]`, not in the field's initializer. That handler runs in the match, once, before the object's first tick. An initializer runs outside the match, so `public SimRandom rng = new SimRandom(1);` throws an `InvalidOperationException`.
{% endhint %}

Generators with the same seed roll the same numbers. Seed each one from `Random.Range`, as above. If the rolls should be the same in every match, use a number you chose.

| Call | Gives |
|---|---|
| `rng.NextInt(min, max)` | A whole number from `min` up to, but not including, `max` |
| `rng.NextInt(max)` | The same, from 0 |
| `rng.NextInt()` | Any `int` |
| `rng.NextFloat(min, max)` | A number from `min` to `max` |
| `rng.NextFloat(max)`, `rng.NextFloat()` | A number from 0 to `max`, or from 0 to 1 |
| `rng.NextBool()` | `true` or `false` |
| `rng.NextFloat2Direction()`, `rng.NextFloat3Direction()` | A direction of length 1 |
| `rng.NextQuaternionRotation()` | A rotation |

Call these on the field itself (`rng.NextInt(6)`), because each call moves the generator on. A copy (`var r = rng;`) rolls the same numbers again and leaves the field where it was.
{% endtab %}
{% endtabs %}

## Details

- **Rollback.** When the match goes back and replays, it rolls the same values again.
- **Guests can work out the rolls.** A guest can compute the same rolls the match makes. To keep a deal of cards private, keep both the deal and what it is rolled from off the guest. See [Hiding state from players](../multiplayer/hiding-state.md#predicting-without-a-secret).

{% tabs %}
{% tab title="Godot C#" %}
- **Order doesn't matter.** Each roll depends on the tick, the object and the method it's in. The order in which machines run things can't change it.
- **Both ends work.** `GD.RandRange` with two `int`s takes them either way round, and each value is equally likely. `GD.RandRange(int.MinValue, int.MaxValue)` can give either end.
- **Your own generator.** A generator you write yourself, such as an xorshift in a field, works too. You don't need one.
{% endtab %}
{% endtabs %}

### Test your random calls

To test random calls, record the rolls themselves. Don't compare world hashes, and don't rely on a single roll: one roll can be the same even with different seeds.

The world hash covers the match's state. That includes the match seed only if the game uses it, through rolls, seed reads or generator fields. In a game that never uses the seed, two solo runs with the same build, starting state and inputs can have the same hash at the same tick.

{% tabs %}
{% tab title="Godot" %}
## If you get an error

`randomize()`, `seed()`, `randfn()`, `rand_from_seed()` and `RandomNumberGenerator` give an error in simulated code (`PGD0020`). Use the four calls above.
{% endtab %}

{% tab title="Godot C#" %}
## If you get an error

`GD.Seed` and `GD.Randomize` give an error in simulated code, because the match seeds itself. So does any other `GD` call except the random calls above and `GD.Print`. The error names the calls to use.
{% endtab %}

{% tab title="Unreal" %}
## If you get an error

`FMath::Rand`, `FMath::RandRange`, `FMath::FRandRange`, `FMath::FRand` and `FMath::VRand` give an error in simulated code, because they roll differently on each machine. The error names the `Match::` call to write.
{% endtab %}
{% endtabs %}

## Next

- [Lists, maps and sets](collections.md): keep the results in the match.
- [Hiding state from players](../multiplayer/hiding-state.md): keep secrets, such as a hand of cards.
