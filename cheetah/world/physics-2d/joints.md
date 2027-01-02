---
description: Hold 2D bodies together with hinges, ropes, springs, sliders and wheels.
---

# Joints

A joint holds two bodies together, or one body to a fixed point in the world. Use it for doors, cranes, cars and ropes.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Join two bodies

{% tabs %}
{% tab title="Unity" %}
1. Select one of the objects, and choose **Add Component > PurrNet Cheetah > Purr Hinge Joint 2D**, or another joint from the table.
2. Drag the other object into **Connected Rigid Body**. To hold the object to the world, leave it empty.

Do you already have Unity's joints? [Convert them](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click.

| Joint | What it is for |
|---|---|
| `PurrHingeJoint2D` | Turns around a point: doors, windmills |
| `PurrDistanceJoint2D` | Keeps a distance. With **Max Distance Only**, it is a rope |
| `PurrSpringJoint2D` | A spring |
| `PurrFixedJoint2D` | Holds two bodies as they are |
| `PurrSliderJoint2D` | Slides along a line: lifts, rails |
| `PurrWheelJoint2D` | A wheel with suspension |
| `PurrFrictionJoint2D` | Slows two bodies against each other |

They work as Unity's joints with the same names, and have the same settings.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Add one of Godot's 2D joints to your scene.
2. Set **Node A** and **Node B** to two bodies. To hold a body to the world, leave one of them empty.

| Joint | What it is for |
|---|---|
| `PinJoint2D` | Turns around a point: doors, windmills. **Angular Limit** and **Motor** work |
| `GrooveJoint2D` | Slides along a line: lifts, rails |
| `DampedSpringJoint2D` | A spring. Its **Stiffness** must be above 0 |
{% endtab %}
{% tab title="Three.js" %}
Call a joint function in simulated code. This windmill joins an arm to a hub, and a motor turns it:

{% code title="windmill.ts" %}
```ts
import {
    defineEntity, Events, on, Physics2D, Simulated, Vec2,
} from "@purrnet/cheetah";

const Hub = defineEntity({
    body: new Physics2D.Body({ type: "static" }),
    circle: new Physics2D.CircleCollider({ radius: 0.2 }),
});

const Arm = defineEntity({
    body: new Physics2D.Body(),
    box: new Physics2D.BoxCollider({ size: new Vec2(1.5, 0.3) }),
});

export class Windmill extends Simulated {
    @on(Events.Started) static build() {
        const hub = Hub.spawn({ position: new Vec2(6, 4) });
        const arm = Arm.spawn({ position: new Vec2(6.75, 4) });
        Physics2D.hingeJoint(hub, arm, {
            anchorB: new Vec2(-0.75, 0),
            enableMotor: true, motorSpeed: 2, maxMotorTorque: 50,
        });
    }
}
```
{% endcode %}

| Function | What it is for |
|---|---|
| `hingeJoint` | Turns around a point: doors, windmills |
| `distanceJoint` | Keeps a distance. Limits make it a rope, and `hertz` makes it a spring |
| `sliderJoint` | Slides along a line: lifts, rails |
| `fixedJoint` | Holds two bodies together |
| `wheelJoint` | A wheel with suspension |
| `motorJoint` | Moves a body toward a place relative to another |

All take `anchorA`, `anchorB`, `angleA`, `angleB`, `collideConnected` and `enabled`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Break or change a joint

Get the joint in an `[On<Events.Spawned>]` method, and use it in simulated code. This crane drops its load when its owner presses Space:

```csharp
public class Crane : SimulatedIdentity
{
    PurrHingeJoint2D hinge;

    [On<Events.Spawned>]
    void Begin() => hinge = GetComponent<PurrHingeJoint2D>();

    [Simulate]
    void Release()
    {
        if (Input.GetKeyDown(KeyCode.Space) && hinge != null)
            Destroy(hinge);
    }
}
```

You can also set the motor, the limits and most other settings, and read `jointAngle` or `reactionForce`.

## Make a rope that snaps

Use a `PurrDistanceJoint2D` with **Max Distance Only** on, and set its **Break Force**. The load moves freely until the rope is tight. A force above the limit breaks the rope.

Test the limit with real pulls. A short push can be over before the check, which happens at the end of the physics step.
{% endtab %}
{% tab title="Godot" %}
{% version range="<=0.60.0" %}
## Add a joint during play

Put the joint and its bodies in a scene whose root has a simulated script, and instantiate that scene. Your code can't add or change a joint between bodies that already exist.
{% endversion %}
{% version range=">0.60.0" %}
## Grab and let go

This player presses a key to grab the crate in front of them, where they hit it, and presses it again to let go. Add a `grab` action to your Input Map first.

{% code title="grabber_2d.gd" %}
```gdscript
class_name Grabber2D
extends SimulatedCharacterBody2D

var held: PinJoint2D


#@simulate
func _grab(_delta: float) -> void:
	if not Input.is_action_just_pressed("grab"):
		return
	if held != null:   # Let go
		held.queue_free()
		held = null
		return
	var query := PhysicsRayQueryParameters2D.create(global_position, global_position + Vector2.from_angle(global_rotation) * 100.0)
	query.exclude = [get_rid()]
	var hit := get_world_2d().direct_space_state.intersect_ray(query)
	if hit and hit.collider is RigidBody2D:
		held = PinJoint2D.new()
		add_child(held)
		held.global_position = hit.position
		held.node_a = get_path()
		held.node_b = hit.collider.get_path()
```
{% endcode %}

* **Place the joint, then join it.** It holds the two bodies as they are at that moment.
* **To hold another body,** set `node_b` again. `NodePath()` holds to the world.
* **To let go,** call `queue_free()` on the joint. Both bodies stay.
* **To make it break,** call `held.set_meta("purr_break_force", 400.0)`.
* **Joints are part of the match.** Everyone sees the same grab, also players who join later.

The same works on a joint in your scene: export a field for it, such as `@export var pin: PinJoint2D`, drop the joint there in the Inspector, and set `pin.motor_enabled = true`.

Both bodies can react to a break with `#@on(joint_broke)`.
{% endversion %}
{% endtab %}
{% tab title="Godot C#" %}
{% version range="<=0.60.0" %}
## Add a joint during play

Put the joint and its bodies in a scene whose root has a simulated script, and instantiate that scene. Your code can't add or change a joint between bodies that already exist.
{% endversion %}
{% version range=">0.60.0" %}
## Grab and let go

This player presses a key to grab the crate in front of them, where they hit it, and presses it again to let go. Add a `grab` action to your Input Map first.

{% code title="Grabber2D.cs" %}
```csharp
public partial class Grabber2D : SimulatedCharacterBody2D
{
    public PinJoint2D Held;

    [Simulate]
    void Grab()
    {
        if (!Input.IsActionJustPressed("grab"))
            return;
        if (Held != null) // Let go
        {
            Held.QueueFree();
            Held = null;
            return;
        }
        var query = PhysicsRayQueryParameters2D.Create(GlobalPosition, GlobalPosition + Vector2.FromAngle(GlobalRotation) * 100f);
        query.Exclude = new Godot.Collections.Array<Rid> { GetRid() };
        var hit = GetWorld2D().DirectSpaceState.IntersectRay(query);
        if (hit.Count > 0 && (Node)hit["collider"] is RigidBody2D body)
        {
            Held = new PinJoint2D();
            AddChild(Held);
            Held.GlobalPosition = (Vector2)hit["position"];
            Held.NodeA = GetPath();
            Held.NodeB = body.GetPath();
        }
    }
}
```
{% endcode %}

* **Place the joint, then join it.** It holds the two bodies as they are at that moment.
* **To hold another body,** set `NodeB` again. `new NodePath()` holds to the world.
* **To let go,** call `QueueFree()` on the joint. Both bodies stay.
* **To make it break,** call `Held.SetMeta("purr_break_force", 400f)`.
* **Joints are part of the match.** Everyone sees the same grab, also players who join later.

The same works on a joint in your scene: export a field for it, such as `[Export] public PinJoint2D Pin;`, drop the joint there in the Inspector, and set `Pin.MotorEnabled = true`.

Both bodies can react to a break with `[On<Events.JointBroke2D>]`. In a game with `shards`, your code can't add or change joints yet.
{% endversion %}
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [Joint settings](joints/details.md): what your code can use, rails, and the differences from Unity.
{% endtab %}
{% endtabs %}

* [Push and move bodies](moving-bodies.md): move what you joined.
* [Joints in 3D](../physics/joints.md): hold bodies together with hinges, springs and motors.
