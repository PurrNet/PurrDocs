---
description: Hold 3D bodies together with hinges, welds, sliders, springs and ropes, move them with motors, and react when a joint breaks.
---

# Joints

A joint holds two bodies together, or one body to the world. Use joints to build doors, chains, cranes and bridges.

| Joint | What it does | Example |
|---|---|---|
| **Hinge** | Turns about one axis | A door |
| **Weld** (fixed joint) | Holds two bodies rigidly | A glued plank |
| **Slider** | Moves along one axis | A drawer |
| **Ball joint** | Swings in any direction | A hanging hook |

Some joints can also have a spring or a motor.

## Make a door that breaks off

This joint breaks when it is pulled too hard. The script remembers that it broke, and how strong the pull was.

{% tabs %}
{% tab title="Unity" %}
1. On the door, choose **Add Component > PurrNet Cheetah > Purr Hinge Joint**. It adds a `PurrRigidbody` too.
2. Set its **Anchor** and **Axis** to where the hinge is and what it turns about.
3. Set **Connected Body** to another object's `PurrRigidbody`, or leave it empty to join the door to the world.
4. Set its **Break Force**, in newtons.
5. Add this script to the door:

```csharp
public class Chain : SimulatedIdentity
{
    public bool snapped;
    public float held;

    [On<Events.JointBroke>]
    void OnJointBroke(Events.JointBroke j)
    {
        snapped = true;
        held = j.force.magnitude;
    }
}
```

`[On<Events.JointBroke>]` runs the method when the joint breaks, on every machine. `j.force` is the pull that broke it.
{% endtab %}
{% tab title="Godot" %}
1. Add a `HingeJoint3D` to your scene. Its place and rotation are the hinge.
2. Set **Node B** to the door's body. Set **Node A** to the other body, or leave it empty to join the door to the world.
3. Add a `PurrJoint3D` child to the joint, and set its **Break Force**, in newtons.
4. Put this script on the body in **Node B**:

{% code title="chain.gd" %}
```gdscript
class_name Chain
extends SimulatedRigidBody3D

var snapped := false
var held := 0.0


#@on(joint_broke)
func _on_joint_broke(_other: Node3D, force: Vector3, _torque: Vector3) -> void:
	snapped = true
	held = force.length()
```
{% endcode %}

`#@on(joint_broke)` runs the function when the joint breaks, on every machine. `force` is the pull that broke it.
{% endtab %}
{% tab title="Godot C#" %}
1. Add a `HingeJoint3D` to your scene. Its place and rotation are the hinge.
2. Set **Node B** to the door's body. Set **Node A** to the other body, or leave it empty to join the door to the world.
3. Add a `PurrJoint3D` child to the joint, and set its **Break Force**, in newtons.
4. Put this script on the body in **Node B**:

{% code title="Chain.cs" %}
```csharp
public partial class Chain : SimulatedRigidBody3D
{
    public bool Snapped;
    public float Held;

    [On<Events.JointBroke>]
    void OnJointBroke(Events.JointBroke e)
    {
        Snapped = true;
        Held = e.Force.Length();
    }
}
```
{% endcode %}

`[On<Events.JointBroke>]` runs the method when the joint breaks, on every machine. `e.Force` is the pull that broke it.
{% endtab %}
{% tab title="Three.js" %}
`Hall` spawns a post and a door, and hinges the door to the post:

```ts
import { defineEntity, Events, on, Physics3D, Simulated, Vec3, type f32 } from "@purrnet/cheetah";

export class ChainState extends Simulated {
    snapped = false;
    held: f32 = 0;

    @on(Physics3D.JointBroke) broke(j: Physics3D.JointBroke) {
        this.snapped = true;
        this.held = j.force.length();
    }
}

export const Post = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(0.3, 1.5, 0.3) }),
});

export const Door = defineEntity({
    chain: ChainState,
    body: new Physics3D.Body(),
    box: new Physics3D.BoxCollider({ size: new Vec3(1.2, 1, 0.2) }),
});

export class Hall extends Simulated {
    @on(Events.Started) static build() {
        const post = Post.spawn({ position: new Vec3(14, 5, 0) });
        const door = Door.spawn({ position: new Vec3(14.75, 5, 0) });
        Physics3D.hingeJoint(post, door, {
            anchorB: new Vec3(-0.75, 0, 0),
            enableLimit: true, lowerAngle: -0.5, upperAngle: 0.5,
            breakForce: 50,
        });
    }
}
```

* `Physics3D.hingeJoint(post, door, { ... })` makes the joint.
* `anchorB` is where the hinge is on the door, in the door's own space.
* `lowerAngle` and `upperAngle` limit how far it turns, in radians.
* `breakForce` is how hard a pull it takes. The default, 0, never breaks.
* `@on(Physics3D.JointBroke)` runs the method when the joint breaks, on every machine.
{% endtab %}
{% tab title="Unreal" %}
1. Put a **Physics Constraint Actor** in the level, or add the component to an Actor.
2. Set its two Actors. An end you leave empty is held to the world.
3. Free one **Angular Limit** and lock the rest. That makes a hinge.
4. Turn on **Linear Breakable** or **Angular Breakable**, and set how much it holds.

Both Actors hear it break:

{% code title="Chain.h" %}
```cpp
UCLASS()
class AChain : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() bool bSnapped = false;
	UPROPERTY() float Held = 0;

	ON(ConstraintBroken) void Snap(const FConstraintBroken& Broken)
	{
		bSnapped = true;
		Held = Broken.Force.Size();
	}
};
```
{% endcode %}

`Broken` has the `Other` Actor (null for the world), and the `Force` and `Torque` it was held by. In a Blueprint, use **On Constraint Broken (Simulated)**.
{% endtab %}
{% endtabs %}

The bodies start where your scene has them, and a joint's angle is 0 there. When a joint breaks, it still holds for that physics step. From the next step, it holds nothing.

{% tabs %}
{% tab title="Unity" %}
## Choose a joint

Add these from **Add Component > PurrNet Cheetah**. Each has the fields of Unity's joint of the same name.

| Component | What it does |
|---|---|
| `PurrFixedJoint` | A weld. The two bodies keep their places relative to each other |
| `PurrHingeJoint` | A hinge about its **Axis** at its **Anchor**, with **Limits**, a **Motor** (**Target Velocity**, **Force**) and a **Spring** (**Spring**, **Damper**, **Target Position**). It turns the same way round as Unity's |
| `PurrSpringJoint` | A spring between the two anchors. It pulls when they are further apart than **Max Distance** and its **Tolerance** |
| `PurrCharacterJoint` | A ball joint. It twists about its **Axis** between its **Low** and **High Twist Limit**, and swings up to its **Swing 1 Limit** in any direction |
| `PurrConfigurableJoint` | A weld, a hinge, a ball joint, a slider or a rope. [Its motions](#configurable-joints) decide which |

**Enable Collision** lets the two bodies touch each other. When it is off, they pass through each other.

Joints work in prefabs too. Each instance is joined to its own bodies, and an instance can change its Connected Body.

Unity's own joints hold Unity's own bodies, so the match doesn't read them. [Convert them](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics) with a right-click.

## Drive a joint from code

Get the joint with `GetComponent`, then read and change it in a `[Simulate]` method. This one turns a hinge's motor around when it passes 25 degrees:

```csharp
public class Swing : SimulatedIdentity
{
    [Simulate]
    void Turn()
    {
        var hinge = GetComponent<PurrHingeJoint>();
        if (hinge == null)
            return;
        if (hinge.angle > 25)
        {
            var motor = hinge.motor;
            motor.targetVelocity = -90;
            hinge.motor = motor;
        }
    }
}
```

`GetComponent<PurrHingeJoint>()` is the object's first hinge. `GetComponent<PurrJoint>()` is its first joint of any kind. Both give `null` when the object has none, so check for that after a joint can break.

To set a spring, use Unity's numbers. This one pulls a hinge toward 45 degrees:

```csharp
public class Spinner : SimulatedIdentity
{
    [On<Events.Spawned>]
    void OnSpawned()
    {
        var hinge = gameObject.AddComponent<PurrHingeJoint>();
        hinge.axis = Vector3.up;
        hinge.useSpring = true;
        hinge.spring = new JointSpring { spring = 20, damper = 3, targetPosition = 45 };
    }
}
```

## Add and remove joints

Call `AddComponent`, then set the joint in the lines right after it. This object sticks to the first body it hits:

```csharp
public class Sticky : SimulatedIdentity
{
    [On<Events.Touched>]
    void OnCollisionEnter(Collision collision)
    {
        var body = collision.gameObject.GetComponent<PurrRigidbody>();
        if (body == null || GetComponent<PurrFixedJoint>() != null)
            return;
        var weld = gameObject.AddComponent<PurrFixedJoint>();
        weld.connectedBody = body;
        weld.breakForce = 1000;
    }
}
```

* You can add a `PurrFixedJoint`, `PurrHingeJoint`, `PurrSpringJoint` or `PurrCharacterJoint`. Each starts with Unity's defaults.
* The joint starts to hold at the end of the *tick*, a fixed step of the match's time. `Destroy(joint)` removes it at the end of the tick too.

{% version range=">0.58.0" %}
The code that adds a joint can use it at once: any later line can read it, set it, or find it with `GetComponent<PurrFixedJoint>()`.
{% endversion %}

{% version range="<=0.58.0" %}
Set the joint only in the lines right after `AddComponent`. A line further down in the same tick gives an error that says where to move it. From the next tick, `GetComponent<PurrFixedJoint>()` finds it.
{% endversion %}

You can keep a joint in a field, such as `PurrHingeJoint door;`. Make it private or `[NonSerialized]`. The field is part of the match, so a rollback and a player who joins later have it too.

## When a joint breaks

A joint breaks when its force is more than **Break Force** (newtons), or its torque is more than **Break Torque** (newton meters). The joint's object then hears `Events.JointBroke`:

| Member | What it is |
|---|---|
| `j.force` | The force, averaged over the whole physics step. `j.force.magnitude` is what Unity gives `OnJointBreak`, whichever limit broke it |
| `j.torque` | The torque |
| `j.joint` | The joint that broke |
| `j.other` | The object at the other end |

**To play a sound when it breaks,** write `[On<Events.JointBroke>, Local] void OnJointBreak(float breakForce)`. It runs only on this machine.

**To show whether a joint still holds,** save the result of the simulated `GetComponent` in a simulated field, and read that field. Don't use Unity's `GetComponent` in plain C# or a PlayMode test. It can still find the component after the match destroyed the joint, and it never finds a joint that simulated code added.

### Choose a break force

{% hint style="warning" %}
**Choose the tick rate before you tune joints.** A hard stop pulls more at a higher rate. Take a weld that holds 1 kg:

* Holding it still takes 9.81 N.
* Stopping it from falling at 1 m/s in one step takes 59.81 N at 50 Hz, and 69.81 N at 60 Hz.

A settled weld rated at 65 N holds at 50 Hz and snaps at 60 Hz. The rate can also change when bodies make contact, and how a chain of joints shares a load.
{% endhint %}

Measure the pull first, then set the limit. For a bridge:

1. Leave both limits infinite.
2. In `[Simulate]`, track each plank's peak in a `float` field that starts at zero: `peak = Mathf.Max(peak, joint.currentForce.magnitude);`. Reset it before each crossing.
3. Drive safe loads and overloads across. Choose a limit between the two peaks. If safe loads peak at 24,000 N and overloads reach 40,000 N, try `joint.breakForce = 32000f;`.
4. Check `joint.currentTorque.magnitude` separately.
5. Repeat with the same inputs on the same ticks whenever you change the rate. Then vary the tick the truck arrives on, to catch other impacts.

Once a limit is set, include `j.force.magnitude` from `Events.JointBroke` in your peak. The joint is gone before the next `[Simulate]` can read `currentForce` for the step that broke it.

## Configurable joints

A `PurrConfigurableJoint`'s motions decide what it is:

| Motions | In the match |
|---|---|
| All six Locked | A weld |
| X, Y and Z Locked, two angular motions Locked | A hinge about the third angular axis. Angular X turns between its Low and High Limits. Angular Y or Z turns as far as its Limit either way |
| X, Y and Z Locked, other angular motions | A ball joint. It swings in a cone as far as Angular Y and Z go, and freely if either is Free. Its twist is limited unless Angular X is Free |
| One of X, Y, Z Free or Limited, the other five Locked | A slider along that axis. **Linear Limit** applies either way |
| X, Y and Z Limited, the angular ones Free | A rope as long as the Linear Limit |
| All six Free | Nothing holds the two bodies. They only don't touch each other |

### Drive a configurable joint

A drive moves the joint toward a target. You can set drives and targets in the Inspector or from simulated code:

```csharp
public class Arm : SimulatedIdentity
{
    public float angle;

    [Simulate]
    void Drive()
    {
        var joint = GetComponent<PurrConfigurableJoint>();
        joint.angularXDrive = new JointDrive { positionSpring = 500, positionDamper = 30, maximumForce = 1000 };
        joint.targetRotation = Quaternion.Euler(angle, 0, 0);
    }
}
```

| Joint | Drive | Moves it toward |
|---|---|---|
| Hinge about X | **Angular X Drive** | **Target Rotation**'s turn about that axis, at **Target Angular Velocity** |
| Hinge about Y or Z | **Angular YZ Drive** | The same |
| Slider | **X**, **Y** or **Z Drive** | **Target Position**, at **Target Velocity** |
| Ball joint | **Angular YZ Drive** | **Target Rotation** |
| Hinge or ball joint in **Slerp** mode | **Slerp Drive** | The same as above |

* Each spring is as stiff as Unity's, whatever the bodies weigh. This is also true with **Use Acceleration**.
* Targets turn the same way as Unity's: the object goes the other way from a target. With **Swap Bodies**, it goes as given.
* A drive whose **Maximum Force** is 0 does nothing, as in Unity.
* In code, set a drive or a target whole, in a statement of its own.

## Details

### Joint members in code

| Member | In the match |
|---|---|
| `connectedBody` | The body at the other end, or `null` for the world. When you set it, the joint holds the two from where they are now, and its angle counts from there. A destroyed body, or the object's own, joins it to the world |
| `anchor`, `connectedAnchor`, `autoConfigureConnectedAnchor`, `axis` | As in Unity. When you set one, the joint's frames move, from where the bodies are now |
| `breakForce`, `breakTorque`, `currentForce`, `currentTorque` | As in Unity, measured over the physics step. If your code reads or sets any of them, every joint in the game is measured |
| `enableCollision` | As in Unity |
| `PurrHingeJoint`: `angle`, `velocity`, `useLimits`, `limits`, `useMotor`, `motor` | As in Unity, in degrees and degrees per second |
| `PurrHingeJoint`: `useSpring`, `spring`, `useAcceleration` | As in Unity. The spring has a stiffness in newton meters per radian, a damper, and a target in degrees. With `useAcceleration`, the stiffness is in radians per second squared per radian |
| `PurrSpringJoint`: `spring`, `damper`, `minDistance`, `maxDistance`, `tolerance` | As in Unity. It pulls when the anchors are further apart than Max Distance and its Tolerance |
| `PurrCharacterJoint`: `swingAxis`, `lowTwistLimit`, `highTwistLimit`, `swing1Limit`, `swing2Limit` | As in Unity, except that the swing is one cone ([differences](differences.md)) |
| `JointLimits`, `JointMotor`, `JointSpring`, `SoftJointLimit` and the other values | Made, read and set as in Unity |

### Anchors

With **Auto Configure Connected Anchor**, the other end is where the object's **Anchor** is when the game starts. Without it, the other end is at the **Connected Anchor**. Angles count from there, as in Unity.

### New joints settle first

A new joint can't break in its first five physics steps. This lets it settle before either limit applies.

### Springs

* A spring reads back as you set it, and is as stiff as Unity's whatever the bodies weigh.
* The match stores a spring as a frequency. So before each physics step, it works out the springs your code reaches again from the bodies' masses. For a hinge it uses how the bodies turn about its axis, and for a `PurrSpringJoint` their masses. If your code changes a body's `mass`, the spring follows.
* With `useAcceleration` (**Use Acceleration** in the Inspector), a hinge's spring acts the same whatever the bodies weigh. Its motor doesn't change.
* If your code reads or sets a spring, or adds a `PurrSpringJoint`, every hinge and `PurrSpringJoint` in the game stores Unity's numbers for its spring.

### Not supported yet

**The build reports these and joins the rest of the joint:**

* a motor's **Free Spin**
* the limits' **Bounciness** and their springs (the limits are hard)
* **Swap Bodies** on a joint nothing drives
* the mass scales
* a `PurrSpringJoint`'s **Min Distance** (it pulls and never pushes)
* a `PurrCharacterJoint` that swings further one way than the other (it uses the larger, in any direction)
* a swing past 90 degrees (held to 90) and limits past 178 degrees (held to 178)

**The build reports these drive settings and drives the rest:**

* the drives of a weld, a rope or a free joint
* a ball joint's **Angular X Drive**, where it differs from its **Angular YZ Drive** (the YZ one drives it every way)
* a spring's **Maximum Force** (it pulls as hard as it needs to)
* a damper with no spring and no target velocity (it doesn't damp)
* **Configured In World Space** (the targets stay in the joint's axes)

**These aren't joined, and the build tells you:**

* a joint whose Connected Body is inactive, or kept Unity's by `UnityOnlyPhysics`
* a `PurrConfigurableJoint` with other motions than the table above

**These can't be done from code. The build tells you what to write:**

* `AddComponent<PurrConfigurableJoint>()`, and its members other than drives and targets. Set them in the Inspector, or on a prefab you spawn.
* A joint in a field the Inspector shows. Keep the field private and set it in code: `door = GetComponent<PurrHingeJoint>();`.

## If you get an error

| Code | Cause | Fix |
|---|---|---|
| PCS0584 | `OnJointBreak(float breakForce)` is marked `[On<Events.JointBroke>]`. It works | The quick fix rewrites it as `OnJointBroke`. Where it reads the force, it adds `float breakForce = j.force.magnitude;` |
| PCS0909 (warning) | `OnJointBreak` has no mark, so it never runs. Unity's own physics never breaks a simulated joint | The quick fix writes the marked form |
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Choose a joint

Add Godot's joints to your scene as usual. **Node A** and **Node B** are the two bodies. Leave one empty to join the other to the world.

| Joint | What it does in the match |
|---|---|
| `PinJoint3D` | A ball joint |
| `HingeJoint3D` | A hinge about the joint's z axis, with **Use Limit** (Lower and Upper) and its **Motor** |
| `SliderJoint3D` | A slider along the joint's x axis, within its linear limits. Its angular limits (0 and 0) stop it turning |
| `ConeTwistJoint3D` | A ball joint that swings as far as its **Swing Span**. It twists within its **Twist Span**, where that is under 180 degrees |
| `Generic6DOFJoint3D` | A weld, a hinge, a slider or a ball joint ([see below](#set-up-a-generic6dofjoint3d)) |

To let the two bodies touch each other, turn off **Exclude Nodes From Collision**.

To weld two bodies, add a `PurrJoint3D` child to the joint and tick **Fixed**.

## Make a swinging crane

Under an unrotated `SimulatedIdentity` root, add three bodies, each with a collision shape:

* **Mast:** a static body.
* **Boom:** a rigid body that extends from the mast.
* **Hook:** a rigid body that hangs from the boom's tip.

Then add two joints as siblings of the bodies:

| Joint | Node A | Node B | Position and settings |
|---|---|---|---|
| `HingeJoint3D` | Mast | Boom | At the pivot on top of the mast. Set **Rotation** to (−90°, 0°, 0°), so its z axis points up. Turn on **Use Limit**, with **Lower** −75° and **Upper** 75° |
| `PinJoint3D` | Boom | Hook | At the attachment point on the boom's tip. The hook swings freely about it |

The boom's angle is 0 where it starts. To turn the boom, choose one:

* **At a steady speed:** turn on the hinge's **Motor**. **Target Velocity** is the speed in radians per second. **Max Impulse** is the most torque it can use.
* **From a player's input:** leave the motor off, and set the boom's angular velocity in its simulated tick. Use `angular_velocity = Vector3.UP * speed` in GDScript or `AngularVelocity = Vector3.Up * speed;` in C#. A negative speed turns it the other way. The hinge's limits still apply.

## Joints during play

The build reads joints and their settings from the scene. During play:

* **To add a crane,** instantiate a packed scene that has its bodies and joints.
* **To remove it,** free the scene's root.

Simulated code can't add or remove a single joint between existing bodies. It also can't change which bodies a joint holds, or its motor.

## When a joint breaks

On the joint's `PurrJoint3D` child, set **Break Force** (newtons), **Break Torque** (newton meters), or both. The body in **Node B** hears the break:

* **In GDScript:** `#@on(joint_broke)` above a function that takes `other`, `force` and `torque`. The body is a `SimulatedRigidBody3D` or a `SimulatedAnimatableBody3D`.
* **In C#:** `[On<Events.JointBroke>]`, with `e.Joint`, `e.Other`, `e.Force` and `e.Torque`.

`other` is the body in **Node A**. If both bodies need to react, have B tell A from this handler. If one end is the world, leave A empty and put the body that needs the event in B.

## Details

### Set up a `Generic6DOFJoint3D`

An axis is locked when its limit is on and Lower is at least Upper. Which axes you leave free decides what the joint is:

* **A weld:** lock every axis.
* **A hinge:** free one angular axis.
* **A slider:** free one linear axis.
* **A ball joint:** free all three angular axes, with no limits, springs or motors.

A hinge or a slider uses the free axis's limit, motor and spring (Stiffness, Damping, Equilibrium Point).

### Limits in a scene file

In a saved `.tscn`, limits are in radians. The crane's hinge has `angular_limit/enable = true`, `angular_limit/lower = -1.309` and `angular_limit/upper = 1.309`.
{% endtab %}
{% tab title="Three.js" %}
## Choose a joint

Make joints in simulated code. Each one joins two entities, or an entity and a static one:

* `Physics3D.hingeJoint`
* `Physics3D.fixedJoint`
* `Physics3D.sliderJoint`
* `Physics3D.ballJoint`
* `Physics3D.distanceJoint`
* `Physics3D.wheelJoint`

`Physics3D.ignoreCollision(a, b)` keeps two bodies from touching.

## Set up a joint

Each joint takes these options. Angles are in radians.

* `anchorA` and `anchorB`: where it holds each body, in that body's own space
* `rotationA` and `rotationB`: how it is turned on each body
* `collideConnected`: whether the two bodies can touch each other
* `breakForce` and `breakTorque`: when it breaks. The default, 0, never breaks
* its own limits
* its spring: `hertz` and `dampingRatio`
* its motor: `enableMotor`, `motorSpeed`, and `maxMotorTorque` or `maxMotorForce`
{% endtab %}
{% tab title="Unreal" %}
## Choose a joint

What a Physics Constraint's limits leave free decides which joint it is:

| Free or limited | The joint |
|---|---|
| Nothing | A weld |
| One Angular Limit | A hinge |
| One Linear Limit | A slider |
| All three Angular Limits | A ball joint. Its swings are a round cone of 90 degrees at most |
| Everything | None. The two only pass through each other |

The match has no joint for other mixes, such as two swings that differ or a slide with a turn. It tells you when it meets one. A soft limit is held as a hard one.

**Disable Collision** lets the two bodies pass through each other.

## Drive a joint with a motor

* A **Position Target** pulls by its **Strength**.
* A **Velocity Target** pulls by its **Damping**.
* **Max Force** is the most it uses. 0 is no limit.

For example, a door that opens itself is a hinge about Z: Swing 1 is free, and the rest is locked. Set its Angular Motor to **Twist and Swing**, turn on Swing's Target Orientation, and set a yaw of 90 as the target.

## Hold and let go from code

Simulated code can hold things and drop them. This winch grabs a load:

{% code title="Winch.h" %}
```cpp
UCLASS()
class AWinch : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UBoxComponent> Hook;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPhysicsConstraintComponent> Rope;   // #include "PhysicsEngine/PhysicsConstraintComponent.h"
	UPROPERTY() TObjectPtr<AChain> Load;

	COMMAND(WithOwnership) void Grab()
	{
		if (!Load) return;
		Rope->SetWorldLocation((GetActorLocation() + Load->GetActorLocation()) / 2);
		Rope->SetConstrainedComponents(Cast<UPrimitiveComponent>(Load->GetRootComponent()), NAME_None, Hook, NAME_None);
		Rope->SetLinearBreakable(true, 5000000);
	}

	COMMAND(WithOwnership) void Drop() { Rope->BreakConstraint(); }
};
```
{% endcode %}

* `SetConstrainedComponents` holds two Actors as they are at that line, from where the constraint is.
* `SetAngularSwing1Limit`, `SetAngularVelocityTarget` and `SetAngularDriveParams` change limits and motors.
* `GetCurrentSwing1`, `GetConstraintForce` and `IsBroken` read it. `GetConstraintForce` is the force times a tick's length.
* Before code drives a hinge, call `SetAngularDriveMode(EAngularDriveMode::TwistAndSwing)`. Unreal's default, SLERP, turns only a ball joint.

Read angles and forces in simulated code. Unreal's own physics holds nothing here, so its `OnConstraintBroken` never comes.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## If you get an error

| Error | Cause | Fix |
|---|---|---|
| PGD0075 | A `Generic6DOFJoint3D` has a combination of free axes that isn't supported | Lock the extra axes |
| PGD0075 | A spring holds no moving body | Connect the spring to a rigid body |
| PGD0075 | The joint's class isn't supported, or a slider's angular limits let it turn | Use a joint from the table above. Set the slider's angular limits to 0 and 0 |
| PGD0076 | Node A or Node B doesn't point to a physics body in the same scene | Fix the path, or leave it empty for the world |
{% endtab %}
{% tab title="Godot C#" %}
## If you get an error

| Error | Cause | Fix |
|---|---|---|
| PGD0075 | A `Generic6DOFJoint3D` has a combination of free axes that isn't supported | Lock the extra axes |
| PGD0075 | A spring holds no moving body | Connect the spring to a rigid body |
| PGD0076 | Node A or Node B doesn't point to a physics body in the same scene | Fix the path, or leave it empty for the world |
{% endtab %}
{% endtabs %}

## Next

* [Characters](character.md): characters that ride platforms and push crates.
* [Differences from your engine](differences.md): how joints settle, spring and break.
