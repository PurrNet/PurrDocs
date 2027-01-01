---
description: Show predicted state smoothly on screen, with UpdateView, your own blending, and a view that jumps when it should.
---

# Views and interpolation

The simulation runs in ticks, and the screen draws many more frames than that. `UpdateView` runs every frame with a smooth version of your state, blended between two ticks. Use it for meshes, animations, bars and everything else a player sees.

To smooth an object's movement you don't need code. The [Predicted Transform](built-in-components/predicted-transform.md) does it.

## Show your state

```csharp
public struct DoorState : IPredictedData<DoorState>
{
    public float open; // 0 to 1
    public bool locked;
    public void Dispose() { }
}

public class Door : PredictedIdentity<DoorState>
{
    [SerializeField] private Transform panel;
    [SerializeField] private GameObject lockIcon;

    protected override void UpdateView(DoorState view, DoorState? verified)
    {
        panel.localPosition = Vector3.up * (view.open * 3f);
        lockIcon.SetActive(view.locked);
    }
}
```

There are two more methods with the same arguments:

* `ViewStart` runs once, before the first `UpdateView`.
* `LateUpdateView` runs after `UpdateView` of all objects. Move cameras there, so they follow what has already moved.

## Wait for the server

`view` is what this player sees now, and may still be corrected. `verified` is the last state the server confirmed, or `null` if there is none yet. Use it for what must not flicker, such as the final score:

```csharp
protected override void UpdateView(ScoreState view, ScoreState? verified)
{
    if (verified.HasValue)
        label.text = verified.Value.score.ToString();
}
```

## Blend rotations and angles

Numbers and vectors are blended for you. A `Quaternion` or an angle needs its own rule, or it moves once per tick and turns the wrong way around at 360°. Override `Interpolate`:

```csharp
protected override AimState Interpolate(
    AimState from, AimState to, float t)
{
    var result = base.Interpolate(from, to, t);
    result.aim = Quaternion.Slerp(from.aim, to.aim, t);
    result.yaw = Mathf.LerpAngle(from.yaw, to.yaw, t);
    return result;
}
```

Do the same for a `Color`.

## Jump instead of gliding

After a respawn or a portal, call `ResetInterpolation()` on the object's predicted identities. The view then starts at the new state.

## Good to know

* **Only show things in the view.** Don't change state there, and don't read a view position in `Simulate`. Both make a client differ from the server.
* **The screen is a little behind,** by up to 0.1 seconds. For shots, [lag compensation](lag-compensation.md) makes up for it.
* **A stateless identity** has `UpdateView()` and `LateUpdateView()` without arguments, since version 1.4.0.
* **A sound isn't a view.** Use a [predicted event](effects-and-sounds.md) for what happens once.

## Next

* [More about views](views-and-interpolation/details.md): how each policy is shown, smoothing your own corrections, and debugging.
* [Predicted Transform](built-in-components/predicted-transform.md#change-the-smoothing): change how fast graphics catch up.
* [Predicted View Attachment](built-in-components/predicted-view-attachment.md): put an item in an animated hand.
