---
description: What your code can read and set on a 2D joint, how to build a rail, and how joints differ from Unity's.
---

# 2D joint settings

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
This page is about the `Purr…Joint2D` components in Unity. Everything for your engine is on [Joints](../joints.md).
{% endtab %}
{% tab title="Unity" %}
The settings in the Inspector work as on Unity's joints. These are the ones to know:

* **Auto Configure Connected Anchor** is on when you add a joint. On Unity's joints it is off.
* **Enable Collision** lets the two bodies collide with each other. It is off by default.
* **The rail of a slider and the suspension of a wheel** are fixed to the joint's own body, and turn with it.
* **A Frequency of 0** makes a spring rigid.
* **A hinge's limits** stop at 178 degrees either way.

## What your code can use

| For | Members |
|---|---|
| All joints | `connectedBody`, `enabled`, `enableCollision`, `breakForce`, `breakTorque`, and `reactionForce` and `reactionTorque` to read |
| Hinge | `useMotor`, `motor`, `useLimits`, `limits`, and `jointAngle` and `jointSpeed` to read |
| Slider | `useMotor`, `motor`, `useLimits`, `limits`, and `jointTranslation` and `jointLinearSpeed` to read |
| Wheel | `useMotor`, `motor`, `suspension`, and `jointSpeed` and `jointTranslation` to read |
| Distance and spring | `distance`, and for a spring `frequency` and `dampingRatio` |
| Fixed | `frequency`, `dampingRatio` |
| Friction | `maxForce`, `maxTorque` |

`Destroy(joint)` removes a joint. A HUD or a [view](../../../simulated-code/views.md) can read the values too.

## Find the end of a rail

`jointTranslation` tells you where the body is on its rail. Its sign is the reverse of what you may expect: a car that moved two units right reads -2.

```csharp
public class RailCar : SimulatedIdentity
{
    public bool atRightEnd;
    PurrSliderJoint2D rail;

    [On<Events.Spawned>]
    void Begin() => rail = GetComponent<PurrSliderJoint2D>();

    [Simulate]
    void Look() => atRightEnd = rail.jointTranslation <= -6 + 0.05f;
}
```

Compare with a small tolerance, as here. The car can move a little past the limit.

## What isn't available

| You want | Do this instead |
|---|---|
| `AddComponent<PurrHingeJoint2D>()` during play | Put the joint in a prefab and instantiate it, or keep it in the scene and set `enabled` |
| To move an anchor or change a slider's angle | Set them in the Inspector |
| `OnJointBreak2D` | Set **Break Action** to Destroy, and check in simulated code whether the joint is `null` |
| A **Break Action** of Ignore or Callback Only | The joint never breaks. Use Destroy or Disable |
| `TargetJoint2D` | Push the body toward the target: `rb.AddForce((target - rb.position) * pull - rb.linearVelocity * damping)` |
| `RelativeJoint2D` | A `PurrFixedJoint2D` with a **Frequency** |
| A joint field filled in `Awake` | Fill it in an `[On<Events.Spawned>]` method |
{% endtab %}
{% endtabs %}

## Next

* [Push and move bodies](../moving-bodies.md): move what you joined.
* [Differences from your engine](../differences.md): where the match behaves differently.
