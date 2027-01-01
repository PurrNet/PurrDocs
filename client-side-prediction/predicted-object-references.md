---
description: >-
  Keep a reference to another predicted object in your input or state with its
  ID, and get the object back when you need it.
---

# Predicted object references

To remember another predicted object in input or state, such as a target or a held item, store its ID. A rollback can delete an object and create it again, so a direct reference can point at nothing. The ID stays valid.

## Remember an object

`PredictedObjectID` stands for a GameObject. This turret keeps aiming at its target:

```csharp
public struct TurretState : IPredictedData<TurretState>
{
    public PredictedObjectID? target;
    public void Dispose() { }
}

public class Turret : PredictedIdentity<TurretState>
{
    // Call this from Simulate in another predicted script
    public void Aim(PredictedIdentity other)
        => currentState.target = other.id.objectId;

    protected override void Simulate(ref TurretState state, float delta)
    {
        if (state.target.TryGetGameObject(
                predictionManager, out var target))
            transform.LookAt(target.transform);
    }
}
```

`TryGetGameObject` returns `false` when there is no target, or when it no longer exists.

Do you only have a GameObject? `hierarchy.TryGetId(theObject, out var id)` gives you its ID.

## Remember one script

An object can have several predicted scripts. `PredictedComponentID` stands for one of them:

```csharp
public struct HealerState : IPredictedData<HealerState>
{
    public PredictedComponentID? patient;
    public void Dispose() { }
}

public class Healer : PredictedIdentity<HealerState>
{
    public void Follow(Turret other) => currentState.patient = other.id;

    protected override void Simulate(ref HealerState state, float delta)
    {
        if (!state.patient.TryGetIdentity<Turret>(
                predictionManager, out var patient)) return;

        transform.position = patient.transform.position;
    }
}
```

It returns `false` as well when the script isn't a `Turret`.

## Good to know

* **Parts of the same prefab don't need an ID.** Keep your camera or mesh in a normal serialized field.
* **You can use an object right after you create it.** `hierarchy.TryCreateAndGet` returns the component. Use it in the same tick, and store its ID for later.

## Next

* [Predicted Hierarchy](predicted-hierarchy.md): create, delete and find objects.
* [Work with several identities](multi-identity-interactions.md): let objects act on each other.
