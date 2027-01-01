---
description: Where to create a network module or a SyncVar, and what doesn't work, such as lists of modules or replacing one after spawn.
---

# Common Pitfalls

Lion finds the modules of an object when it spawns, so they have to be there by then and stay the same. This holds for your own [network modules](README.md) and for every [sync type](sync-types/README.md).

## Create it where you declare it

```csharp
private SyncVar<int> health = new(100);
private SyncList<string> items = new();
```

If a module needs something that you only know later, create it in `OnInitializeModules`. That runs before the object spawns:

```csharp
[SerializeField] private int startAmmo = 30;

private SyncVar<int> ammo;

protected override void OnInitializeModules()
{
    ammo = new SyncVar<int>(startAmmo);
}
```

`Awake` and the constructor work too.

## Don't put modules in a list or an array

Lion only finds modules in fields and properties. Use one module that holds the list instead:

```csharp
// Doesn't sync
private List<SyncVar<int>> scoreList;

// Works
private SyncList<int> scores = new();
```

## Don't replace a module after spawn

Change its value, not the module:

```csharp
private void ResetHealth()
{
    health.value = 100;                // Works
    // health = new SyncVar<int>(100); // Stops syncing
}
```

## Don't let two modules contain each other

A module can have other modules as fields. If `ModuleA` has a `ModuleB`, then `ModuleB` can't have a `ModuleA`.

## Good to know

* **Static fields don't work.** A module belongs to one object.
* **Subscribe in `OnSpawned()`, not in `Awake`.** A pooled object clears the handlers of its sync types when it's reused.
* **`OnSpawned(bool asServer)` runs twice on a host.** If you subscribe there, your method is also called twice for every change.

## Next

* [Network Modules](README.md): write your own module.
* [Sync Types](sync-types/README.md): find the right one.
