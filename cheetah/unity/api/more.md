---
description: "API reference of Cheetah for Unity. The rest of the public API."
version: ">=0.59.0"
---

# More

## PurrCharacterController2D

`class PurrCharacterController2D : MonoBehaviour`

Runs a character along 2D ground: over slopes, up walls and around loops. Put it beside a Kinematic PurrRigidbody2D.

| Property | What it is |
|---|---|
| `float slopeLimit` | The steepest ground it stands on, and the sharpest corner it runs over, in degrees. |
| `float stickSpeed` | How fast it has to run to stay on ground steeper than `PurrCharacterController2D.slopeLimit`, in meters per second. |
| `float gravityScale` | How much gravity pulls it in the air. 1 is the project's gravity. |
| `LayerMask layerMask` | The layers it walks on and is stopped by. |
| `Vector2 velocity` | How it moves, in meters per second. Add `groundNormal * jump` to it to jump. |
| `bool isGrounded` | Whether it stands on the ground. |
| `Vector2 groundNormal` | The way out of the ground it's on. In the air it's up. |
| `float groundSpeed` | How fast it goes along the ground, in meters per second. Below zero it goes left. |

| Method | What it does |
|---|---|
| `void SimpleMove(float speed)` | Runs it along the ground in this tick, in meters per second. Below zero it goes left. Gravity is applied for you. |
