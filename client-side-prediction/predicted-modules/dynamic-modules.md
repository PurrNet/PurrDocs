---
description: >-
  Add a predicted module while the match runs, find it again after a rollback,
  and remove it.
---

# Modules you add during the match

A module you create in `Simulate` exists only while you need it, such as a burn effect. PurrDiction adds and removes it on the other machines too, and undoes it on a rollback.

## Add and remove one

```csharp
public struct BurnState : IPredictedData<BurnState>
{
    public float timeLeft;
    public void Dispose() { }
}

public class BurnModule : PredictedModule<BurnState>
{
    public BurnModule(PredictedIdentity identity) : base(identity) { }

    public bool isOver => currentState.timeLeft <= 0f;

    public void Burn(float seconds) => currentState.timeLeft = seconds;

    protected override void Simulate(ref BurnState state, float delta)
        => state.timeLeft -= delta;
}

public struct TorchState : IPredictedData<TorchState>
{
    public void Dispose() { }
}

public class Flammable : PredictedIdentity<TorchState>
{
    protected override void Simulate(ref TorchState state, float delta)
    {
        if (TryGetModule<BurnModule>(out var burn) && burn.isOver)
            burn.Dispose();
    }

    // Call this from Simulate in another predicted script
    public void Ignite(float seconds)
    {
        if (!TryGetModule<BurnModule>(out var burn))
            burn = new BurnModule(this);

        burn.Burn(seconds);
    }
}
```

## Find it again

Don't keep the module in a field. A rollback can remove it and create a new one, and your field then points at the old one. Look it up each time:

| Member of your script | What it gives you |
| --- | --- |
| `TryGetModule<T>(out T module)` | The first module of that type |
| `GetModules<T>(List<T> results)` | All modules of that type |
| `modules` | All modules, with those from `LateAwake` first |

## Good to know

* **Keep the constructor simple.** It has to be public, with the `PredictedIdentity` first and only optional parameters after it. On other machines, those optional parameters get their default values.
* **Put settings in the module's state.** Then every machine has them, like `timeLeft` above.
* **Events you subscribed to are lost when a rollback creates the module again.** Check the module in `Simulate` instead, as `isOver` does above. If you hold a reference elsewhere, drop it in the module's `onDisposed`.
* **You can't remove a module created in `LateAwake`.** `Dispose()` then logs an error and does nothing.
