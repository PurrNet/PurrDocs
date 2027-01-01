---
description: >-
  Send where the camera looks as input, so that a predicted player can face or
  aim in that direction.
---

# Send the camera's direction

The camera exists only on the player's own machine, so `Simulate` can't read it. If your player faces or aims where the camera looks, send the camera's rotation as input.

This script goes on an object with a [Predicted Transform](../built-in-components/predicted-transform.md):

```csharp
public struct LookInput : IPredictedData
{
    public Quaternion? rotation;
    public void Dispose() { }
}

public struct LookState : IPredictedData<LookState>
{
    public void Dispose() { }
}

public class PlayerLook : PredictedIdentity<LookInput, LookState>
{
    protected override void GetFinalInput(ref LookInput input)
    {
        var cam = Camera.main;
        if (cam) input.rotation = cam.transform.rotation;
    }

    // Ignore a rotation that isn't valid
    protected override void SanitizeInput(ref LookInput input)
    {
        if (input.rotation is not { } r) return;

        var length = Quaternion.Dot(r, r);
        if (!(length > 0.99f && length < 1.01f)) input.rotation = null;
    }

    protected override void Simulate(
        LookInput input, ref LookState state, float delta)
    {
        // No input this tick: keep facing the same way
        if (!input.rotation.HasValue) return;

        var forward = input.rotation.Value * Vector3.forward;
        forward.y = 0f;
        if (forward.sqrMagnitude > 0.0001f)
            transform.rotation = Quaternion.LookRotation(forward);
    }
}
```

The camera itself stays an ordinary object. It can switch between first and third person without the simulation noticing.

## Good to know

* **Send the rotation, not the mouse movement.** When an input is missing, repeating a rotation keeps the player facing the same way. Repeating a mouse movement keeps turning them.
* **The field is nullable** because an empty `Quaternion` isn't a valid rotation. `null` means [there was no input](missing-input.md).
* **For the horizontal direction only,** send the angle as a `float?`. It takes a quarter of the space.
* **On an object with a rigidbody,** set the rigidbody's `rotation` instead of `transform.rotation`.
* **Move the camera after the player.** Follow the player's visible object in [`LateUpdateView`](../views-and-interpolation.md), so the camera doesn't lag one frame behind.
