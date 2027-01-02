---
description: Hold 3D bodies together with hinges, welds, sliders, springs and ropes, move them with motors, and react when a joint breaks.
---

# Joints

A joint holds two bodies together, or one body to a fixed point in the world. Use it for doors, chains, cranes and bridges.

## Join two bodies

{% tabs %}
{% tab title="Unity" %}
1. Select one of the objects, and choose **Add Component > PurrNet Cheetah > Purr Hinge Joint**, or another joint from the table.
2. Drag the other object into **Connected Body**. To hold the object to the world, leave it empty.

Do you already have Unity's joints? [Convert them](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click.

| Joint | What it is for |
|---|---|
| `PurrHingeJoint` | Turns about one axis: doors, wheels, levers |
| `PurrFixedJoint` | Holds two bodies as they are |
| `PurrSpringJoint` | Pulls two bodies together like a spring |
| `PurrCharacterJoint` | Swings and twists within limits: ragdolls |
| `PurrConfigurableJoint` | A slider, a rope, or any of the above. See [its motions](joints/details.md#set-up-a-configurable-joint) |

They work as Unity's joints with the same names, and have the same settings.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Add one of Godot's 3D joints to your scene. Its place and rotation are the anchor.
2. Set **Node A** and **Node B** to two bodies. To hold a body to the world, leave one of them empty.

| Joint | What it is for |
|---|---|
| `HingeJoint3D` | Turns about its z axis: doors, wheels, levers. **Angular Limit** and **Motor** work |
| `PinJoint3D` | Swings in every direction: a hanging hook |
| `SliderJoint3D` | Slides along its x axis: drawers, lifts |
| `ConeTwistJoint3D` | Swings and twists within limits: ragdolls |
| `Generic6DOFJoint3D` | Any of the above, or a weld. See [its axes](joints/details.md#set-up-a-generic6dofjoint3d) |

To hold two bodies as they are, add a `PurrJoint3D` child to any joint and tick **Fixed**.
{% endtab %}
{% tab title="Three.js" %}
Call a joint function in simulated code. This door is hinged to a post, and breaks off when something hits it hard:

{% code title="door.ts" %}
```ts
import {
    defineEntity, Events, on, Physics3D, Simulated, Vec3,
} from "@purrnet/cheetah";

export class DoorState extends Simulated {
    broken = false;

    @on(Physics3D.JointBroke) broke() {
        this.broken = true;
    }
}

const Post = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(0.3, 2, 0.3) }),
});

const Door = defineEntity({
    state: DoorState,
    body: new Physics3D.Body(),
    box: new Physics3D.BoxCollider({ size: new Vec3(1.2, 2, 0.1) }),
});

export class Hall extends Simulated {
    @on(Events.Started) static build() {
        const post = Post.spawn({ position: new Vec3(4, 1, 0) });
        const door = Door.spawn({ position: new Vec3(4.8, 1, 0) });
        Physics3D.hingeJoint(post, door, {
            anchorB: new Vec3(-0.8, 0, 0),
            breakForce: 500,
        });
    }
}
```
{% endcode %}

| Function | What it is for |
|---|---|
| `hingeJoint` | Turns about one axis: doors, levers |
| `fixedJoint` | Holds two bodies together |
| `sliderJoint` | Slides along a line: drawers, lifts |
| `ballJoint` | Swings in every direction: a hanging hook |
| `distanceJoint` | Keeps a distance. Limits make it a rope, and `hertz` makes it a spring |
| `wheelJoint` | A wheel with suspension and steering. For a whole car, see [Cars](cars.md) |

All take `anchorA`, `anchorB`, `rotationA`, `rotationB`, `collideConnected`, `breakForce` and `breakTorque`. Limits, springs and motors have their own options, such as `lowerAngle` or `motorSpeed`. Angles are in radians.
{% endtab %}
{% tab title="Unreal" %}
Use Unreal's **Physics Constraint**, as an Actor in the level or as a component. Its limits decide which joint it is:

| Free or limited | The joint |
|---|---|
| Nothing | A weld |
| One **Angular Limit** | A hinge: doors, levers |
| One **Linear Limit** | A slider: drawers, lifts |
| All three **Angular Limits** | A ball joint: a hanging hook |

Leave one of the two Actors empty to hold the other to the world. Other mixes, such as a slide with a turn, aren't supported.
{% endtab %}
{% endtabs %}

## Break a joint

{% tabs %}
{% tab title="Unity" %}
Set the joint's **Break Force** or **Break Torque**, and react in a script on the same object:

```csharp
public class BreakableDoor : SimulatedIdentity
{
    public AudioSource crack;
    public bool broken;

    [On<Events.JointBroke>]
    void OnJointBroke(Events.JointBroke joint) => broken = true;

    [On<Events.JointBroke>, Local]
    void Crack(Events.JointBroke joint) => crack.Play();
}
```

`joint` has the `force`, the `torque` and the `other` object. The method with `Local` is for sounds and effects.
{% endtab %}
{% tab title="Godot" %}
Add a `PurrJoint3D` child to the joint, and set its **Break Force** or **Break Torque**. Both bodies can react:

{% code title="door.gd" %}
```gdscript
class_name Door
extends SimulatedRigidBody3D

var broken := false


#@on(joint_broke)
func _snap(_other: Node3D, _force: Vector3, _torque: Vector3) -> void:
	broken = true
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Add a `PurrJoint3D` child to the joint, and set its **Break Force** or **Break Torque**. Both bodies can react:

{% code title="Door.cs" %}
```csharp
public partial class Door : SimulatedRigidBody3D
{
    public bool Broken;

    [On<Events.JointBroke>]
    void Snap(Events.JointBroke joint) => Broken = true;
}
```
{% endcode %}

`joint` has the `Force`, the `Torque` and the `Other` body.
{% endtab %}
{% tab title="Three.js" %}
Set `breakForce` in newtons or `breakTorque` in newton meters. Both entities can react with `@on(Physics3D.JointBroke)`, as the door above does. The event has the `force`, the `torque` and the `other` entity.
{% endtab %}
{% tab title="Unreal" %}
Turn on **Linear Breakable** or **Angular Breakable**, and set the threshold. Both Actors can react:

{% code title="BreakableDoor.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "BreakableDoor.generated.h"

UCLASS()
class ABreakableDoor : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() bool bBroken = false;

	ON(ConstraintBroken) void Snap(const FConstraintBroken& Broken)
	{
		bBroken = true;
	}
};
```
{% endcode %}

`Broken` has the `Force`, the `Torque` and the `Other` Actor. In a Blueprint, use **On Constraint Broken (Simulated)**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Drive a joint from code

This door opens while its owner holds E. Turn on **Use Motor** and **Use Limits** on the hinge, and give the motor a **Force**:

```csharp
public class PoweredDoor : SimulatedIdentity
{
    [Simulate]
    void Open()
    {
        var hinge = GetComponent<PurrHingeJoint>();
        if (hinge == null) return;   // it broke

        var motor = hinge.motor;
        motor.targetVelocity = Input.GetKey(KeyCode.E) ? 90 : -90;
        hinge.motor = motor;
    }
}
```

## Add and remove a joint

This object sticks to the first body it hits:

```csharp
public class Sticky : SimulatedIdentity
{
    [On<Events.Touched>]
    void OnCollisionEnter(Collision hit)
    {
        var body = hit.gameObject.GetComponent<PurrRigidbody>();
        if (body == null || GetComponent<PurrFixedJoint>() != null)
            return;
        var weld = gameObject.AddComponent<PurrFixedJoint>();
        weld.connectedBody = body;
        weld.breakForce = 1000;
    }
}
```

`Destroy(weld)` removes a joint. You can add every joint except a `PurrConfigurableJoint`.

{% version range="<=0.58.0" %}
Set the joint in the lines right after `AddComponent`. The rest of your code finds it from the next tick on.
{% endversion %}
{% version range=">0.58.0" %}
The code that adds a joint can use it right away.
{% endversion %}
{% endtab %}
{% tab title="Godot" %}
{% version range="<=0.60.0" %}
## Add a joint during play

Put the joint and its bodies in a scene whose root has a simulated script, and instantiate that scene. Your code can't add a joint between bodies that already exist, or change its motor.
{% endversion %}
{% version range=">0.60.0" %}
## Grab and let go

This player presses a key to grab the crate in front of them, where they hit it, and presses it again to let go. Add a `grab` action to your Input Map first.

{% code title="grabber.gd" %}
```gdscript
class_name Grabber
extends SimulatedCharacterBody3D

var held: PinJoint3D


#@simulate
func _grab(_delta: float) -> void:
	if not Input.is_action_just_pressed("grab"):
		return
	if held != null:   # Let go
		held.queue_free()
		held = null
		return
	var query := PhysicsRayQueryParameters3D.create(global_position, global_position - global_basis.z * 3.0)
	query.exclude = [get_rid()]
	var hit := get_world_3d().direct_space_state.intersect_ray(query)
	if hit and hit.collider is RigidBody3D:
		held = PinJoint3D.new()
		add_child(held)
		held.global_position = hit.position
		held.node_a = get_path()
		held.node_b = hit.collider.get_path()
```
{% endcode %}

* **Place the joint, then join it.** It holds the two bodies as they are at that moment.
* **To hold another body,** set `node_b` again. `NodePath()` holds to the world.
* **To let go,** call `queue_free()` on the joint. Both bodies stay.
* **To make it break,** call `held.set_meta("purr_break_force", 400.0)`, and `set_meta("purr_fixed", true)` makes it a weld.
* **Joints are part of the match.** Everyone sees the same grab, also players who join later.

The same works on a joint in your scene. Export a field for it, and drop the joint there in the Inspector:

```gdscript
@export var hinge: HingeJoint3D

#@on(body_entered)
func _open(_body: Node3D) -> void:
	hinge.set_flag(HingeJoint3D.FLAG_ENABLE_MOTOR, true)
```
{% endversion %}
{% endtab %}
{% tab title="Godot C#" %}
{% version range="<=0.60.0" %}
## Add a joint during play

Put the joint and its bodies in a scene whose root has a simulated script, and instantiate that scene. Your code can't add a joint between bodies that already exist, or change its motor.
{% endversion %}
{% version range=">0.60.0" %}
## Grab and let go

This player presses a key to grab the crate in front of them, where they hit it, and presses it again to let go. Add a `grab` action to your Input Map first.

{% code title="Grabber.cs" %}
```csharp
public partial class Grabber : SimulatedCharacterBody3D
{
    public PinJoint3D Held;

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
        var query = PhysicsRayQueryParameters3D.Create(GlobalPosition, GlobalPosition - GlobalBasis.Z * 3f);
        query.Exclude = new Godot.Collections.Array<Rid> { GetRid() };
        var hit = GetWorld3D().DirectSpaceState.IntersectRay(query);
        if (hit.Count > 0 && (Node)hit["collider"] is RigidBody3D body)
        {
            Held = new PinJoint3D();
            AddChild(Held);
            Held.GlobalPosition = (Vector3)hit["position"];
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
* **To make it break,** call `Held.SetMeta("purr_break_force", 400f)`, and `SetMeta("purr_fixed", true)` makes it a weld.
* **Joints are part of the match.** Everyone sees the same grab, also players who join later.

The same works on a joint in your scene. Export a field for it, and drop the joint there in the Inspector:

```csharp
[Export] public HingeJoint3D Hinge;

[On<Events.Touched>]
void Open() => Hinge.SetFlag(HingeJoint3D.Flag.EnableMotor, true);
```

In a game with `shards`, your code can't add or change joints yet.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
## Drive a joint with a motor

Use the constraint's own motors. This makes a door that opens itself:

1. Free **Swing 1** and lock the rest. That is a hinge about Z.
2. Set the Angular Motor to **Twist and Swing**.
3. Turn on Swing's **Target Orientation**, and set a yaw of 90 as the target.

## Grab and drop from code

{% code title="Winch.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "BreakableDoor.h"
#include "Components/BoxComponent.h"
#include "PhysicsEngine/PhysicsConstraintComponent.h"
#include "Winch.generated.h"

UCLASS()
class AWinch : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UBoxComponent> Hook;
	UPROPERTY(VisibleAnywhere)
	TObjectPtr<UPhysicsConstraintComponent> Rope;
	UPROPERTY() TObjectPtr<ABreakableDoor> Load;

	COMMAND(WithOwnership) void Grab()
	{
		if (!Load) return;
		Rope->SetConstrainedComponents(
			Cast<UPrimitiveComponent>(Load->GetRootComponent()),
			NAME_None, Hook, NAME_None);
	}

	COMMAND(WithOwnership) void Drop()
	{
		Rope->BreakConstraint();
	}
};
```
{% endcode %}

`SetConstrainedComponents` holds the two as they are at that moment.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **To find a good break force,** [measure the pull first](joints/details.md#choose-a-break-force).
* **The two bodies pass through each other** unless you turn on **Enable Collision**.
* **Keep a joint in a private field,** and fill the field in code. A joint field in the Inspector doesn't work.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **The two bodies pass through each other** unless you turn off **Exclude Nodes From Collision**.
* **Angles count from your scene.** A joint is at 0 where the bodies start.
* **A hinge motor** turns at **Target Velocity** in radians per second. **Max Impulse** is the most torque it uses.
{% endtab %}
{% tab title="Three.js" %}
* **To let two bodies pass through each other** without a joint, call `Physics3D.ignoreCollision(a, b)`.
* **A joint function returns the joint as an entity.** Destroy it to let go.
{% endtab %}
{% tab title="Unreal" %}
* **Before code drives a hinge,** call `SetAngularDriveMode(EAngularDriveMode::TwistAndSwing)`. Unreal's default, SLERP, turns only a ball joint.
* **Limits and motors can change in code,** with `SetAngularSwing1Limit`, `SetAngularVelocityTarget` and `SetAngularDriveParams`.
* **Read a joint in simulated code,** with `GetCurrentSwing1`, `GetConstraintForce` or `IsBroken`. To show the value, keep it in a `UPROPERTY`.
* **A soft limit is a hard one here,** and a ball joint swings at most 90 degrees, equally far in every direction.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* [More about 3D joints](joints/details.md): every joint's settings, and longer examples.
{% endtab %}
{% endtabs %}

* [Cars](cars.md): a ready car, so you don't need joints for its wheels.
* [Differences from your engine](differences.md): how joints settle, spring and break.
