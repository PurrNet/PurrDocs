---
description: Cheetah reuses the GameObject of a destroyed object. Reset what your local code left on it.
---

# Reused GameObjects

When a simulated object is destroyed, its GameObject goes to sleep. The next object of the same prefab wakes it again, which is faster than making a new one.

The match's fields always start fresh. What your *local* code left on the GameObject needs a reset.

## What Unity calls

| Message | Runs |
|---|---|
| `Awake` | Once |
| `OnEnable`, `OnDisable` | Each time |
| `OnDestroy` | When the match stops |

## Local lists

A `[Local]` field goes back to its type's default, which is `null` for a list. Field initializers and `Awake` don't run again, so make the list when you need it:

```csharp
[Local] public List<int> log;

[On<Damage>, Local]
void ShowHurt(Damage d)
{
    log ??= new List<int>();
    log.Add(d.amount);
}
```

## Plain scripts

A `MonoBehaviour` on the same object keeps everything the last one left.

* **Reset it in `OnEnable`:** a color, a timer, a trail.
* **Release what it made in `OnDisable`:** a material, a mesh, a subscription. The object it belonged to is still known there.

## Next

* [Turn objects on and off](turning-objects-off.md): make a pool in the match itself.
* [Showing the match on screen](../simulated-code/views.md): local fields and views.
