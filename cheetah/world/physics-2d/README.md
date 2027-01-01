---
description: Make 2D bodies that fall, collide and jump, the same way on every machine.
---

# 2D physics

Use your engine's 2D bodies and colliders as you always do. Cheetah simulates them the same way on every machine, so you write no networking code for them.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. Make your 2D game with 3D bodies that stay in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or the **Plane** of a Purr Body.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endtab %}
{% endtabs %}

## Make a body that falls

{% tabs %}
{% tab title="Unity" %}
1. Create a sprite for the ground, and add a `BoxCollider2D`. A collider without a body is scenery, so it never falls.
2. Create a second sprite above it, and add a `BoxCollider2D`.
3. On the second sprite, choose **Add Component > PurrNet Cheetah > Purr Rigidbody 2D**. It has the same fields and members as Unity's `Rigidbody2D`, but it is part of the match.
4. Press **Play**. The sprite falls and lands on the ground.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In your main scene:

1. Add a `StaticBody2D` for the ground, with a `CollisionShape2D` child.
2. Add a `RigidBody2D` above it, also with a `CollisionShape2D` child.
3. Press **F5**. The body falls and lands on the ground.
{% endtab %}
{% tab title="Three.js" %}
`defineEntity` puts a body and its colliders on an object. This makes a floor out of tiles, and a box that falls onto it:

{% code title="stage.ts" %}
```ts
import { defineEntity, Events, on, Physics2D, Simulated, Vec2 } from "@purrnet/cheetah";
import { JumperState } from "./jumper.js";

export const Level = defineEntity({
    body: new Physics2D.Body({ type: "static" }),
    tiles: new Physics2D.TilemapCollider({
        columns: 10, rows: 1,
        tileSize: new Vec2(1, 1), offset: new Vec2(-5, -1),
        solid: [1, 1, 1, 1, 1, 1, 0, 1, 1, 1],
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
{% endcode %}
{% endtab %}
{% endtabs %}

## Make it jump

{% tabs %}
{% tab title="Unity" %}
Add this script to the sprite that falls. It jumps when its owner presses Space:

```csharp
public class Jumper : SimulatedIdentity
{
    PurrRigidbody2D rb;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void Jump()
    {
        if (Input.GetKeyDown(KeyCode.Space))
            rb.AddForce(Vector2.up * 5, ForceMode2D.Impulse);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Attach this script to the `RigidBody2D`. It jumps when its owner presses Space:

{% code title="jumper.gd" %}
```gdscript
class_name Jumper
extends SimulatedRigidBody2D


#@simulate
func _jump(_delta: float) -> void:
	if Input.is_action_just_pressed("ui_accept"):
		apply_central_impulse(Vector2.UP * 500.0)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to the `RigidBody2D`. It jumps when its owner presses Space:

{% code title="Jumper.cs" %}
```csharp
public partial class Jumper : SimulatedRigidBody2D
{
    [Simulate]
    void Jump()
    {
        if (Input.IsActionJustPressed("ui_accept"))
            ApplyCentralImpulse(Vector2.Up * 500f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
This is the `JumperState` of the box above. It jumps when its owner presses Space:

{% code title="jumper.ts" %}
```ts
import { Input, Physics2D, simulate, Simulated, Vec2, type Devices } from "@purrnet/cheetah";

export class Controls extends Input {
    jump = false;

    sample(devices: Devices) {
        this.jump = devices.keyboard.space.pressed;
    }
}

export class JumperState extends Simulated {
    held = false;

    @simulate jump(body: Physics2D.Body, controls: Controls) {
        if (controls.jump && !this.held) body.impulse = new Vec2(0, 5);
        this.held = controls.jump;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
It also jumps in the air. To allow only one jump, [check for the ground](queries.md) first.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Move the body, not its transform.** Setting the transform teleports it, as in Unity. See [Push and move bodies](moving-bodies.md).
* **Keep your 2D colliders and Physics Material 2D as they are.** For bodies and joints, use the ones under **PurrNet Cheetah**. You can [convert the ones you have](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click.
* **A Unity `Rigidbody2D` isn't part of the match.** Use one for things that only this player sees, such as debris.
* **You can use 2D and 3D physics in the same game.**
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **A script on a body extends its simulated version:** `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D`, `SimulatedCharacterBody2D` or `SimulatedArea2D`.
* **Nodes without a script work too:** `StaticBody2D`, `RigidBody2D` and `TileMapLayer` nodes in your main scene are part of the match.
* **Distances are pixels,** as in Godot. 100 pixels are a meter, and gravity is the 2D gravity of your project.
* **A game has 2D physics or 3D physics,** not both.
{% endtab %}
{% tab title="Three.js" %}
* **Distances are meters, and y points up.** Gravity is `Physics2D.gravity`, which is `(0, -10)` by default.
* **Your renderer shows the bodies.** `@purrnet/three` shows a body at `(x, y, 0)`, turned around z. `@purrnet/pixi` and `@purrnet/phaser` show it in pixels.
* **A game has `Physics2D` or `Physics3D`,** not both.
{% endtab %}
{% endtabs %}

## Next

* [Bodies and colliders](bodies-and-colliders.md): choose a body and its shape.
* [Collisions and triggers](touches.md): pick up a coin, or take damage.
* [Raycasts and queries](queries.md): check for the ground, or find who is near.
* [Characters](character.md): make a platformer character.
