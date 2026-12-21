---
description: A 2D game's match has its own deterministic 2D physics, so bodies move, collide and turn the same way on every machine.
---

# 2D physics

A 2D game's match has a 2D physics of its own, built on the Box2D package. Bodies move in x and y and turn about z,
exactly the same way on every machine. Like the rest of the match, the physics is rolled back and replayed with it,
and checked every tick.

Bodies, colliders, queries, touches, joints and layers work as they do in [3D physics](../physics/README.md), with 2D
shapes: boxes, circles, capsules, polygons and edges. This section covers what 2D has of its own, so if you haven't
read the 3D overview, [why the match has its own physics](../physics/README.md#why-the-match-has-its-own-physics) is a
good place to start.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Your scenes keep their `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D`,
`EdgeCollider2D` and Physics Material 2D as you made them. What the match moves gets the package's body beside them: a
`PurrRigidbody2D`, which has the fields and members of Unity's `Rigidbody2D`, held together by the package's 2D
joints. When purr builds the game, it bakes them into the match's own 2D physics.

A project with both 2D and 3D physics gets both automatically. A game can even be its scenes alone: objects with these
components and no script of yours build and play.

Unity's own 2D physics is left as your project has it. A `Rigidbody2D` of Unity's own belongs to Unity, and the match
has nothing of its object. These pages say what is taken, what is left to Unity and what to do instead, and where the
match behaves differently from Unity's own 2D physics.
{% endtab %}
{% tab title="Godot / Godot C#" %}
You make the bodies with Godot's 2D nodes, as for [3D](../physics/README.md): extend `SimulatedRigidBody2D`,
`SimulatedAnimatableBody2D`, `SimulatedCharacterBody2D` or `SimulatedArea2D`, add `CollisionShape2D` and
`CollisionPolygon2D` children, and set up the Inspector as usual. Plain `StaticBody2D` and `TileMapLayer` nodes of your
main scene are in the match by themselves. A game has 2D physics or 3D, not both.

**Distances are pixels, as in Godot.** 100 pixels are a meter, and gravity is the project's 2D gravity (980 pixels per
second squared, downward). Places and rotations are Godot's, with y pointing down.
{% endtab %}
{% tab title="Three.js" %}
You put a `Physics2D.Body` and its colliders on an entity with `defineEntity`, as in 3D. A game has `Physics2D` or
`Physics3D`, not both.

Distances are meters, with y pointing up, and gravity is `Physics2D.gravity` (`(0, -10)` by default). `@purrnet/three`
shows a 2D body at `(x, y, 0)`, turned about z.
{% endtab %}
{% endtabs %}

## A jumper

Here is the smallest useful setup: a body that lands on the ground and, when its `wantsToJump` field is set, is kicked
upward by an impulse every tick.

{% tabs %}
{% tab title="Unity" %}
Make a sprite, add **Add Component > PurrNet Cheetah > Purr Rigidbody 2D** beside its `BoxCollider2D`, and add this
script. Anything with a 2D collider and no `PurrRigidbody2D` (the ground, say) is static scenery.

```csharp
public class Jumper : SimulatedIdentity
{
    public bool wantsToJump;

    [Simulate]
    void Jump()
    {
        var rb = GetComponent<PurrRigidbody2D>();
        if (wantsToJump)
            rb.AddForce(Vector2.up * 5, ForceMode2D.Impulse);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Save this as `jumper.gd` on a `RigidBody2D` with a `CollisionShape2D` child. The impulse is in pixels, so it is 100
times the 3D crate's.

{% code title="jumper.gd" %}
```gdscript
class_name Jumper
extends SimulatedRigidBody2D

var wants_to_jump := false


func _ready() -> void:
	Simulated.on(tick, _jump)


func _jump(_delta: float) -> void:
	if wants_to_jump:
		apply_central_impulse(Vector2.UP * 500.0)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Jumper.cs` on a `RigidBody2D` with a `CollisionShape2D` child. The impulse is in pixels, so it is 100
times the 3D crate's.

{% code title="Jumper.cs" %}
```csharp
public partial class Jumper : SimulatedRigidBody2D
{
    public bool WantsToJump;

    [Simulate]
    void Jump()
    {
        if (WantsToJump)
            ApplyCentralImpulse(Vector2.Up * 500f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
The level is a static tilemap with a gap in its top row, and the jumper is a box that doesn't turn. The `Stage` class
spawns both when the match starts.

```ts
import { defineEntity, Events, on, Physics2D, simulate, Simulated, Vec2 } from "@purrnet/cheetah";

export class JumperState extends Simulated {
    wantsToJump = false;

    @simulate jump(body: Physics2D.Body) {
        if (this.wantsToJump) body.impulse = new Vec2(0, 5);
    }
}

export const Level = defineEntity({
    body: new Physics2D.Body({ type: "static" }),
    tiles: new Physics2D.TilemapCollider({
        columns: 10, rows: 2, tileSize: new Vec2(1, 1), offset: new Vec2(-5, -2),
        solid: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 1, 1, 1, 1],
    }),
});

export const Jumper = defineEntity({
    state: JumperState,
    body: new Physics2D.Body({ fixedRotation: true }),
    box: new Physics2D.BoxCollider({ size: new Vec2(1, 1) }),
});

export class Stage extends Simulated {
    @on(Events.Started) static build() {
        Level.spawn({ position: new Vec2(0, 0) });
        Jumper.spawn({ position: new Vec2(0, 3) });
    }
}
```
{% endtab %}
{% endtabs %}

As in 3D, the code pushes the body, never the object's transform: the physics writes the transform from the body after
each step.

## What's in this section

- [Bodies and colliders](bodies-and-colliders.md): which body to use, the 2D shapes, and exactly what the build takes
  from your scene.
- [Pushing and moving bodies](moving-bodies.md): forces, impulses, pushes at a point, mass, and sending a body to a
  place.
- [Collisions and triggers](touches.md): hearing when two colliders start and stop touching.
- [Queries and raycasts](queries.md): rays, casts, overlaps, and asking what touches what.
- [Layers](layers.md): choosing what meets what, and changing it while the game runs.
- [Joints](joints.md): hinges, springs, sliders, wheels and ropes.
- [One-way platforms](one-way-platforms.md): platforms you jump up through and stand on.
- [Characters](character.md): a body your code walks, platformer style.
- [Hitting what a player saw](hitting-what-a-player-saw.md): checking a shot against the world as the shooter saw it.
- [Physics outside simulated code](plain-code.md): what a HUD or your engine's own physics sees of the match's bodies.
- [Where it differs from your engine](differences.md): the small ways the match's 2D physics behaves differently, and
  what isn't carried yet.
