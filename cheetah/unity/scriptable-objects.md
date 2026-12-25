---
description: Read the values of your ScriptableObject assets in simulated code.
---

# ScriptableObjects

You can keep your game's tuning in `ScriptableObject` assets, such as a weapon's damage or a level's waves, and read them in the match.

## Read an asset in simulated code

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

Then give a simulated class a field for it, and set the field in the Inspector:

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

You can read an asset in `[Simulate]`, `[On<T>]` and `[Command]` methods. When the game is built, its values are copied into the match, the same on every machine.

## Values that change during a match

Assets are read-only in the match. Changing one in a simulated method gives an error.

Keep values that change in fields of a simulated class, like `effectiveSpeed` above.

## What an asset can hold

* Numbers, `bool`, `string` and enums.
* Unity's vectors, quaternions and colors.
* Nested `[Serializable]` structs.
* Arrays (`float[]`, `int[]`).
* References to other `ScriptableObject` assets.

## Check for null

You can check whether the asset itself is set: `if (spec == null) return;`.

An array in an asset is never null in the match. Read `spec.tierMultipliers.Length` directly, instead of checking `spec.tierMultipliers != null`.

## Next

* [Simulated scripts](../simulated-code/simulated-scripts.md#the-types-a-field-may-have): the types a simulated field can have.
