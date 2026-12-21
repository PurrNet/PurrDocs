---
description: What a HUD, a camera, a view or your engine's own physics sees of the match's 3D bodies, and why plain code can read them but not change them.
---

# Physics outside simulated code

Not all of your code is simulated. A HUD, a camera, a sound or a view runs on this machine only, and your engine's own
physics engine is still there too. This page covers what that code sees of the match's bodies.

The rule underneath all of it: plain code can **read** the match's bodies, but can't **change** them. A change made by
plain code would happen on one machine only, and the match has to be the same on all of them. Change bodies in
simulated code, from what an input or a command tells it.

{% tabs %}
{% tab title="Unity" %}
## Reading a body from a plain script

In a script that isn't simulated (a HUD, a camera, a sound) and in a `[View]` method, these `PurrRigidbody` members
are the match's values as the frame shows them, between two ticks just as the object's Transform is:
`linearVelocity` (and `velocity`), `angularVelocity`, `position`, `rotation`, `isKinematic`, `useGravity`,
`linearDamping` (`drag`), `angularDamping` (`angularDrag`), `IsSleeping()`, `mass`, `automaticCenterOfMass` and
`centerOfMass`. So `body.linearVelocity.magnitude` in a speedometer is the ball's speed:

```csharp
public class Speedometer : MonoBehaviour
{
    public PurrRigidbody body;   // set in the Inspector
    public UnityEngine.UI.Text speed;

    void Update() => speed.text = body.linearVelocity.magnitude.ToString("0.0");
}
```

The members the match has nothing for (`interpolation`, the inertia, the speed limits) read Unity's default there.
With no game running, each reads what the Inspector has.

## A plain script can't change a body

Setting one of those members, `AddForce` and the other pushes, `MovePosition`, `MoveRotation`, `Move`, `Sleep` and
`WakeUp` are left undone when plain code calls them. The Console says so once for each member, as an error pointing at
the object:

> Plain C# called AddForce on Ball's PurrRigidbody, which the simulation's physics moves: it is left as the match has
> it, here and on every machine. Change it in a [Simulate] method of a simulated class on the object
> (`GetComponent<PurrRigidbody>()` there), from what an input or a [Command] tells it. Said once

## Joints from a plain script

A plain script reads a joint's live values too. On a 3D `PurrJoint`, `currentForce` and `currentTorque`, and a
`PurrHingeJoint`'s `angle` and `velocity`, read the match's live values as the frame shows them. Settings changed in
code (such as `motor`) read what the Inspector has. Setting a joint member from plain C# while the game runs is left
undone and reported, as a body's is.

## Touch messages in plain scripts

The match sends the marked messages ([Collisions and triggers](touches.md)). A plain script's `OnCollisionEnter` (or
another of the six) on a simulated object, or on one of its colliders' objects, runs only when a Unity `Rigidbody`
touches the collider, never for the match's touches. The editor says so once for each class when the object first
shows, with the `[On<Events.Touched>, Local]` (or `[On<Events.Parted>, Local]`) method to write in the object's
simulated class instead.

## Unity's own physics

The package does nothing to Unity's own physics. A simulated object has no `Rigidbody`, so Unity's physics has no
body to move. Unity's physics steps as your project has it (`Physics.simulationMode` is never set, and nothing calls
`Physics.Simulate`), and a Unity `Rigidbody` falls, bounces and sends its messages as in any Unity project.

What the two share is Unity's colliders. On the `PurrRunner`, **Physics Mirror** sets what Unity's own physics sees of
the match's objects:

```csharp
runner.physicsMirror = PhysicsMirror.Off;        // the default
runner.physicsMirror = PhysicsMirror.WhenAsked;  // a plain Physics.Raycast finds the match's bodies where they are
runner.physicsMirror = PhysicsMirror.EveryFrame; // ...and the Physics Debugger, in every frame
```

| Physics Mirror | What Unity's physics sees |
|---|---|
| **Off** (the default) | The colliders of an object with a `PurrRigidbody` or a `CharacterController`, on it or above it, are turned off when the object first shows, and cost Unity's physics nothing. A collider with no body (scenery) stays on, in both the match and Unity: debris, a ragdoll or an effect's Unity `Rigidbody` lands on the level with nothing set up, and passes through what the match moves |
| **When Asked** | Every collider stays on, and Unity is told where the moved ones are when a plain `Physics.Raycast` (or another query) or Unity's own step asks, so a frame that asks nothing pays nothing. Use it where plain C# must meet a simulated body: a cursor's ray onto a unit, a hover outline |
| **Every Frame** | Unity is told in each frame that moved a collider, so the Physics Debugger is right in every frame, at a cost in each such frame |

Simulated code's queries are the match's own and need no mirror. An object with `UnityOnlyPhysics` or a Unity
`Rigidbody`, on it or above it, has none of its colliders touched, whatever the mirror says.

### Good to know

- **Off is a setting for a whole game.** It is read when each object first shows, so a change while the game runs
  only reaches objects shown after it. Colliders it turned off stay off when the game ends.
- **Under Off, a simulated body's own Unity colliders answer nothing to plain C#.** `collider.bounds` is empty, and a
  plain script's `body.ClosestPointOnBounds(p)` gives back `p`. In simulated code they are the match's and unchanged.
- **Scenery the match turns off stays on for Unity.** A `Collider` your simulated code turns off
  (`GetComponent<Collider>().enabled = false;`) still stops a Unity `Rigidbody`.
- **With the mirror on, a simulated body's colliders are static colliders to Unity**, moved by their Transform each
  frame. A Unity `Rigidbody` resting on one isn't woken or carried along as it moves, and a moved static collider costs
  Unity's physics more than a kinematic body's would.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Reading physics from a HUD

In plain code, including a view, a node's floor query and rigid body velocity belong to Godot, not the match. So a
character can report false while standing on a platform, and a moving ball can report zero speed.

Save the value in a simulated field and read that field from the HUD once the frame is shown:

- On a character, declare `var grounded := false` and set `grounded = is_on_floor()` immediately after
  `move_and_slide()` in the simulated tick. In C#, use `public bool Grounded;` and `Grounded = IsOnFloor();` after
  `MoveAndSlide();`. The HUD reads `player.grounded` or `player.Grounded`.
- On a rigid body, declare `var shot_speed := 0.0` and set `shot_speed = linear_velocity.length()` in the simulated
  tick. In C#, use `public float ShotSpeed;` and `ShotSpeed = LinearVelocity.Length();`. The HUD reads
  `ball.shot_speed` or `ball.ShotSpeed`. This samples the speed at that line; a later impulse or collision can change
  it.

In both 2D and 3D, the build flags plain reads of character contacts, character velocity and rigid body velocities
where it can identify the simulated body (PGD0115 in GDScript, PGC0010 in C#). Give HUD parameters the simulated
script's type. A dynamic lookup such as `get_node("Player").is_on_floor()` can still return Godot's local result
without a diagnostic.

## Godot's own physics

Godot's own physics never moves a simulated body. The runner freezes each rigid body it shows and sets its place
from the match, with the scale the scene gives it.
{% endtab %}
{% tab title="Three.js" %}
`@purrnet/three` moves each entity's model from its body every frame, so your Three.js scene always shows where the
match's bodies are. For everything else that runs on this machine only, see [What only this machine
shows](../../simulated-code/views.md).
{% endtab %}
{% endtabs %}

## Next

- [What only this machine shows](../../simulated-code/views.md) for views and local code in general.
- [Where it differs from your engine](differences.md).
