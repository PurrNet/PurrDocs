---
description: Read a 2D body's speed or place from a HUD, a camera or another plain script.
---

# Physics outside simulated code

A HUD or a camera can show what the match's 2D bodies do. It is *plain code*: code that isn't part of the match and runs
only on this machine.

Plain code can read a body but can't change it. A change there would happen on one machine only, and the match must be the
same on all of them. Change bodies in [simulated code](moving-bodies.md) instead.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Read a body from a HUD

{% tabs %}
{% tab title="Unity" %}
In a plain script or a `[View]` method, read the live values from the component:

- **`PurrRigidbody2D`:** `position`, `rotation`, `linearVelocity` (`velocity`), `angularVelocity`, `bodyType`,
  `simulated`, the dampings, `gravityScale`, `IsSleeping()` and `IsAwake()`.
- **A 2D joint:** `reactionForce`, `reactionTorque`, `jointAngle`, `jointSpeed`, `jointTranslation` and
  `jointLinearSpeed`.

If a plain script sets a value or pushes a body while the game runs, nothing changes. The Console reports it once, and
shows the `[Simulate]` method to write instead.

## Hear a touch in a plain script

A plain script's `OnCollisionEnter2D` never runs for the match's touches. On a simulated object, it runs only when a Unity
`Rigidbody2D` touches the collider. The same goes for the other five messages. Use the marked messages in [Collisions and
triggers](touches.md) instead.

## Unity's own 2D physics

Unity's own 2D physics keeps running as your project has it. A Unity `Rigidbody2D` falls and sends its messages as in any
Unity project. It never moves a simulated object, because that object has no `Rigidbody2D`.

The two share only the 2D colliders. The runner's **Physics Mirror** setting decides what Unity's physics sees of them, as
in [3D](../physics/plain-code.md#unitys-own-physics):

| Physics Mirror | What Unity's 2D physics sees | Cost |
|---|---|---|
| **Off** (the default) | Scenery only. The colliders of an object with a `PurrRigidbody2D`, on it or above it, are turned off when the object first shows | None |
| **When Asked** | Every collider. Unity learns where the moved ones are when its own step or a plain query, such as `Physics2D.Raycast`, asks | Only in a frame that asks |
| **Every Frame** | Every collider. Unity learns where the moved ones are every frame | In each frame that moved a collider |

With **Off**, a Unity `Rigidbody2D` lands on the level with nothing to set up, and passes through what the match moves.

## Details

- The package never sets `Physics2D.simulationMode` or calls `Physics2D.Simulate`.
- Physics Mirror leaves alone the colliders of an object with `UnityOnlyPhysics` or a Unity `Rigidbody2D`, on it or above
  it.

**With the mirror off:**

- The colliders that were turned off stay off when the game ends.
- Scenery that your simulated code turns off stays on for Unity.

**With the mirror on:**

- A collider that your simulated code turns off is off for Unity too, so a plain query misses it.
- Unity sees a simulated body's colliders as static. A Unity `Rigidbody2D` resting on one isn't woken or carried along
  when it moves.
- A plain `Physics2D.Raycast` meets the collider of a body that isn't `simulated`. The match's queries don't.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Save the value in a simulated field, and read that field from the HUD:

1. In the simulated tick (a fixed step of the match's time), write `grounded = is_on_floor()` right after
   `move_and_slide()`.
2. In the HUD, read `grounded`.

The [3D page](../physics/plain-code.md#reading-physics-from-a-hud) has the full pattern.

Don't call `is_on_floor()` or read a rigid body's velocity in plain code, or in a view. Those answers come from Godot, not
from the match. A character can report false while it stands on a platform, and a moving ball can report zero speed.

## Details

- The build flags these reads where it can identify the simulated body (PGD0115 in GDScript, PGC0010 in C#). It covers
  character contacts, character velocity and rigid body velocities, in 2D and 3D.
- Give HUD parameters the simulated script's type, so the build can check them. It can't check a lookup such as
  `get_node("Player").is_on_floor()`, which can still return Godot's local answer with no error.
- Godot's own physics never moves a simulated body. The runner freezes each `RigidBody2D` it shows, and sets each node's
  place from its body.
{% endtab %}
{% tab title="Three.js" %}
`@purrnet/three` already moves each model from its 2D body every frame. It shows the body at `(x, y, 0)`, turned about z.

For everything else that runs on this machine only, see [Showing the match on screen](../../simulated-code/views.md).
{% endtab %}
{% endtabs %}

## Next

- [Showing the match on screen](../../simulated-code/views.md) for what only this machine shows.
- [Differences from your engine](differences.md).
