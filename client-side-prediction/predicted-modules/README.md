---
description: >-
  Move part of a predicted script into a module with its own state, and use it
  in every script that needs it.
---

# Predicted Modules

A Predicted Module is a part of a predicted script with its own state and its own `Simulate`. Write one when several scripts need the same thing, such as stamina, a cooldown or an inventory. PurrDiction already has a [timer](predicted-timer-module.md).

## Write a module

Give it a state and derive from `PredictedModule<STATE>`:

```csharp
public struct StaminaState : IPredictedData<StaminaState>
{
    public float amount;
    public void Dispose() { }
}

public class StaminaModule : PredictedModule<StaminaState>
{
    private readonly float _max;

    public StaminaModule(PredictedIdentity identity, float max)
        : base(identity)
    {
        _max = max;
    }

    protected override void SimulationStart()
        => currentState.amount = _max;

    // Comes back by 10 per second
    protected override void Simulate(ref StaminaState state, float delta)
        => state.amount = Mathf.Min(state.amount + 10f * delta, _max);

    public bool TryUse(float cost)
    {
        if (currentState.amount < cost) return false;

        currentState.amount -= cost;
        return true;
    }
}
```

## Use it in a script

Create the module in `LateAwake`. That is all it needs: it is now simulated, sent and rolled back together with your script.

```csharp
public struct RunInput : IPredictedData
{
    public Vector2 move;
    public bool sprint;
    public void Dispose() { }
}

public struct RunState : IPredictedData<RunState>
{
    public void Dispose() { }
}

public class Runner : PredictedIdentity<RunInput, RunState>
{
    private StaminaModule _stamina;

    protected override void LateAwake()
        => _stamina = new StaminaModule(this, 100f);

    protected override void Simulate(
        RunInput input, ref RunState state, float delta)
    {
        var sprints = input.sprint && _stamina.TryUse(20f * delta);
        var move = new Vector3(input.move.x, 0f, input.move.y);
        transform.position += move * ((sprints ? 8f : 5f) * delta);
    }
}
```

{% hint style="warning" %}
Create the same modules in the same order on every machine. Don't put them behind `isOwner` or `isServer`. If the modules differ, the object logs an error and stops syncing until it is spawned again.
{% endhint %}

To add a module only while you need it, see [modules you add during the match](dynamic-modules.md).

## Methods you can override

| Method | When it runs |
| --- | --- |
| `SimulationStart()` | Before the module's first tick. Set its first state here. |
| `Simulate(ref STATE, float delta)` | Every tick, before `Simulate` of your script. |
| `LateSimulate(float delta)` | After physics, before `LateSimulate` of your script. |
| `UpdateView(viewState, verifiedState)` | Every frame. |
| `Interpolate(from, to, t)` | When the view needs a state between two ticks. |
| `OnInitialize()` | In the module's constructor, before your own constructor code. |
| `OnDisposed()` | When the module is removed. |
| `Destroyed()` | When the object it belongs to is destroyed. |

Inside a module, `identity` is the script it belongs to. `currentState`, `verifiedState` and `predictionManager` work as in a script.

## Good to know

* **Each module costs about as much as a second predicted script.** It has its own state to save and compare. A module that didn't change isn't sent.
* **The [prediction policy](../prediction-policies.md) comes from the script.** A module has no policy.
* **A `StatelessPredictedIdentity` can't have modules.**

## Next

* [Timer module](predicted-timer-module.md): count down, and act when the time is up.
* [Modules you add during the match](dynamic-modules.md): a burn effect, a buff, a temporary shield.
