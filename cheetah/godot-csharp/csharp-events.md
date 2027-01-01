---
description: Use C# events with += and -= between simulated scripts in Godot C#.
---

# C# events

Your simulated scripts can use C# events to talk to each other. A raise calls the subscribed methods right there, on every machine.

An enemy raises `Died` when it runs out of health:

{% code title="Enemy.cs" %}
```csharp
using System;

public partial class Enemy : SimulatedIdentity
{
    public int Hp = 10;
    public event Action<Enemy> Died;

    public void TakeDamage(int amount)
    {
        if (Hp <= 0) return;
        Hp -= amount;
        if (Hp <= 0) Died?.Invoke(this);
    }
}
```
{% endcode %}

Another script subscribes when it spawns, and counts the kills:

{% code title="Arena.cs" %}
```csharp
public partial class Arena : SimulatedIdentity
{
    [Export] public Enemy Enemy;
    public int Kills;

    [On<Events.Spawned>]
    void Listen() => Enemy.Died += Count;

    void Count(Enemy dead) => Kills++;
}
```
{% endcode %}

Subscribe with `+=` and unsubscribe with `-=` in simulated code: a `[Simulate]`, `[On<T>]` or `[Command]` method, or a method they call.

## C# event or `Send`?

| | C# event | [`Send`](../simulated-code/events.md) |
|---|---|---|
| Who gets it | Every method you subscribed | One node, or everyone with `Match.Send` |
| When the methods run | Right there, in the middle of your method | At the end of the tick |

## Good to know

* **A destroyed node's methods aren't called anymore,** so you don't have to unsubscribe them.
* **A player who joins later** has the same subscriptions as everyone else.

## Next

* [Events](../simulated-code/events.md): send your own event, or listen to Cheetah's.
* [Show the match on screen](../simulated-code/views.md): react to an event with a sound or an effect.
