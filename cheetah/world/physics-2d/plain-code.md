---
description: What a HUD, a view or your engine's own 2D physics sees of the match's 2D bodies, and why plain code can read them but not change them.
---

# Physics outside simulated code

As in [3D](../physics/plain-code.md), code that isn't simulated (a HUD, a camera, a view) can read the match's 2D
bodies but can't change them: a change made there would happen on one machine only, and the match has to be the same
on all of them. Change bodies in simulated code instead.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Reading bodies and joints from a plain script

A plain script (a HUD, a camera) or a `[View]` method reads these live values directly from the component:

- a `PurrRigidbody2D`'s `position`, `rotation`, `linearVelocity` (`velocity`), `angularVelocity`, `bodyType`,
  `simulated`, dampings, `gravityScale`, and `IsSleeping()`/`IsAwake()`;
- a 2D joint's `reactionForce`, `reactionTorque`, `jointAngle`, `jointSpeed`, `jointTranslation` and
  `jointLinearSpeed`.

Anything a plain script sets or pushes while the game runs is left undone and reported once in the Console, with the
`[Simulate]` method to write instead.

A plain script's `OnCollisionEnter2D` (or another of the six messages) on a simulated object runs only when a Unity
`Rigidbody2D` touches the collider, never for the match's touches. Use the marked messages on [Collisions and
triggers](touches.md).

## Unity's own 2D physics

The package does nothing to Unity's own 2D physics. A simulated object has no `Rigidbody2D`, so Unity's 2D physics
has no body to move. It steps as your project has it (`Physics2D.simulationMode` is never set, and nothing calls
`Physics2D.Simulate`), and a Unity `Rigidbody2D` falls and sends its messages as in any Unity project.

What the two share is Unity's 2D colliders. The runner's **Physics Mirror** sets what Unity's own physics sees of them,
as in [3D](../physics/plain-code.md#unitys-own-physics):

| Physics Mirror | What Unity's 2D physics sees |
|---|---|
| **Off** (the default) | The colliders of an object with a `PurrRigidbody2D`, on it or above it, are turned off when the object first shows, and cost Unity's physics nothing. A collider with no body (scenery) stays on, in both the match and Unity: a Unity `Rigidbody2D` lands on the level with nothing set up, and passes through what the match moves |
| **When Asked** | Every collider stays on, and Unity is told where the moved ones are when a plain `Physics2D.Raycast` (or another query) or Unity's own step asks, so a frame that asks nothing pays nothing |
| **Every Frame** | Unity is told in each frame that moved a collider, at a cost in each such frame |

### Good to know

- An object with `UnityOnlyPhysics` or a Unity `Rigidbody2D`, on it or above it, has none of its colliders touched.
- Under Off, colliders turned off stay off when the game ends, and scenery your simulated code turns off stays on for
  Unity.
- With the mirror on, a collider your simulated code turns off is turned off for Unity too, so a plain query misses it.
- With the mirror on, a simulated body's colliders are static colliders to Unity, so a Unity `Rigidbody2D` resting on
  one isn't woken or carried along as it moves.
- With the mirror on, a plain `Physics2D.Raycast` meets the collider of a body that isn't `simulated`, where the
  match's queries don't.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Reading physics from a HUD

In plain code, including a view, a node's floor query and rigid body velocity belong to Godot, not the match, so a
character can report false while standing on a platform and a moving ball can report zero speed. Save the value in a
simulated field in the simulated tick (for example `grounded = is_on_floor()` right after `move_and_slide()`), and read
that field from the HUD. The full pattern is on the [3D page](../physics/plain-code.md#reading-physics-from-a-hud).

In both 2D and 3D, the build flags plain reads of character contacts, character velocity and rigid body velocities
where it can identify the simulated body (PGD0115 in GDScript, PGC0010 in C#). Give HUD parameters the simulated
script's type. A dynamic lookup such as `get_node("Player").is_on_floor()` can still return Godot's local result
without a diagnostic.

## Godot's own physics

Godot's own physics never moves a simulated body. The runner freezes each `RigidBody2D` it shows and sets each node's
place from its body.
{% endtab %}
{% tab title="Three.js" %}
`@purrnet/three` shows each 2D body at `(x, y, 0)`, turned about z, and moves its model from the body every frame. For
everything else that runs on this machine only, see [What only this machine shows](../../simulated-code/views.md).
{% endtab %}
{% endtabs %}

## Next

- [What only this machine shows](../../simulated-code/views.md) for views and local code in general.
- [Where it differs from your engine](differences.md).
