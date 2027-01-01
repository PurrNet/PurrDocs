---
description: How each prediction policy looks on screen, how to smooth your own corrections, and how to find the cause of jitter.
---

# More about views

What [Views and interpolation](../views-and-interpolation.md) leaves out, to look things up in.

## What each policy shows

| [Policy](../prediction-policies.md) | On a client's screen |
| --- | --- |
| `FullPrediction` | The predicted object. After a correction, the graphics of a Predicted Transform glide to the right place. |
| `SoftCorrection` | The simulated object, which moves toward the server's result in the simulation itself. |
| `ServerRelay` | What the server sent, further behind than predicted objects. |

## Choose when views update

**Update View Mode** on the Prediction Manager runs `UpdateView` and `LateUpdateView` in Unity's `Update` or `LateUpdate`, or not at all. Choose `LateUpdate` if your views need the pose of an animation.

{% version range=">=1.4.0" %}

## Smooth your own corrections

A correction shows up in `UpdateView` within a tick. To spread it over more time, as the Predicted Transform does, override `ModifyRollbackViewState`. It gets each new state before it is shown:

```csharp
private float shown;

protected override void ModifyRollbackViewState(
    ref BarState state, float delta, bool accumulateError)
{
    shown = Mathf.Lerp(shown, state.fill, 1f - Mathf.Exp(-10f * delta));
    state.fill = shown;
}

// When the object spawns
protected override void OnViewInterpolationReset()
{
    shown = currentState.fill;
}

// When you want the view to jump
public override void ResetInterpolation()
{
    shown = currentState.fill;
    base.ResetInterpolation();
}
```

Your change is only shown. The simulation keeps the real value. `accumulateError` is `true` when the call comes right after a correction.

## Find the cause of jitter

* Compare `viewState` with `verifiedState`. A large difference again and again means the client's `Simulate` gives a different result than the server's.
* If graphics tremble after small corrections, raise the lower **Teleport Threshold** in the [interpolation settings](../built-in-components/predicted-transform.md#change-the-smoothing). For slow catching up, raise the **Correction Rate**.
* If an object glides across the map after a respawn, call `ResetInterpolation()`.

All views use one clock, so a player and the bullet they fired always show the same moment. These values help you look at it:

| Value | What it is |
| --- | --- |
| `predictionManager.viewTick` | The tick on screen, with a fraction. |
| `viewInterpolationBufferSize` | How many states of this object wait to be shown. |
| `viewAnchorTick`, `viewNextSampleTick` | The two ticks the view is blending between. More than one apart means a tick was skipped. |
| `hasPendingViewLatch` | Whether a new state came in since the last frame. |

{% endversion %}

## Next

* [Execution order](../flow.md): everything that runs in a tick and in a frame.
* [Lag compensation](../lag-compensation.md): use what was on screen to check a shot.
