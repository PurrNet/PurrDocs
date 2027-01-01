---
description: >-
  Decide what belongs in predicted state, keep Unity components in step with
  it, and draw it.
---

# State handling

State is everything your script has to remember from one tick to the next. PurrDiction saves it every tick, so it can go back to an earlier tick and simulate from there.

## Decide what belongs in state

If a value changes during the game and a later tick depends on it, put it in `STATE`:

| In state | Not in state |
| --- | --- |
| Velocity, health, ammo | The mesh, sounds, animation and UI |
| Cooldowns and timers | Settings in the Inspector that never change |
| Modes, such as crouching or stunned | References to your own components |
| [IDs of other predicted objects](predicted-object-references.md) | Values you can work out from state |

A normal field that changes in `Simulate` isn't rolled back. After a correction it has the wrong value, and the object keeps being corrected.

## Keep a Unity component in step

When `Simulate` changes a Unity component, that component has to follow a rollback too. `GetUnityState` copies its value into state, and `SetUnityState` puts it back. This script makes a player's collider lower while they crouch:

```csharp
public struct CrouchState : IPredictedData<CrouchState>
{
    public float height;
    public bool crouching;
    public void Dispose() { }
}

public class Crouch : PredictedIdentity<CrouchState>
{
    [SerializeField] private CapsuleCollider _capsule;

    protected override void GetUnityState(ref CrouchState state)
        => state.height = _capsule.height;

    protected override void SetUnityState(CrouchState state)
        => _capsule.height = state.height;

    protected override void Simulate(ref CrouchState state, float delta)
    {
        var target = state.crouching ? 1f : 2f;
        _capsule.height = Mathf.MoveTowards(
            _capsule.height, target, 8f * delta);
    }

    // Call this from Simulate in another predicted script
    public void SetCrouching(bool on) => currentState.crouching = on;
}
```

For position, rotation and velocity you don't have to write this. Add a [Predicted Transform](built-in-components/predicted-transform.md) or a [Predicted Rigidbody](built-in-components/predicted-rigidbody-2d-and-3d.md) next to your script, and move the object in `Simulate`.

## Draw the state

`UpdateView` gets two versions of your state each frame:

* `viewState` is smoothed between ticks and after corrections. Use it for almost everything you draw.
* `verified` is the newest state from the server, or `null` when there is none yet. Use it when a wrong guess would be bad to show, such as the final score.

Numbers and vectors are blended between ticks. If that makes no sense for your state, override `Interpolate`:

```csharp
public class Stance : PredictedIdentity<CrouchState>
{
    // Always show a whole tick, nothing in between
    protected override CrouchState Interpolate(
        CrouchState from, CrouchState to, float t) => to;
}
```

[Views and interpolation](views-and-interpolation.md) has the rest.

## Good to know

* **State has to be a struct** that implements `IPredictedData<STATE>`. PurrDiction generates the code that sends and compares it.
* **For a list, use a [disposable collection](disposable-collections.md)** and dispose it in `Dispose`. A normal `List` is created again every time the state is saved, which makes a lot of garbage.
* **Don't write the view back into your object.** Setting `transform.position` from `viewState` in `UpdateView` changes what the next tick starts from. Move a child object instead.
* **After a teleport, call `ResetInterpolation()`.** Otherwise the object glides to its new place.

## Next

* [Input handling](input-handling.md): the other half of a predicted script.
* [Predicted object references](predicted-object-references.md): point at another object.
* [Best practices](best-practices.md): what breaks a replay.
