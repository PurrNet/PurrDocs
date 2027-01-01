---
description: Look up how Purr does events, commands, lists, numbers, text, errors, waiting and namespaces, and what C# has that Purr leaves out.
---

# More about Purr

[The Purr language](../purr-language.md) has a whole small game and the main differences from C#. This page is for looking things up.

## Reach another entity

A system changes its own entity. To read another one, take the `World`:

{% code title="turret.purr" %}
```c
component Health
{
    int value = 100;
}

component Turret
{
    Entity target;
}

event Hit
{
    int damage;
}

system Fire(Turret turret, World world)
{
    if (world.TryGet<Health>(turret.target, out var health)
        && health.value > 0)
        turret.target.Send(Hit { damage = 10 });
}

event(Hit hit) TakeHit(mut Health health)
{
    health.value -= hit.damage;
    if (health.value <= 0) this.Destroy();
}
```
{% endcode %}

An `Entity` can point at something that was destroyed. `TryGet` is then false, and `world.Exists(target)` too.

To go through many entities, take a `query`. Its rows can only be read, so send an event to change one:

```c
event Quake
{
    int damage;
}

event(Quake quake) Shake(query (Health health) all)
{
    foreach (var row in all)
        if (row.health.value > 0)
            row.entity.Send(Hit { damage = quake.damage });
}
```

`entity.Send` runs the handlers of that entity. `Send(RoundStarted { })` alone is for the whole match.

## Take a command from the UI

Your engine sends commands, and match code decides what they do:

```c
component Name
{
    string value;
}

command(string text) Rename(Owner owner, mut Name name, PlayerID sender)
{
    if (sender == owner.player) name.value = text;
}
```

## Wait, and return errors

An `async` function waits in the match's time. Functions have no `this`, so pass the entity. The wait ends early if the entity that started it is destroyed:

```c
component Bomb
{
    float fuse = 3;
}

event(EarlySpawned) Arm(Bomb bomb)
{
    Explode(this, bomb.fuse);
}

async void Explode(Entity bomb, float seconds)
{
    await Wait.Seconds(seconds);
    bomb.Destroy();
}
```

Nothing throws. A function that can go wrong says so with `fails`, and the caller picks what happens:

```c
enum LevelError { Empty, TooLong }

int ParseLevel(string text) fails LevelError
{
    if (text == "") fail LevelError.Empty;
    if (text.length > 2) fail LevelError.TooLong;
    return text.length;
}

int LevelOrOne(string text)
{
    return ParseLevel(text) ?? 1;
}
```

## Values

| Type | What to know |
| --- | --- |
| `int`, `long`, `byte` | A whole number too big for its type wraps around. `5 / 2` is 2 |
| `float`, `double` | `0.5` is a `float`, `0.5d` is a `double`. Results are the same on every computer |
| `float2`, `float3`, `quaternion`, `int2` | `float3(0, 1, 0)`, without `new` |
| `string` | `$"{seconds:F2}"` for a format, `name.length` for the length |
| `List<int>` | `[1, 2, 3]`, with `count`, `Add`, `Remove` and `Contains` |
| `Map<string, int>` | `["gold": 5]`, with `count`, `Has`, `TryGet` and `Remove` |
| `Set<int>` | `[1, 2]`, with `count`, `Add`, `Has` and `Remove` |
| `int[4]` | Always four numbers, inside the component |
| `int?` | A number or `null`. Only a type with `?` can be `null` |
| `Random` | A field of a component. `random.NextInt(6)` gives 0 to 5 |

* **Everything is copied, lists and maps too.** After `mut var copy = list;`, a change to `copy` leaves `list` alone.
* **Bad reads give zero.** That is what you get for an index past the end, a key that isn't in a map, and a division of whole numbers by zero.

## Files, namespaces and order

* A game is every `.purr` file in its folder. No file imports another.
* `namespace Combat;` at the top puts a file in a namespace. `using Combat;` brings its names in.
* Systems run in the order they're written, and files in the order of their paths. `[After(Walk)]` or `[Before(Walk)]` above a system changes that.
* `settings { title = "Arena"; tickRate = 30; }` holds the match's settings.

## What isn't there

Purr has no classes, interfaces, inheritance, exceptions, `static`, `private`, `do while` or LINQ. Structs can have methods and operators.

## Next

* [Share simulation code between games](../multiplayer/shared-libraries.md): what a library can have.
* [Ask on Discord](https://discord.gg/NP9tP9Qx9R) if something in Purr isn't clear.
