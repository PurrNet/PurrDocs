---
description: The match has its own deterministic 3D physics, so bodies fall, collide and are held by joints the same way on every machine.
---

# Physics

Cheetah's match has its own 3D physics, built on the Box3D package. Bodies fall, collide, slide and hang from joints
exactly the same way on every machine. Like the rest of the match, the physics is rolled back and replayed with it,
and checked every tick.

You don't have to learn a new editor workflow for this. You make bodies and colliders with your engine's own tools,
and your simulated code pushes them, asks the world what is where, and hears what touched what. Making a 2D game? Read
[2D physics](../physics-2d/README.md) instead.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
3D physics is only partly available in Unreal so far. Bodies, simple collision, scenery, Landscapes, a level's Physics
Constraints, touches, line and sphere traces, and sphere and box overlaps work. Complex collision on simulated Actors
and a Landscape's holes aren't built yet, and the names of the Unreal parts may still change.
{% endhint %}
{% endtab %}
{% endtabs %}

## Why the match has its own physics

Every machine runs the same match. When a player's input arrives late, Cheetah rolls the match back and replays the
ticks since, and the result has to be the same on every machine, down to the last bit. Your engine's built-in physics
can't promise that: it runs on its own clock on each machine and can't be rewound and replayed tick by tick.

So the match steps a physics of its own as part of each tick. A body's place and speed are part of the match like any
simulated field: a snapshot, a rollback and a player who joins later all have them. Your engine keeps showing the
objects, and the match tells it where they are.

{% tabs %}
{% tab title="Unity" %}
Your scenes keep their `BoxCollider`, `SphereCollider`, `CapsuleCollider`, `MeshCollider`, `TerrainCollider` and
`CharacterController` as you made them. What the match moves gets the package's body beside them: a `PurrRigidbody`,
which has the fields and members of Unity's `Rigidbody`. Bodies are held together by the package's joints
(`PurrHingeJoint` and the others), each with the fields and members of Unity's joint of the same name. When purr builds
the game, it bakes all of these into the match's own physics.

In simulated code you reach the `PurrRigidbody`, call `Physics.Raycast`, and hear `OnCollisionEnter` and
`OnTriggerEnter` just as a normal Unity script does.

Unity's own physics is left exactly as your project has it. A `Rigidbody` of Unity's own belongs to Unity, and the
match has nothing of its object. These pages say what is taken, what is refused and what to write instead, and where
the match's physics behaves differently from Unity's PhysX.
{% endtab %}
{% tab title="Godot / Godot C#" %}
You make the bodies with Godot's nodes: extend a simulated body ([which one](../../simulated-code/simulated-scripts.md)),
add `CollisionShape3D` children, and set up the Inspector as usual. Plain `StaticBody3D` nodes of your main scene are
in the match by themselves, and so are `RigidBody3D` and `AnimatableBody3D` nodes with no script.

Godot's own physics never moves a simulated body. The runner freezes rigid bodies and updates the nodes' transforms
from the match.
{% endtab %}
{% tab title="Three.js" %}
You put a body and its colliders on an entity with `defineEntity`, beside the entity's state (a class that extends
`Simulated`), and spawn it from simulated code. `@purrnet/three` moves the entity's model from its body every frame.
{% endtab %}
{% endtabs %}

## A crate that jumps

Here is the smallest useful setup: a crate that falls onto the floor and, when its `wantsToJump` field is set, is
kicked upward by an impulse every tick.

{% tabs %}
{% tab title="Unity" %}
Make a cube, add **Add Component > PurrNet Cheetah > Purr Rigidbody** beside its `BoxCollider`, and add this script.
Anything with a collider and no `PurrRigidbody` (a floor, say) is static scenery the crate lands on.

```csharp
public class Crate : SimulatedIdentity
{
    public bool wantsToJump;

    [Simulate]
    void Jump()
    {
        var rb = GetComponent<PurrRigidbody>();
        if (wantsToJump)
            rb.AddForce(Vector3.up * 5, ForceMode.Impulse);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Save this as `crate.gd` on a `RigidBody3D` with a `CollisionShape3D` child. A plain `StaticBody3D` floor in your main
scene is in the match by itself.

{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedRigidBody3D

var wants_to_jump := false


func _ready() -> void:
	Simulated.on(tick, _jump)


func _jump(_delta: float) -> void:
	if wants_to_jump:
		apply_central_impulse(Vector3.UP * 5.0)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Crate.cs` on a `RigidBody3D` with a `CollisionShape3D` child. A plain `StaticBody3D` floor in your main
scene is in the match by itself.

{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedRigidBody3D
{
    public bool WantsToJump;

    [Simulate]
    void Jump()
    {
        if (WantsToJump)
            ApplyCentralImpulse(Vector3.Up * 5f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
The floor and the crate are entities. The crate has a dynamic body, a 1 meter box, and a second, smaller box on top
that is one more part of the same body. The `Level` class spawns both when the match starts.

```ts
import { defineEntity, Events, on, Physics3D, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class CrateState extends Simulated {
    wantsToJump = false;

    @simulate jump(body: Physics3D.Body) {
        if (this.wantsToJump) body.impulse = new Vec3(0, 5, 0);
    }
}

export const Floor = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(40, 1, 40) }),
});

export const Crate = defineEntity({
    crate: CrateState,
    body: new Physics3D.Body({ type: "dynamic" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(1, 1, 1), friction: 0.6, bounce: 0.2 }),
    top: new Physics3D.BoxCollider({ size: new Vec3(0.6, 0.6, 0.6), offset: new Vec3(0, 1.2, 0) }),
});

export class Level extends Simulated {
    @on(Events.Started) static build() {
        Floor.spawn({ position: new Vec3(0, -0.5, 0) });
        Crate.spawn({ position: new Vec3(0, 4, 0), crate: { wantsToJump: true } });
    }
}
```
{% endtab %}
{% endtabs %}

Notice that the code pushes the body, not the object's transform. The physics writes the transform from the body
after each step, so a transform you set yourself would just be overwritten. [Bodies and
colliders](bodies-and-colliders.md) explains why.

## What's in this section

Read these roughly in order. The first three cover what most games need.

- [Bodies and colliders](bodies-and-colliders.md): the kinds of bodies, the shapes they can have, and exactly what
  the build takes from your scene.
- [Pushing and moving bodies](moving-bodies.md): forces, impulses, speeds, sending a body to a place, blasts, and
  reaching other objects' bodies.
- [Collisions and triggers](touches.md): hearing when two colliders start and stop touching.
- [Queries and raycasts](queries.md): asking the world what is where, with rays, shape casts and overlaps.
- [Layers](layers.md): choosing what meets what, and turning a collider off or into a trigger from code.
- [Joints](joints.md): hinges, welds, springs, sliders and ropes, and joints that break.
- [Characters](character.md): a capsule your code walks, with slopes, steps, moving platforms and pushing.
- [Hitting what a player saw](hitting-what-a-player-saw.md): checking a shot against the world as the shooter saw it.
- [Physics outside simulated code](plain-code.md): what a HUD, a camera or your engine's own physics sees of the
  match's bodies.
- [Where it differs from your engine](differences.md): the small ways the match's physics behaves differently from
  your engine's, and what isn't carried yet.
