---
description: Predict an object's position and rotation, and smooth its graphics after a correction.
---

# Predicted Transform

`PredictedTransform` makes an object's position and rotation part of the simulation. When the server corrects a client, the object moves to the right place immediately and its graphics glide there. Add one to every predicted object that moves.

## Set it up

1. Put your meshes, particles and animator on a child object.
2. Add **PurrDiction > Predicted Transform** to the root, next to your collider and your scripts.
3. Drag the child into **Graphics**.

```text
Player              <- Predicted Transform, collider, scripts
└── Graphics        <- mesh and animator
```

Then move the root in `Simulate`, with its `transform`, its Character Controller or a [predicted rigidbody](predicted-rigidbody-2d-and-3d.md). The graphics follow on their own.

## Teleport

After you move an object far on purpose, call `ResetInterpolation()` so the graphics jump there instead of gliding:

```csharp
transform.position = respawnPoint;
predictedTransform.ResetInterpolation();
```

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Graphics | None | The child that is smoothed. |
| Float Accuracy | Medium | `Purrfect` sends full precision. `Medium` and `Low` send less data and are less exact. |
| Interpolation Settings | The asset PurrDiction ships with | How the graphics catch up after a correction. |
| Unparent Graphics | Off | Keeps the graphics outside the root, so they don't switch off and on with it during a correction. They hide when the object is deleted. |
| Character Controller Patch | On | Turns the Character Controller off while a corrected position is applied. Unity can ignore the new position otherwise. |
| Soft Correction | Rate 8, snap at 3 units or 75° | How fast a client moves toward the server's position with the `SoftCorrection` [policy](../prediction-policies.md). |

## Change the smoothing

Create your own asset with **Assets > Create > PurrNet > PurrDiction > InterpolationSettings** and set it as **Interpolation Settings**. Position and rotation have the same three values:

| Value | Default position | Default rotation | What it does |
| --- | --- | --- | --- |
| Correction Rate Min Max | 3.3 to 10 | 3.3 to 10 | The slowest and fastest catching up. |
| Correction Blend Min Max | 0 to 4 units | 5° to 30° | The size of the error at which it is slowest and fastest. |
| Teleport Threshold Min Max | 0.025 to 5 units | 1.5° to 52° | Smaller errors are ignored, larger ones snap. |

## Good to know

* **Read the root, not the graphics.** The graphics are a little behind, so game logic that reads them gives different results on each machine.
* **Move the graphics yourself** by setting `updateGraphics` to `false`. Set it back to `true` when you're done.
* **The physics component decides the policy.** With a predicted rigidbody or projectile on the same object, set the [prediction policy](../prediction-policies.md) there.

## Next

* [Predicted Rigidbody](predicted-rigidbody-2d-and-3d.md): move the object with Unity physics.
* [Views and interpolation](../views-and-interpolation.md): draw your own state smoothly.
* [Predicted Parent](predicted-parent.md): attach the object to another one while the game runs.
