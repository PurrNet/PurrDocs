---
description: Use C# events, UnityEvents, Inspector listeners, lambdas and Action or Func fields between simulated scripts in Unity.
---

# C# events, UnityEvents and delegates

Your simulated scripts can keep using C# events, `UnityEvent`s and delegates to talk to each other. A raise calls the subscribed methods right there, on every machine.

## Use a C# event

An enemy raises `Died` when it runs out of health:

```csharp
using System;

public partial class Enemy : SimulatedIdentity
{
    public int hp = 10;
    public event Action<Enemy> Died;

    public void TakeDamage(int amount)
    {
        if (hp <= 0) return;
        hp -= amount;
        if (hp <= 0) Died?.Invoke(this);
    }
}
```

The class that raises an event has to be `partial`. Another script counts the kills:

```csharp
public class Arena : SimulatedIdentity
{
    public Enemy enemy;
    public int kills;

    [On<Events.Spawned>]
    void Listen() => enemy.Died += Count;

    void Count(Enemy dead) => kills++;
}
```

Subscribe with `+=` and unsubscribe with `-=` in simulated code: a `[Simulate]`, `[On<T>]` or `[Command]` method, or a method they call.

A HUD or another plain script can subscribe to the same event as usual. Its method runs once the tick is done on that machine.

## Use a UnityEvent

`UnityEvent` and `UnityEvent<T>` work the same way. This pressure plate opens a gate:

```csharp
using UnityEngine.Events;

public partial class Plate : SimulatedIdentity
{
    public UnityEvent onPressed;

    [On<Events.Touched>]
    void OnTriggerEnter(Collider other) => onPressed.Invoke();
}
```

```csharp
public class Gate : SimulatedIdentity
{
    public Plate plate;
    public bool open;

    [On<Events.Spawned>]
    void Listen() => plate.onPressed.AddListener(Open);

    public void Open() => open = true;
}
```

You can also set the listener in the Inspector. Drag the gate onto the plate's `onPressed`, choose `Gate.Open`, and save the scene or the prefab.

{% hint style="warning" %}
**Commit the `PurrListeners.g.cs` files.** Cheetah writes one next to a script that has Inspector listeners, and a build server needs it.
{% endhint %}

A Button's `onClick` is different, because the click happens on one machine. Have its listener call a [command](../simulated-code/commands.md).

## Subscribe a lambda

```csharp
[On<Events.Spawned>]
void Listen()
{
    int reward = 5 + bonus;
    enemy.Died += dead => coins += reward;
}
```

A lambda keeps the value a local has when you subscribe, so that local can't change later (PCS0580). If you want the newest value, read a field instead.

## Keep a method in a field

An `Action` or `Func` can hold a method or a lambda to call later:

```csharp
using System;

public partial class Door : SimulatedIdentity
{
    public Action onDone;
    public int ticks, opened;

    [On<Events.Spawned>]
    void Close() => onDone = CountOne;

    [Simulate]
    void Move()
    {
        if (++ticks < 60) return;
        onDone();            // does nothing if it is null
        onDone = null;
    }

    void CountOne() => opened++;
}
```

It also works for a property, a parameter, a local and a method's result.

## Good to know

* **A destroyed object's methods aren't called anymore,** so you don't have to unsubscribe them.
* **An object that is off still gets its events,** as in C#. To stop that, [unsubscribe when it turns off](csharp-events/details.md#stop-listening-while-an-object-is-off).
* **You can't unsubscribe a lambda.** If you need to, subscribe a method.
* **A subscribed method can't start a coroutine** or change the object it gets as a parameter (PCS0581). [What to do instead](csharp-events/details.md#what-a-subscribed-method-can-do).
* **Use [`Send`](../simulated-code/events.md) when hundreds of objects raise an event each tick.** It runs on every thread.

## Next

* [More about C# events](csharp-events/details.md): Inspector listeners in full, what lambdas can keep, and every error.
* [Messages by name](send-message.md): `SendMessage`, `BroadcastMessage` and `SendMessageUpwards`.
* [Events](../simulated-code/events.md): send your own event, or listen to Cheetah's.
