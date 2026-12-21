---
description: Roll random numbers in simulated code with your engine's usual calls, and get the same rolls on every machine.
---

# Random numbers

Every machine has to roll the same numbers, or the match would drift apart the first time something random happens. You don't need anything special for that. In simulated code, your engine's usual random calls give the match's numbers: every machine rolls the same values, and a rollback replays the same values again.

The server seeds each match as it starts, so two separate matches can roll differently.

## Rolling in simulated code

This wanderer picks a random spot in the arena, a random kind and a 5% chance of a bonus every tick:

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

## Which calls roll the match's numbers

{% tabs %}
{% tab title="Unity" %}
These `UnityEngine.Random` members roll the match's numbers:

- `Random.Range(float min, float max)`
- `Random.Range(int min, int max)`, which leaves out `max`, as Unity's does
- `Random.value`, from 0 to 1
- `Random.insideUnitCircle`, `Random.insideUnitSphere` and `Random.onUnitSphere`
- `Random.rotation` and `Random.rotationUniform`

Nothing in `PurrNet.Cheetah` is named `Random`, so write `Random` as you would in any Unity script.

Never call `System.Random` in simulated code: its seed and its state live outside the match.
{% endtab %}

{% tab title="Godot" %}
`randf()`, `randi()`, `randf_range(from, to)` and `randi_range(from, to)` roll the match's numbers.

`randomize()`, `seed()`, `randfn()`, `rand_from_seed()` and `RandomNumberGenerator` are refused in simulated code (`PGD0020`): the match seeds itself.
{% endtab %}

{% tab title="Godot C#" %}
`GD.Randf()`, `GD.Randi()` and `GD.RandRange(from, to)` roll the match's numbers:

- `GD.Randf()` gives a `float` from 0 up to 1.
- `GD.RandRange(from, to)` with two `double`s gives a `double` between them.
- `GD.RandRange(from, to)` with two `int`s gives a value from `from` to `to`, both ends included, either way round, each value equally likely, as Godot's does. `GD.RandRange(1, 6)` rolls a die, and `GD.RandRange(int.MinValue, int.MaxValue)` can give either end.
- `GD.Randi()` gives any non-negative `int`.

`PurrNet.Cheetah.Random` rolls the same numbers in Unity's spelling:

- `Random.NextFloat()` gives 0 up to 1.
- `Random.NextInt()` gives any non-negative `int`.
- `Random.Range(min, max)` with two `float`s gives a value between them.
- `Random.Range(min, max)` with two `int`s gives `min` up to `max`, with `max` left out, as Unity's `Random.Range` does: `Random.Range(10, 20)` gives 10 to 19.

Write `PurrNet.Cheetah.Random` in full in a file that has `using System;`, because `System.Random` is a different class.

`GD.Seed` and `GD.Randomize` are refused in simulated code, as is any other `GD` call except `GD.Print`, with the calls to use instead. The match seeds its rolls as it starts, and each roll depends on the tick, the object and the method it's in, so the order in which machines run things can't change it. A generator of your own (an xorshift in a field) works too, but there's no need.
{% endtab %}

{% tab title="Three.js" %}
`Math.random()` rolls the match's numbers, from 0 up to 1.
{% endtab %}

{% tab title="Unreal" %}
In simulated C++, the match's numbers come from the `Match` namespace, in Unreal's own names:

- `Match::RandRange(Min, Max)`: a whole number from `Min` to `Max`, both included.
- `Match::FRandRange(Min, Max)`: a `float` between them.
- `Match::FRand()`: a `float` from 0 to 1.
- `Match::VRand()`: a direction, an `FVector` of length 1.

In a simulated Blueprint graph, use **Match Random Integer** and **Match Random Float**, under **Cheetah > Match**.

Unreal's own `FMath::Rand`, `FMath::RandRange`, `FMath::FRandRange`, `FMath::FRand` and `FMath::VRand` roll differently on each machine, so simulated code can't call them. Each is refused with the `Match::` call to write instead.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A generator of an object's own

Sometimes an object should roll its own sequence, kept in a field: loot, for example, or an AI whose rolls shouldn't change when other code rolls. Use `PurrNet.Cheetah.Builtins.Random` for that:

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
Seed the generator in `[On<Events.EarlySpawned>]`, never in the field's initializer. Unity runs a field's initializer as plain C# while it creates the component, outside the match, where a generator can't be made: `public SimRandom rng = new SimRandom(1);` throws an `InvalidOperationException`. `[On<Events.EarlySpawned>]` runs in the match, once, before the object's first tick.
{% endhint %}

Generators with the same seed roll the same numbers. Seed each one from the match's own `Random.Range`, as above, or with a number you chose if the rolls should be the same in every match.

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

Each call moves the generator on, so call it on the field itself (`rng.NextInt(6)`). A copy (`var r = rng;`) rolls the same numbers again, and the field stays where it was.
{% endtab %}
{% endtabs %}

## Random numbers in this machine's code

In this machine's code, the same calls are the engine's own, and each machine rolls its own numbers. Use them for things that only show, such as a particle's jitter or which of three hit sounds plays. This machine's code is:

{% tabs %}
{% tab title="Unity" %}
A `[View]` method, a method marked `[On<T>, Local]`, or a `View(() => ...)` lambda.
{% endtab %}

{% tab title="Godot" %}
`_process`, or a function connected with `Simulated.local(<signal>, fn)` in `_ready`.
{% endtab %}

{% tab title="Godot C#" %}
A `[View]` method (or an unmarked `_Process`), a method marked `[On<T>, Local]`, or a `View(() => ...)` lambda.
{% endtab %}

{% tab title="Three.js" %}
A `@view` method, a method marked `@on(T) @local`, or a `View(() => ...)` lambda.
{% endtab %}

{% tab title="Unreal" %}
`Tick`, `BeginPlay`, a method marked `ON(Event, Local) UFUNCTION()`, or a `VIEW_CALL()` method. There, Unreal's own `FMath::RandRange` and the rest are fine.
{% endtab %}
{% endtabs %}

See [What only this machine shows](views.md) for more about this machine's code.

## Good to know

- **Guests can replay the rolls.** A guest can work out the same rolls the match makes. To keep a deal of cards private, keep both the deal and what it is rolled from off the guest. See [Hiding state from players](../multiplayer/hiding-state.md#predicting-without-a-secret).
- **Testing random calls with the world hash.** The world hash covers the match's state. If the game never uses the match seed (no rolls, no seed reads and no generator fields in match state), the seed is left out of that state, and two solo runs with the same build, starting state and inputs can have identical hashes at the same tick. To test your random calls, record the rolls themselves. Don't rely on a single roll, either: one roll can come out the same even with different seeds.

## Next

- [Lists, maps and sets](collections.md): keeping the results in match state.
- [Hiding state from players](../multiplayer/hiding-state.md): keeping secrets such as a hand of cards.
