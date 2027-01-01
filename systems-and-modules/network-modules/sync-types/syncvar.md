---
description: Keep a value the same for every player with a SyncVar, such as health, a score or a name.
---

# SyncVar

A SyncVar is a value that you set on the server and that every player gets. Use it for what players should always know: health, a score, a name, whether a door is open. Players who join later get the current value too.

{% embed url="https://youtu.be/35N_nfny6Ec" %}

## Sync a value

Declare it as a field and give it a starting value. Read and set it with `value`:

```csharp
using PurrNet;
using UnityEngine;

public class Health : NetworkBehaviour
{
    [SerializeField] private SyncVar<int> health = new(100);

    protected override void OnSpawned()
    {
        health.onChanged += ShowHealth;
        ShowHealth(health.value);
    }

    // Call this on the server
    public void TakeDamage(int damage)
    {
        health.value -= damage;
    }

    private void ShowHealth(int current)
    {
        Debug.Log($"Health: {current}");
    }
}
```

`onChanged` runs on the server and for every player, each time the value changes.

## Let the owner set it

By default only the server can set a SyncVar. With `ownerAuth: true`, the [owner](../../network-identity/ownership.md) of the object sets it instead:

```csharp
private SyncVar<Color> color = new(Color.white, ownerAuth: true);

private void PickColor(Color newColor)
{
    if (isOwner)
        color.value = newColor;
}
```

Nobody checks what the owner sets, so use this for things that nobody gains from changing. For anything else, ask the server with a [ServerRpc](../../remote-procedure-call-rpc/README.md) or use a [Validated SyncVar](validated-syncvar.md).

## Compare with the old value

```csharp
protected override void OnSpawned()
{
    health.onChangedWithOld += OnHealthChanged;
}

private void OnHealthChanged(int before, int now)
{
    if (now < before)
        PlayHurtSound();
}
```

## Sync your own type

A SyncVar can hold any type that Lion can [send](../../bitpacker-serialization/networking-custom-classes-structs-and-types.md). Set a struct as a whole:

```csharp
private SyncVar<Stats> stats = new();

private void Train()
{
    var next = stats.value;
    next.strength++;
    stats.value = next;
}

public struct Stats
{
    public int strength;
    public int speed;
}
```

If the type is a class and you change a field inside it, call `stats.SetDirty()` to send it.

## Options

| Option | Default | What it does |
|---|---|---|
| `initialValue` | The type's default | The value before anyone sets it |
| `sendIntervalInSeconds` | `0` | The least time between two updates. Raise it for values that change all the time |
| `ownerAuth` | `false` | The owner sets the value, not the server |
| `ownerOnly` | `false` | Only the server and the owner [get the value](../owner-only.md) |

## Good to know

* **Only the latest value counts.** If you set a SyncVar three times in a row, other players may only see the last value. To tell them about every single thing, use an RPC or a [SyncEvent](syncevent.md).
* **Setting it where you're not allowed to** logs an "Invalid permissions" error and changes nothing.
* **Setting the same value again** does nothing.
* **The Inspector shows it** with `[SerializeField]`, so you can set the starting value there.

## Next

* [Sync Types](README.md): lists, timers, events and the others.
* [Remote Procedure Calls](../../remote-procedure-call-rpc/README.md): ask the server to change a value.
* [Validated SyncVar](validated-syncvar.md): show the owner's change right away and let the server check it.
