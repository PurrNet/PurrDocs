---
description: Read your ScriptableObject assets in simulated code, and change which asset an object uses.
---

# ScriptableObjects

Keep your game's numbers in `ScriptableObject` assets, such as a weapon's damage or a level's waves, and read them straight from simulated code. Their values are built into the match, the same on every machine.

## Read an asset

Write the asset as usual. It can have methods, and point to other assets:

{% code title="MachineSpec.cs" %}
```csharp
[CreateAssetMenu(menuName = "Game/Machine Spec")]
public class MachineSpec : ScriptableObject
{
    public float baseSpeed = 6f;
    public float[] tierMultipliers = { 1f, 1.5f, 2.25f, 3f };
    public MachineSpec next;

    public float SpeedAt(int tier)
    {
        int last = tierMultipliers.Length - 1;
        return baseSpeed * tierMultipliers[Mathf.Clamp(tier, 0, last)];
    }
}
```
{% endcode %}

Then give a simulated class a field for it, and set the field in the Inspector:

{% code title="Forge.cs" %}
```csharp
public class Forge : SimulatedIdentity
{
    public MachineSpec spec;
    public int tier;
    public float speed;

    [Simulate]
    void Step()
    {
        if (spec != null) speed = spec.SpeedAt(tier);
    }

    [Command, WithOwnership]
    public void Upgrade()
    {
        if (spec != null && spec.next != null) spec = spec.next;
    }
}
```
{% endcode %}

`Upgrade` changes which asset the forge uses. Every player gets the new one.

## Good to know

* **Assets are read-only in the match.** Changing a value in one gives an error in simulated code. Keep what changes in a field of your class, like `speed` above.
* **An asset can hold** numbers, `bool`, `string`, enums, Unity's vectors, quaternions and colors, `[Serializable]` structs, arrays, prefabs and other `ScriptableObject`s.
* **Views get your project's asset**, with its icons and sounds. Read the same field in a `[View]` method.
* **You can put an asset in a list, compare it, or send it in a command**, as with any field.
* **An array in an asset is never null.** Check its `Length` instead.

## Next

* [What a field can hold](../simulated-code/simulated-scripts/field-types.md): numbers, text, lists and other objects.
* [Commands](../simulated-code/commands.md): send a single request to the match.
