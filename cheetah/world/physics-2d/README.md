---
description: Make 2D bodies that fall, collide and jump, the same way on every machine.
---

# 2D physics

Give your 2D game bodies that fall, collide, bounce and turn. They move the same way on every machine, so you write no
networking code for them.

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

## Make a body that falls and collides

Start from a project that already runs a match, such as [Your first game](../../getting-started/your-first-game.md).

{% tabs %}
{% tab title="Unity" %}
1. Make a sprite for the ground and add a `BoxCollider2D`. A 2D collider with no body is scenery: it never falls.
2. Make a second sprite above it, and add a `BoxCollider2D`.
3. On the second sprite, choose **Add Component > PurrNet Cheetah > Purr Rigidbody 2D**. This is its *body*, the part
   that physics moves.
4. Press **Play**. The sprite falls and lands on the ground.

You need no script for this. `PurrRigidbody2D` has the same fields and members as Unity's `Rigidbody2D`, but it is part
of the match. Use it in place of `Rigidbody2D` on everything the match moves.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In your main scene:

1. Add a `StaticBody2D` for the ground. Give it a `CollisionShape2D` child with a shape.
2. Add a `RigidBody2D` above it, also with a `CollisionShape2D` child and a shape. This is a *body*, a node that physics
   moves.
3. Press **F5**. The body falls and lands on the ground.

You need no script for this. To control the body from code, attach a script that extends `SimulatedRigidBody2D`, as in
the next section.
{% endtab %}
{% tab title="Three.js" %}
This makes a level and a box that falls onto it. The box also has a `jump` method, explained in the next section.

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

What's new here:

- `defineEntity` makes a kind of object. Give it a `Physics2D.Body` and one or more colliders, which are its shape.
- `Level` is `static`, so it never moves. Its `TilemapCollider` is a grid of square tiles, with a gap in the top row.
- `Jumper` is a box that falls. `fixedRotation: true` keeps it from turning.
- `Stage` spawns both when the match starts.
{% endtab %}
{% endtabs %}

## Make it jump

To move a body, push it. An *impulse* is a push given all at once.

{% tabs %}
{% tab title="Unity" %}
Add this script to the sprite that falls:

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

- `SimulatedIdentity` makes the script part of the match.
- `[Simulate]` runs `Jump` once every *tick*, a fixed step of the match's time.
- While `wantsToJump` is set, the body is pushed up every tick. Set it from your game's input.
{% endtab %}
{% tab title="Godot" %}
Save this as `jumper.gd` and attach it to the `RigidBody2D`:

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

- `SimulatedRigidBody2D` makes the script part of the match.
- `Simulated.on(tick, _jump)` runs `_jump` once every *tick*, a fixed step of the match's time.
- While `wants_to_jump` is set, the body is pushed up every tick. Set it from your game's input.
- The impulse is in pixels, so its number is large.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Jumper.cs` and attach it to the `RigidBody2D`:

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

- `SimulatedRigidBody2D` makes the script part of the match.
- `[Simulate]` runs `Jump` once every *tick*, a fixed step of the match's time.
- While `WantsToJump` is set, the body is pushed up every tick. Set it from your game's input.
- The impulse is in pixels, so its number is large.
{% endtab %}
{% tab title="Three.js" %}
In the code above, `JumperState` holds the jumper's own fields and methods.

- `@simulate` runs `jump` once every *tick*, a fixed step of the match's time.
- While `wantsToJump` is set, `body.impulse` pushes the body up every tick. Set it from your game's input.
{% endtab %}
{% endtabs %}

Push the body, and don't move the object's transform yourself. After each physics step, the transform is set from the
body. [Push and move bodies](moving-bodies.md) shows the other ways to move one.

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Units and directions

Distances are pixels, as in Godot, and y points down. 100 pixels are a meter. Gravity is the project's 2D gravity: 980
pixels per second squared, downward.
{% endtab %}
{% tab title="Three.js" %}
## Units and directions

Distances are meters, and y points up. Gravity is `Physics2D.gravity`, which is `(0, -10)` by default.

`@purrnet/three` shows a 2D body at `(x, y, 0)`, turned about z.
{% endtab %}
{% endtabs %}

## Find what you need

| You want to | Read |
|---|---|
| Choose a body and its shape | [Bodies and colliders](bodies-and-colliders.md) |
| Push a body, or send it to a place | [Push and move bodies](moving-bodies.md) |
| Know when two things touch | [Collisions and triggers](touches.md) |
| Cast a ray, or check for ground | [Raycasts and queries](queries.md) |
| Choose what collides with what | [Layers](layers.md) |
| Make a platformer character | [Characters](character.md) |
| Make platforms you jump up through | [One-way platforms](one-way-platforms.md) |
| Hold bodies together with hinges, springs or ropes | [Joints](joints.md) |
| Make shots hit what the shooter saw | [Lag compensation](hitting-what-a-player-saw.md) |
| Show a body's speed or place in the HUD | [Physics outside simulated code](plain-code.md) |
| Check why something behaves differently | [Differences from your engine](differences.md) |

## Details

- 2D physics works like [3D physics](../physics/README.md), with 2D shapes: boxes, circles, capsules, polygons and edges.
  Bodies move in x and y and turn about z.
- The match uses its own physics, built on the Box2D package. It is rolled back and replayed with the rest of the match,
  and checked every tick. [Why the match has its own physics](../physics/README.md#why-the-match-has-its-own-physics)
  explains the reason.

{% tabs %}
{% tab title="Unity" %}
- Keep your `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D`, `EdgeCollider2D` and Physics
  Material 2D as they are. The build reads them from your scenes.
- Use the package's 2D [joints](joints.md) between `PurrRigidbody2D`s.
- Unity's own 2D physics still runs as your project has it. An object with a Unity `Rigidbody2D` belongs to Unity, and
  its physics isn't part of the match.
- A project can have both 2D and 3D physics. The match gets both automatically.
{% endtab %}
{% tab title="Godot / Godot C#" %}
- The script bases are `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D`, `SimulatedCharacterBody2D` and
  `SimulatedArea2D`. Add `CollisionShape2D` or `CollisionPolygon2D` children, and set up the Inspector as usual.
- Plain `StaticBody2D` and `TileMapLayer` nodes in your main scene are part of the match. They need no script.
- A game has 2D physics or 3D physics, not both.
{% endtab %}
{% tab title="Three.js" %}
- A game has `Physics2D` or `Physics3D`, not both.
{% endtab %}
{% endtabs %}
