---
description: Read ScriptableObject data assets in simulated code - baked into read-only data the match holds, the same on every machine.
---

# ScriptableObjects

`ScriptableObject` assets are a common way to keep a game's tuning in one place: a weapon's damage, a machine's speeds, a level's waves. You can keep using them with Cheetah. Reference an asset on any `SimulatedIdentity` in the Inspector, and read its fields directly inside `[Simulate]`, `[On<T>]` or `[Command]` methods.

When `purr` builds the game, each referenced asset is baked into read-only data the match holds, the same on every machine.

## Reading an asset in simulated code

Write the asset as usual:

```csharp
[CreateAssetMenu(menuName = "Game/Machine Spec")]
public class MachineSpec : ScriptableObject
{
    public float baseSpeed = 6f;
    public int maxCharge = 12;
    public string label = "Kiln-Mk4";
    public float[] tierMultipliers = { 1f, 1.5f, 2.25f, 3f };
}
```

A simulated class holds one in a field, set in the Inspector, and reads it:

```csharp
public class Forge : SimulatedIdentity
{
    public MachineSpec spec;
    public int tier;
    public float effectiveSpeed;

    [Simulate]
    void Step()
    {
        if (spec == null) return;
        int idx = Mathf.Clamp(tier, 0, spec.tierMultipliers.Length - 1);
        effectiveSpeed = spec.baseSpeed * spec.tierMultipliers[idx];
    }
}
```

## What an asset may hold

An asset's fields can be:

* numbers and `bool`;
* `string`;
* Unity's vectors, quaternions and colors;
* enums;
* nested `[Serializable]` structs;
* arrays (`float[]`, `int[]`);
* references to other `ScriptableObject` assets.

## Good to know

* **Assets are read-only in the match.** Simulated code reads an asset's fields. Changing a `ScriptableObject` inside a simulated method is refused. Keep values that change during a match in fields of a simulated class.
* **Null checks**: you can check whether the asset reference itself is set (`if (spec == null) return;`). An array field of a baked asset is never null, so read `spec.tierMultipliers.Length` directly instead of checking `spec.tierMultipliers != null`.

## Read next

* [Simulated scripts](../simulated-code/simulated-scripts.md#the-types-a-field-may-have): the types a simulated field may have.
