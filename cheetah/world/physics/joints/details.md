---
description: Choose a break force, set up a configurable or 6DOF joint, and look up what your code can use on a 3D joint.
---

# More about 3D joints

{% tabs %}
{% tab title="Three.js / Unreal" %}
This page is about the joints of Unity and Godot. Everything for your engine is on [Joints](../joints.md).
{% endtab %}
{% tab title="Unity" %}
## Choose a break force

Measure the pull first, then set the limit. For a bridge:

1. Leave **Break Force** and **Break Torque** at Infinity.
2. Keep the strongest pull of each plank in a field:

```csharp
public class Plank : SimulatedIdentity
{
    public float peak;

    [Simulate]
    void Measure()
    {
        var joint = GetComponent<PurrJoint>();
        if (joint != null)
            peak = Mathf.Max(peak, joint.currentForce.magnitude);
    }
}
```

3. Drive loads across that it should hold, and loads that it shouldn't. Choose a limit between the two peaks.
4. Do the same with `currentTorque` if the joint can also break by twisting.

{% hint style="warning" %}
**Choose your tick rate first.** A sudden stop pulls harder at a higher rate. A weld that stops 1 kg falling at 1 m/s feels 60 N at 50 ticks per second, and 70 N at 60.
{% endhint %}

A new joint can't break in its first five physics steps, so that it can settle.

## Set up a configurable joint

The motions of a `PurrConfigurableJoint` decide what it is:

| Motions | The joint |
|---|---|
| All six Locked | A weld |
| X, Y, Z and two angular motions Locked | A hinge about the third angular axis |
| X, Y and Z Locked, other angular motions | A ball joint that swings in a cone |
| One of X, Y, Z Free or Limited, the other five Locked | A slider |
| X, Y and Z Limited, the angular ones Free | A rope as long as the **Linear Limit** |
| All six Free | Nothing holds. The two bodies only pass through each other |

Any other mix isn't supported, and the build tells you.

A drive moves the joint toward its target:

```csharp
public class Arm : SimulatedIdentity
{
    public float angle;

    [Simulate]
    void Drive()
    {
        var joint = GetComponent<PurrConfigurableJoint>();
        joint.angularXDrive = new JointDrive
        {
            positionSpring = 500,
            positionDamper = 30,
            maximumForce = 1000,
        };
        joint.targetRotation = Quaternion.Euler(angle, 0, 0);
    }
}
```

| Joint | Drive | Target |
|---|---|---|
| Hinge about X | **Angular X Drive** | **Target Rotation**, **Target Angular Velocity** |
| Hinge about Y or Z | **Angular YZ Drive** | The same |
| Slider | **X**, **Y** or **Z Drive** | **Target Position**, **Target Velocity** |
| Ball joint | **Angular X Drive** twists it, **Angular YZ Drive** swings it | **Target Rotation**, **Target Angular Velocity** |
| Hinge or ball joint in **Slerp** mode | **Slerp Drive** | The same |

As in Unity, the object turns the opposite way from its target. Set a drive or a target as a whole, not one of its fields.

## What your code can use

| For | Members |
|---|---|
| All joints | `connectedBody`, `anchor`, `connectedAnchor`, `autoConfigureConnectedAnchor`, `axis`, `enableCollision`, `breakForce`, `breakTorque`, and `currentForce` and `currentTorque` to read |
| Hinge | `useMotor`, `motor`, `useLimits`, `limits`, `useSpring`, `spring`, `useAcceleration`, and `angle` and `velocity` to read |
| Spring | `spring`, `damper`, `minDistance`, `maxDistance`, `tolerance` |
| Character | `swingAxis`, `lowTwistLimit`, `highTwistLimit`, `swing1Limit`, `swing2Limit` |
| Configurable | Its drives and their targets. Set the rest in the Inspector |

`GetComponent<PurrHingeJoint>()` finds the object's first hinge, and `GetComponent<PurrJoint>()` its first joint of any kind. Both give `null` once the joint broke.

A HUD can read `currentForce`, `currentTorque`, `angle` and `velocity`. To show whether a joint still holds, keep a `bool` in simulated code, because Unity's `GetComponent` still finds a broken joint.

## Not available

* A motor's **Free Spin**, the **Bounciness** and springs of limits, and the mass scales.
* A spring joint that pushes. It only pulls, so **Min Distance** does nothing.
* A character joint that swings further one way than the other. It uses the larger limit for both, 90 degrees at most.
* A hinge limit past 178 degrees.
* **Configured In World Space**, and **Swap Bodies** on a joint without a drive.
* **Use Acceleration** on only one of a ball joint's two drives.
* `AddComponent<PurrConfigurableJoint>()`. Put the joint on a prefab and instantiate it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Make a swinging crane

Add three bodies under one simulated root, each with a collision shape: a static **Mast**, a rigid **Boom** that starts at the mast, and a rigid **Hook** below the boom's tip. Then add two joints next to them:

| Joint | Node A | Node B | Settings |
|---|---|---|---|
| `HingeJoint3D` | Mast | Boom | On top of the mast, with a **Rotation** of (−90°, 0°, 0°) so that its z axis points up. Turn on **Use Limit**, with **Lower** −75° and **Upper** 75° |
| `PinJoint3D` | Boom | Hook | At the boom's tip |

There are two ways to turn the boom:

* **At a steady speed:** turn on the hinge's **Motor**.
* **From a player's input:** leave the motor off, and set the boom's `angular_velocity` (`AngularVelocity` in C#) in its simulated code. The limits still apply.

## Set up a `Generic6DOFJoint3D`

An axis is locked when its limit is on and **Lower** is the same as **Upper**. The axes you leave free decide what the joint is:

| Free axes | The joint |
|---|---|
| None | A weld |
| One angular axis | A hinge |
| One linear axis | A slider |
| All three angular axes, without limits, springs or motors | A ball joint |

A hinge or a slider uses the limit, the motor and the spring of its free axis.

## Settings that work differently

* **Swing Span** of a `ConeTwistJoint3D` stops at 90 degrees. At 180, it swings freely.
* **A slider doesn't turn.** Leave its angular limits at 0 and 0.
* **A hinge's Max Impulse** is the most torque its motor uses.
* **Bias, Softness and Relaxation** of a cone twist have no effect, and neither have the **ERP**, **Restitution** and **Damping** of a 6DOF's limits.

## If you get an error

| Code | Do this |
|---|---|
| PGD0075 | Lock the extra axes of a 6DOF joint, give its spring a rigid body, or swap a limit whose lower end is above its upper |
| PGD0076 | Point **Node A** and **Node B** to physics bodies in the same scene, or leave one empty for the world |
{% endtab %}
{% endtabs %}

## Next

* [Joints](../joints.md): join two bodies, break a joint, and add one during play.
* [Differences from your engine](../differences.md): how joints settle, spring and break, measured.
