---
description: Cheetah reuses the GameObject of a destroyed object. Reset what your local code left on it.
---

# Reused GameObjects

When a simulated object is destroyed, Cheetah keeps its GameObject and uses it for the next object of the same prefab. That is faster than creating a new one.

Simulated fields always start fresh. What your *local* code left on the GameObject needs a reset.

## What Unity calls

| Message | Runs |
|---|---|
| `Awake` | Once |
| `OnEnable`, `OnDisable` | Each time the GameObject is used |
| `OnDestroy` | When the match stops |

## Local fields

A `[Local]` field returns to its type's default, which is `null` for a list. Field initializers and `Awake` don't run again, so create the list when you need it:

```csharp
public class HurtLog : SimulatedIdentity
{
    [Local] public List<int> log;

    [On<Damage>, Local]
    void ShowHurt(Damage d)
    {
        log ??= new List<int>();
        log.Add(d.amount);
    }
}
```

## Plain scripts

A plain `MonoBehaviour` on the same object keeps everything from the last use.

* **Reset values in `OnEnable`**, such as a color, a timer or a trail.
* **Release what it created in `OnDisable`**, such as a material, a mesh or a subscription. The object it belonged to is still known there.

## Next

* [Turn objects on and off](turning-objects-off.md): make a pool in the match itself.
* [Show the match on screen](../simulated-code/views.md): local fields and views.
