---
description: Hold 2D bodies together with hinges, distance joints, springs, sliders, wheels and friction joints, and read or break them from code.
---

# Joints

As in [3D](../physics/joints.md), a joint holds two bodies to each other, or one body to the world. 2D has hinges, ropes
and distance joints, springs, welds, sliders, wheels and friction joints: enough for doors, cranes, cars, windmills and
tow ropes.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## The package's 2D joints

Each of the package's 2D joints (**Add Component > PurrNet Cheetah > Purr Hinge Joint 2D** and the others) joins its
object's body to its **Connected Rigid Body**, another object's `PurrRigidbody2D`. With none, it joins it to the world
at its **Connected Anchor**, as Unity's 2D physics does. These are the same Box2D joints, between the same two bodies,
turning and sliding the same way round. Adding one adds a `PurrRigidbody2D` too.

- A joint that is turned off joins nothing, as in Unity.
- **Enable Collision** lets the two bodies meet.
- **Auto Configure Connected Anchor** and **Auto Configure Distance** are worked out from where the scene has the
  objects, as Unity works them out when the game starts.
- A joint you add in the Inspector has Auto Configure Connected Anchor on, where Unity's is added with it off.
- Unity's own 2D joints hold Unity's own bodies and aren't read. The right-click conversion
  ([Bodies and colliders](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics)) turns a rig of them
  into the package's.

| Joint | In the match |
|---|---|
| `PurrHingeJoint2D` | The body turns about its **Anchor**. **Use Limits** holds it within the **Lower** and **Upper Angle**, as Unity measures them, from where it started. **Use Motor** turns it at the **Motor Speed** with at most the **Maximum Motor Force** |
| `PurrDistanceJoint2D` | The two anchors stay the **Distance** apart. With **Max Distance Only**, it is a rope, slack up to that distance |
| `PurrSpringJoint2D` | A spring of that **Distance**, with its **Frequency** and **Damping Ratio**: a body hung from it sinks by its weight, as in Unity. A Frequency of 0 holds the distance rigidly |
| `PurrFixedJoint2D` | The two bodies held as they started. With a **Frequency**, their turn is held softly and their place still held, as Unity's |
| `PurrSliderJoint2D` | The body slides along the **Angle**'s line, fixed in the joint's own body and turned with it (with **Auto Configure Angle**, the line between the two anchors), within the **Lower** and **Upper Translation** with **Use Limits**, and driven by **Use Motor** |
| `PurrWheelJoint2D` | The connected body (the wheel) rides the **Suspension**'s line, fixed in the joint's own body (the chassis), on a spring of its **Frequency** and **Damping Ratio**, and **Use Motor** turns it |
| `PurrFrictionJoint2D` | The two bodies are held back from moving and turning against each other by at most the **Max Force** and **Max Torque** |

## Joints in simulated code

Simulated code reaches all seven package 2D joints through `GetComponent<PurrHingeJoint2D>()` (and the others). It can:

- read and set `connectedBody`, `enabled`, `enableCollision`, `breakForce`, `breakTorque`, motors, limits, suspension,
  distance, frequency, dampingRatio, and maxForce/maxTorque;
- read `reactionForce`, `reactionTorque`, `jointAngle`, `jointSpeed`, `jointTranslation` and `jointLinearSpeed`;
- destroy a joint with `Destroy(joint)`.

`AddComponent<Purr*Joint2D>()`, and moving anchors or a slider's angle from code, aren't carried yet.

This crane lets go of its load once its hinge turns past 45 degrees:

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

{% hint style="warning" %}
Unlike a `PurrRigidbody2D`, a 2D joint kept in a field is a reference to another entity of the match. Give the field its
value in `[On<Events.EarlySpawned>]`, `[On<Events.Spawned>]` or a `[Simulate]` method, as above, not in a plain `Awake`.
{% endhint %}

## A car on a rail

For a horizontal rail, put the slider on the car and leave **Connected Body** empty to anchor it to the world. In an
editor script, before saving the scene, start with an unrotated `car` GameObject that has a `PurrRigidbody2D`:

```csharp
var rail = car.GetComponent<PurrSliderJoint2D>() ?? car.AddComponent<PurrSliderJoint2D>();
rail.autoConfigureAngle = false;
rail.angle = 0;
rail.autoConfigureConnectedAnchor = true;
rail.useLimits = true;
rail.limits = new JointTranslationLimits2D { min = -6, max = 6 };
```

`jointTranslation` measures the connected anchor from the car's anchor along the rail. Moving the car two units right
from its starting point reads −2, and moving it two units left reads +2.

For a stop on the right, check `rail.jointTranslation <= -6f + tolerance` in simulation. Choose a tolerance for the
car's speed and the tick rate: the solver can let the car travel a little past the stop, so an exact equality check can
miss it.

## A tow rope

For a tow rope, turn on **Max Distance Only** on a distance joint. A slack rope can move freely until it reaches its
limit.

The joint reports `reactionForce` from the last physics substep, and the break check uses that same reading. A short
pull from `AddForce` can move the load during an earlier substep and leave very little tension by the last one, so tune
`breakForce` at the tick rate and substep count you plan to ship.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Godot's 2D joints

Add Godot's 2D joints to your scene. Set Node A and Node B to bodies in that scene, or leave one empty to anchor the
other body to the world. The build reads the joints and their settings from the scene.

| Joint | In the match |
|---|---|
| `PinJoint2D` | A hinge where the pin is, with its **Angular Limit** and **Motor** |
| `GrooveJoint2D` | Body B slides along the joint's y, from 0 to the **Length**, its anchor at the **Initial Offset** along it |
| `DampedSpringJoint2D` | A spring from the joint on A to **Length** along its y on B, with its **Rest Length**, **Stiffness** and **Damping**, sprung as stiffly as Godot's for the bodies' masses |

## Joints during play

To bring in a joint during play, instantiate a packed scene with a simulated root that contains the joint and its
bodies. Simulated code can't add, remove or retarget an individual joint between existing bodies.

A joint of another class, a spring with no stiffness, or a spring between bodies none of which moves is refused
(PGD0075), and so is a joint whose Node A or B isn't a body (PGD0076).
{% endtab %}
{% tab title="Three.js" %}
## Joints in code

`Physics2D.distanceJoint`, `hingeJoint`, `sliderJoint`, `fixedJoint`, `wheelJoint` and `motorJoint` join two entities in
simulated code, and `Physics2D.ignoreCollision(a, b)` keeps two bodies from touching. Each takes `anchorA`, `anchorB`,
`angleA`, `angleB`, `collideConnected` and `enabled`, and its own limits, springs (`hertz`, `dampingRatio`) and motor.

This windmill hinges an arm to a hub and spins it with a motor:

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
{% endtab %}
{% endtabs %}

## Next

- [Where it differs from your engine](differences.md).
- [Characters](character.md).
