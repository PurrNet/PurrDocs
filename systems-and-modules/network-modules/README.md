---
icon: chart-network
description: Put networked state and RPCs in a class that any object can use. Write a NetworkModule for health, ammo or an inventory.
---

# Network Modules

A network module is a class with its own RPCs and synced state, which you add to an object as a field. Write one when several objects need the same thing, such as health for players, enemies and crates. It isn't a component, so nothing has to be added to the prefab.

You use modules already: [SyncVar, SyncList and the other sync types](sync-types/README.md) are all modules.

{% embed url="https://youtu.be/1gY0oXmiIqo" %}

## Write a module

Inherit from `NetworkModule`. Inside, you have `isServer`, `isOwner`, RPCs and other modules, as in a NetworkBehaviour:

```csharp
using System;
using PurrNet;
using UnityEngine;

[Serializable]
public class HealthModule : NetworkModule
{
    [SerializeField] private SyncVar<int> health = new(100);
    [SerializeField] private SyncVar<int> potions = new(3);

    public event Action onDied;

    public int current => health.value;

    public override void OnSpawn()
    {
        health.onChanged += OnHealthChanged;
    }

    public void TakeDamage(int damage)
    {
        if (!isServer || health.value <= 0) return;
        health.value = Mathf.Max(0, health.value - damage);
    }

    [ServerRpc]
    public void UsePotion()
    {
        if (potions.value <= 0) return;

        potions.value--;
        health.value = Mathf.Min(100, health.value + 25);
    }

    private void OnHealthChanged(int value)
    {
        if (value == 0) onDied?.Invoke();
    }
}
```

## Add it to an object

Declare it as a field in any NetworkBehaviour. With `[SerializeField]` you see it in the Inspector:

```csharp
public class Enemy : NetworkBehaviour
{
    [SerializeField] private HealthModule health = new();

    protected override void OnSpawned()
    {
        health.onDied += () => Debug.Log($"{name} died");
    }

    public void Hit(int damage)
    {
        health.TakeDamage(damage);
    }
}
```

## Events in a module

Override these. They are `public` in a module:

| Method | When it runs |
|---|---|
| `OnSpawn()` | The object has spawned |
| `OnDespawned()` | The object has despawned |
| `OnOwnerChanged(old, new, asServer)` | The object has another owner, or none |
| `OnObserverAdded(player)`, `OnObserverRemoved(player)` | On the server: a player starts or stops seeing the object |
| `OnPoolReset()` | The object returns to its [pool](../network-identity/pooling.md). Put the module back to how it started |

`OnSpawn` and `OnDespawned` also exist with `bool asServer`. Those run twice on a host, once as the server and once as a client.

## Good to know

* **`parent`** is the object that the module belongs to.
* **An RPC in a module** asks for the owner of that object, as in a NetworkBehaviour.
* **A module has to exist before the object spawns.** [Common Pitfalls](common-pitfalls.md) shows what works and what doesn't.

## Next

* [Sync Types](sync-types/README.md): the modules that come with Lion.
* [Common Pitfalls](common-pitfalls.md): where to create a module, and where not to.
* [Owner Only](owner-only.md): send a module's data only to the owner.
