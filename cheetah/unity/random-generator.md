---
description: Give an object its own sequence of random numbers in simulated code in Unity, with a seed you choose.
---

# Give an object its own generator

Most objects can use [`Random.Range`](../simulated-code/random.md). Give an object its own generator when its rolls should follow a seed, such as the loot of a daily dungeon.

```csharp
using SimRandom = PurrNet.Cheetah.Builtins.Random;

public class LootChest : SimulatedIdentity
{
    public SimRandom rng;
    public int coins;

    [On<Events.EarlySpawned>]
    void Seed() => rng = new SimRandom(Random.Range(1, int.MaxValue));

    [Command, WithOwnership]
    public void Open() => coins += rng.NextInt(1, 7);   // 1 to 6
}
```

Two generators with the same seed roll the same numbers. The chest takes a random seed, so every chest is different. For the same rolls in every match, use a number you choose.

{% hint style="warning" %}
Create the generator in `[On<Events.EarlySpawned>]`. If you write `public SimRandom rng = new SimRandom(1);`, you get an `InvalidOperationException`, because Unity runs that line outside the match.
{% endhint %}

## Every roll

| Call | Gives |
|---|---|
| `rng.NextInt(min, max)` | A whole number from `min` up to, but not including, `max` |
| `rng.NextInt(max)` | The same, from 0 |
| `rng.NextInt()` | Any `int` |
| `rng.NextFloat(min, max)` | A number from `min` to `max` |
| `rng.NextFloat(max)`, `rng.NextFloat()` | A number from 0 to `max`, or to 1 |
| `rng.NextBool()` | `true` or `false` |
| `rng.NextFloat2Direction()`, `rng.NextFloat3Direction()` | A direction of length 1 |
| `rng.NextQuaternionRotation()` | A rotation |

Call these on the field. A copy (`var copy = rng;`) rolls the same numbers again, and the field doesn't move on.

## Next

* [Random numbers](../simulated-code/random.md): roll without a generator.
* [Set starting values](../simulated-code/spawning/starting-values.md): what runs before an object's first tick.
