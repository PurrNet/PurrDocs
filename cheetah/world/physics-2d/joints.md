---
description: Hold 2D bodies together with hinges, ropes, springs, sliders and wheels.
---

# Joints

Use a joint to hold two bodies together, or to hold one body to a fixed point in the world. Joints make doors, cranes,
cars, windmills and tow ropes.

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

## Join two bodies

{% tabs %}
{% tab title="Unity" %}
1. Select one of the objects and choose **Add Component > PurrNet Cheetah > Purr Hinge Joint 2D**, or another of the
   joints below. This also adds a `PurrRigidbody2D` if the object has none.
2. Drag the other object into **Connected Rigid Body**. It needs a `PurrRigidbody2D` too.

To hold the object to the world instead, leave **Connected Rigid Body** empty. The joint then holds it at the **Connected
Anchor**.

## Choose a joint

| Joint | What it does |
|---|---|
| `PurrHingeJoint2D` | Turns the body about its **Anchor**: doors, windmills. **Use Limits** and **Use Motor** limit and drive it |
| `PurrDistanceJoint2D` | Keeps the two anchors the **Distance** apart. With **Max Distance Only**, it is a rope |
| `PurrSpringJoint2D` | A spring of that **Distance**. A body hung from it sinks by its weight |
| `PurrFixedJoint2D` | Holds the two bodies as they started |
| `PurrSliderJoint2D` | Slides the body along a line at the **Angle**: lifts, rails. **Use Limits** and **Use Motor** limit and drive it |
| `PurrWheelJoint2D` | Holds a wheel (the connected body) on a spring under a chassis (the joint's own body). **Use Motor** turns it |
| `PurrFrictionJoint2D` | Slows the two bodies' moving and turning against each other |

They work as Unity's 2D joints of the same name. [Joint settings](#joint-settings) has the exact rules.

## Read or break a joint from code

Get the joint with `GetComponent`, in simulated code. That is code that is part of the match and runs the same on every
machine. This crane lets go of its load once its hinge turns past 45 degrees:

```csharp
public class Crane : SimulatedIdentity
{
    PurrHingeJoint2D hinge;

    [On<Events.Spawned>] void OnSpawned() { hinge = GetComponent<PurrHingeJoint2D>(); }

    [Simulate]
    void Turn()
    {
        if (hinge != null && hinge.jointAngle > 45)
            Destroy(hinge);
    }
}
```

`[Simulate]` runs `Turn` once every *tick*, a fixed step of the match's time. `Destroy(joint)` removes a joint.

{% hint style="warning" %}
Fill a joint field in `[On<Events.Spawned>]`, `[On<Events.EarlySpawned>]` or a `[Simulate]` method, as above. Don't use a
plain `Awake`: unlike a `PurrRigidbody2D`, a 2D joint is a reference to another entity of the match.
{% endhint %}

## Make a car on a rail

Put a `PurrSliderJoint2D` on the car and leave **Connected Rigid Body** empty, so the rail is fixed to the world.

You can set it up in an editor script, before saving the scene. Start with a `car` GameObject that isn't rotated and has
a `PurrRigidbody2D`:

```csharp
var rail = car.GetComponent<PurrSliderJoint2D>() ?? car.AddComponent<PurrSliderJoint2D>();
rail.autoConfigureAngle = false;
rail.angle = 0;
rail.autoConfigureConnectedAnchor = true;
rail.useLimits = true;
rail.limits = new JointTranslationLimits2D { min = -6, max = 6 };
```

`jointTranslation` tells you where the car is on the rail. It measures the connected anchor from the car's anchor, so the
sign is the reverse of the car's movement:

- Two units right of its start, it reads −2.
- Two units left of its start, it reads +2.

To know when the car reaches the stop on the right, check `rail.jointTranslation <= -6f + tolerance` in simulated code.
Don't check for an exact value: the car can travel a little past the stop. Choose a tolerance for the car's speed and the
tick rate.

## Make a tow rope

Use a `PurrDistanceJoint2D` and turn on **Max Distance Only**. The load moves freely until the rope is tight.

To make the rope snap, set its `breakForce`. Tune it at the tick rate and substep count you plan to ship. The break check
reads `reactionForce` from the last *substep*, one of the smaller steps physics takes in a tick. A short pull from
`AddForce` can move the load in an earlier substep and leave little tension by the last one.

## Details

### Joint settings

| Joint | Its settings |
|---|---|
| `PurrHingeJoint2D` | **Use Limits** holds it within the **Lower** and **Upper Angle**, from where it started, measured as Unity does. **Use Motor** turns it at the **Motor Speed** with at most the **Maximum Motor Force** |
| `PurrDistanceJoint2D` | With **Max Distance Only**, it is slack up to the **Distance** |
| `PurrSpringJoint2D` | **Frequency** and **Damping Ratio** set the spring. A Frequency of 0 holds the distance rigidly |
| `PurrFixedJoint2D` | With a **Frequency**, the bodies' turn is held softly and their place still firmly, as in Unity |
| `PurrSliderJoint2D` | The line is fixed in the joint's own body and turns with it. With **Auto Configure Angle**, it is the line between the two anchors. **Use Limits** keeps the body within the **Lower** and **Upper Translation** |
| `PurrWheelJoint2D` | The wheel moves along the **Suspension**'s line, which is fixed in the chassis. The spring has its **Frequency** and **Damping Ratio** |
| `PurrFrictionJoint2D` | It holds back with at most the **Max Force** and **Max Torque** |

- **Enable Collision** lets the two bodies meet.
- A joint that is turned off joins nothing, as in Unity.
- **Auto Configure Connected Anchor** and **Auto Configure Distance** use where the objects are in the scene, as Unity
  does when the game starts.
- When you add a joint in the Inspector, **Auto Configure Connected Anchor** is on. In Unity's own joints it is off.
- The match doesn't read Unity's own 2D joints, which hold Unity's own bodies. [Convert
  them](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click.

### What simulated code can use

This works for all seven joints:

- **Read and set:** `connectedBody`, `enabled`, `enableCollision`, `breakForce`, `breakTorque`, motors, limits,
  suspension, `distance`, `frequency`, `dampingRatio`, `maxForce` and `maxTorque`.
- **Read only:** `reactionForce`, `reactionTorque`, `jointAngle`, `jointSpeed`, `jointTranslation` and
  `jointLinearSpeed`.
- **Remove:** `Destroy(joint)`.

Not supported yet: `AddComponent<Purr*Joint2D>()`, and moving anchors or a slider's angle from code.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Add one of Godot's 2D joints to your scene, where the joint should be.
2. Set **Node A** and **Node B** to bodies in that scene. To hold a body to the world, leave the other one empty.

The build reads the joint and its settings from the scene.

## Choose a joint

| Joint | What it does |
|---|---|
| `PinJoint2D` | A hinge where the pin is, with its **Angular Limit** and **Motor** |
| `GrooveJoint2D` | Body B slides along the joint's y, from 0 to the **Length**, its anchor at the **Initial Offset** along it |
| `DampedSpringJoint2D` | A spring from the joint on A to **Length** along its y on B, with its **Rest Length**, **Stiffness** and **Damping**, sprung as stiffly as Godot's for the bodies' masses |

## Add a joint during play

Put the joint and its bodies in a packed scene with a simulated root, one whose script is part of the match. Instantiate
that scene.

Simulated code can't add, remove or retarget a single joint between bodies that already exist.

## If you get an error

- **PGD0075:** the joint is of another class, a spring has no stiffness, or neither of a spring's bodies moves. Use one
  of the joints above, give the spring some stiffness, or join it to a body that moves.
- **PGD0076:** Node A or Node B isn't a body. Set it to a body, or leave one of them empty.
{% endtab %}
{% tab title="Three.js" %}
Call one of the joint functions of `Physics2D` in simulated code, which is part of the match and runs the same on every
machine. This windmill joins an arm to a hub with a hinge, and a motor spins it:

```ts
import { Events, on, Physics2D, Simulated, Vec2 } from "@purrnet/cheetah";
import { Arm, Hub } from "./parts.js";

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

## Choose a joint

Each function joins two entities:

- `Physics2D.hingeJoint`
- `Physics2D.distanceJoint`
- `Physics2D.sliderJoint`
- `Physics2D.fixedJoint`
- `Physics2D.wheelJoint`
- `Physics2D.motorJoint`

Each takes `anchorA`, `anchorB`, `angleA`, `angleB`, `collideConnected` and `enabled`. Each also has its own limits,
springs (`hertz`, `dampingRatio`) and motor.

To keep two bodies from touching, call `Physics2D.ignoreCollision(a, b)`.
{% endtab %}
{% endtabs %}

## Next

- [Push and move bodies](moving-bodies.md) to move what you joined.
- [Joints in 3D](../physics/joints.md).
- [Differences from your engine](differences.md).
