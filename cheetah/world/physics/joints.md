---
description: Hold 3D bodies together with hinges, welds, sliders, ball joints, springs and ropes, drive them, and hear when a joint breaks.
---

# Joints

A joint holds two bodies to each other, or one body to the world: a weld, a hinge, a slider, a ball joint, a spring, a
rope. Doors, chains, cranes and bridges are all built from joints.

A few things are true of every joint:

- Its anchors are where the scene has them when the game starts, and its angles count from there.
- It says whether the two bodies it joins can touch each other.
- It can **break** past a force or a torque. The step it breaks in still holds, the next holds nothing, and the joined
  body hears about it on every machine, in the tick it breaks.

## A door that snaps off its hinge

Each example below hears its joint break and remembers how hard it was pulled.

{% tabs %}
{% tab title="Unity" %}
Put a `PurrHingeJoint` with a **Break Force** on the door, and this script beside it:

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
{% endtab %}
{% tab title="Godot" %}
Add a `PurrJoint3D` child with a **Break Force** to the joint (see [Joints during play](#joints-during-play)), and put
this script on the body in **Node B**:

{% code title="chain.gd" %}
```gdscript
class_name Chain
extends SimulatedRigidBody3D

var snapped := false
var held := 0.0


func _ready() -> void:
	Simulated.on(joint_broke, _on_joint_broke)


func _on_joint_broke(_other: Node3D, force: Vector3, _torque: Vector3) -> void:
	snapped = true
	held = force.length()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Add a `PurrJoint3D` child with a **Break Force** to the joint (see [Joints during play](#joints-during-play)), and put
this script on the body in **Node B**:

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
{% endtab %}
{% tab title="Three.js" %}
The hall spawns a static post and a door, and hinges the door to the post with limits and a break force:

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
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## The package's joints

The package's `PurrFixedJoint`, `PurrHingeJoint`, `PurrSpringJoint`, `PurrCharacterJoint` and `PurrConfigurableJoint`
(**Add Component > PurrNet Cheetah > Purr Hinge Joint** and the others) have the fields of Unity's joints of the same
names in the Inspector. Adding one adds a `PurrRigidbody` too.

A joint on an object with a `PurrRigidbody` joins that body to its **Connected Body** (another object's
`PurrRigidbody`), or to the world where it has none, with a match joint that does what Unity's does. Its anchors are
where Unity has them when the game starts: with **Auto Configure Connected Anchor**, where the object's **Anchor** is;
without it, at the **Connected Anchor**. Its angles count from there, as Unity's do.

Unity's own joints hold Unity's own bodies and aren't read. The right-click conversion
([Bodies and colliders](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics)) turns a rig of them
into the package's.

| The joint | In the match |
|---|---|
| `PurrFixedJoint` | A weld: the two bodies keep their places relative to each other |
| `PurrHingeJoint` | A hinge about its **Axis** at its **Anchor**, with its **Limits**, its **Motor** (**Target Velocity** and **Force**) and its **Spring** (**Spring**, **Damper**, **Target Position**, and **Use Acceleration** for a spring of acceleration), turning the same way round as Unity's |
| `PurrSpringJoint` | A spring between the two anchors, of its **Spring** and **Damper**, that pulls where they're further apart than **Max Distance** and its **Tolerance**, as Unity's does |
| `PurrCharacterJoint` | A ball joint that twists about its **Axis** between its **Low** and **High Twist Limit**, and swings as far as its **Swing 1 Limit** in any direction |
| `PurrConfigurableJoint`, by its motions | All six Locked: a weld. X, Y and Z Locked: a hinge where two angular motions are Locked, about the third's axis (Angular X between its Low and High Limits, Angular Y or Z as far as its Limit either way), and otherwise a ball joint (a cone as far as Angular Y and Z go, its twist limited unless Angular X is Free). One linear motion Free or Limited and the other five Locked: a slider along that axis, a **Linear Limit** either way. X, Y and Z Limited with the angular ones Free: a rope as long as the Linear Limit. All six Free: the two are only kept from touching |
| **Enable Collision** | The two bodies touch each other, as in Unity; off, they pass through each other |
| A joint in a prefab, and an instance's change of its Connected Body | The same, with each instance joined to its own bodies |

A joint whose Connected Body is kept Unity's (`UnityOnlyPhysics`) or is inactive isn't joined, and the build says so.
So is a `PurrConfigurableJoint` of other motions, with its own bodies and the ones it joins.

**What a joint has that the match doesn't carry is reported when the game is built, and the rest of it is joined:**

- a motor's **Free Spin**;
- the limits' **Bounciness** and their springs (the limits are hard);
- what of a `PurrConfigurableJoint`'s drives isn't carried (below);
- **Swap Bodies** on a joint nothing drives;
- the mass scales;
- a `PurrSpringJoint`'s **Min Distance** (it pulls and doesn't push);
- a `PurrCharacterJoint` that swings further one way than the other (it swings as far as the larger, in any
  direction);
- a swing past 90 degrees (held to 90, the widest cone the match has);
- limits past 178 degrees (held to 178).

A `PurrConfigurableJoint` ball joint whose Angular Y or Z Motion is Free swings freely.

### Configurable joint drives

A `PurrConfigurableJoint`'s drives move it as Unity's do:

- On a hinge, its **Angular X Drive** (about X) or **Angular YZ Drive** (about Y or Z) springs it toward **Target
  Rotation**'s turn about that axis, and its damper turns it at **Target Angular Velocity**.
- On a slider, its **X**, **Y** or **Z Drive** springs it toward **Target Position** and moves it at **Target
  Velocity**.
- On a ball joint, its **Angular YZ Drive** springs it toward **Target Rotation**.
- In **Slerp** mode, the **Slerp Drive** does a hinge's or a ball's work.

Each spring is as stiff as Unity's whatever the bodies weigh, with **Use Acceleration** too, and the targets turn the
same way as Unity's: the object goes the other way from a target, as in Unity, and as given with **Swap Bodies**. The
same drives and targets are read and set from simulated code:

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

What isn't carried is reported when the game is built, and the rest is driven: a weld's, a rope's or a free joint's
drives; a ball's **Angular X Drive** apart from its **Angular YZ Drive** (the YZ one drives it every way); a spring's
**Maximum Force** (it springs as hard as it needs to); a damper with no spring and no target velocity (it doesn't damp);
and **Configured In World Space** (the targets stay in the joint's axes). A drive whose **Maximum Force** is 0 does
nothing, as in Unity. In code, a drive or a target is set whole, in a statement of its own.

## When a joint breaks

A joint breaks when its force exceeds **Break Force** (newtons) or its torque exceeds **Break Torque** (newton meters).
The first five steps that solve a new joint let it settle before either limit applies.

The joint's object hears `Events.JointBroke` (the example above):

- `j.force` is the force averaged over the whole physics step, and `j.force.magnitude` its length, which is what Unity
  hands `OnJointBreak`, whichever limit broke it.
- `j.torque` is the torque, `j.joint` the joint that broke, and `j.other` the object it joined this one to.

Unity's own `OnJointBreak(float breakForce)` marked `[On<Events.JointBroke>]` runs the same, and the build says so
(PCS0584). Its quick fix rewrites it as `OnJointBroke`, with `float breakForce = j.force.magnitude;` as its first line
where it reads the force. A method that only shows the break (a sound) is
`[On<Events.JointBroke>, Local] void OnJointBreak(float breakForce)`. Unity's own physics never breaks a simulated
joint, so an unmarked `OnJointBreak` never runs: the build warns about it (PCS0909), and the quick fix writes the
marked form.

### Tuning break limits

{% hint style="warning" %}
**Choose the tick rate before tuning joints.** A weld holding 1 kg still under normal gravity carries 9.81 N. If it
stops that mass moving down at 1 m/s in one step, the extra force is 1 N·s divided by the step duration. At 50 Hz the
total is 59.81 N. At 60 Hz it's 69.81 N, enough to snap a settled weld rated at 65 N. Changing the rate can also change
when bodies make contact and how a chain of joints shares a load.
{% endhint %}

For a bridge, leave both limits infinite and track each plank's peak in `[Simulate]` with
`peak = Mathf.Max(peak, joint.currentForce.magnitude);`, using a `float` field that starts at zero. Reset it before each
crossing. If safe loads peak at 24,000 N and overloads reach 40,000 N, try `joint.breakForce = 32000f;`. Check
`joint.currentTorque.magnitude` separately. Repeat with the same inputs on the same ticks whenever you change the rate,
then vary the truck's arrival tick to catch other impacts.

With a finite limit, the joint is gone before the next `[Simulate]` can read `currentForce` for the step that broke it.
Include `j.force.magnitude` from `Events.JointBroke` in your peak.

## Joints in simulated code

In a `[Simulate]` method, `GetComponent<PurrHingeJoint>()` is the object's first hinge, whether the scene's or one your
code added, and `GetComponent<PurrJoint>()` its first joint of any kind. It is `null` where the object has none, and
once the joint has broken or been destroyed.

{% hint style="info" %}
Plain C# and PlayMode tests calling Unity's `GetComponent` on the GameObject can still find the scene component after
the match destroys the joint. Adding a joint in simulated code creates no Unity component, so Unity's lookup misses it
even while it holds. To display or test whether the joint is still attached, store the result of the simulated lookup
in a simulated field and read that field.
{% endhint %}

Read and change the joint in simulation like this:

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

### Adding and removing joints

`gameObject.AddComponent<PurrFixedJoint>()`, `<PurrHingeJoint>()`, `<PurrSpringJoint>()` and `<PurrCharacterJoint>()`
add a joint with Unity's defaults, and the lines right after it that set it are what it is made with. This sticky
object welds itself to the first body it hits:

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

The joint is made at the end of the tick, as a spawned object is, so the tick never sees it half made. From the next
tick, `GetComponent<PurrFixedJoint>()` finds it. A line further down that sets it in the same tick is refused, with
where to move it. `Destroy(joint)` removes it at the end of the tick.

A joint kept in a field (`PurrHingeJoint door;`, private or `[NonSerialized]`) belongs to the match like any field: a
snapshot, a rollback and a player who joins all have it.

### Members

| Member | In the match |
|---|---|
| `connectedBody` | The body it holds its object to, `null` for the world. When set, the joint holds the two from where they are now, and its angle counts from there. A destroyed body, or the object's own, joins it to the world |
| `anchor`, `connectedAnchor`, `autoConfigureConnectedAnchor`, `axis` | As Unity's: when set, the joint's frames move, from where the bodies are now |
| `breakForce`, `breakTorque`, `currentForce`, `currentTorque` | As Unity's, measured over the physics step ([When a joint breaks](#when-a-joint-breaks)). A game whose code reads or sets them has every joint measured |
| `enableCollision` | As Unity's |
| A `PurrHingeJoint`'s `angle`, `velocity`, `useLimits`, `limits`, `useMotor`, `motor` | In degrees and degrees per second, as Unity's |
| A `PurrHingeJoint`'s `useSpring`, `spring`, `useAcceleration` | As Unity's: a stiffness in newton meters per radian (radians per second squared per radian with `useAcceleration`), a damper, and a target in degrees ([Springs](#springs)) |
| A `PurrSpringJoint`'s `spring`, `damper`, `minDistance`, `maxDistance`, `tolerance` | As Unity's: it pulls where the anchors are further apart than Max Distance and its Tolerance ([Springs](#springs)) |
| A `PurrCharacterJoint`'s `swingAxis`, `lowTwistLimit`, `highTwistLimit`, `swing1Limit`, `swing2Limit` | As Unity's, except that the swing is one cone ([differences](differences.md)) |
| `JointLimits`, `JointMotor`, `JointSpring`, `SoftJointLimit` and the other values | Made, read and set as in Unity |

### Springs

A spring is set as in Unity, in Unity's numbers, and reads back as set:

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

Behind the scenes, the match's springs are a frequency over what they move. So before each physics step, a spring
your code reaches is worked out again from the bodies' masses as the match has them then: a hinge's from how they turn
about its axis, a `PurrSpringJoint`'s from their masses. It springs as stiffly as Unity's whatever the bodies weigh,
and a body whose `mass` your code changes is sprung by its new mass.

A hinge's `useAcceleration` (**Use Acceleration** in the Inspector) makes its spring one of acceleration, as in Unity:
it springs the same whatever the bodies weigh, and its motor is untouched, as Unity's is. A game whose code reads or
sets a spring, or adds a `PurrSpringJoint`, has every hinge and `PurrSpringJoint` carry Unity's numbers for its spring.

### Not reachable from code yet

A `PurrConfigurableJoint`'s drives and their targets can be reached from code (above), but its other members and
`AddComponent<PurrConfigurableJoint>()` can't yet: its motions are baked when the game is built. Set them in the
Inspector, or on a prefab that's spawned. A joint in a field the Inspector shows isn't taken yet either: keep it
private and assign it in code (`door = GetComponent<PurrHingeJoint>();`). The build reports each, with what to write.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Godot's joints

Add Godot's joints to your scene as usual. **Node A** and **Node B** are the two bodies (leave one empty to join the
other to the world), and the joint's place and turn are its anchor, so its angle is 0 where the scene has the bodies.
Turn **Exclude Nodes From Collision** off to let the two touch each other.

| Joint | In the match |
|---|---|
| `PinJoint3D` | A ball joint |
| `HingeJoint3D` | A hinge about the joint's z, as Godot's, with **Use Limit** (Lower and Upper) and its **Motor** |
| `SliderJoint3D` | A slider along the joint's x, within its linear limits; its angular limits (0 and 0) hold its turn |
| `ConeTwistJoint3D` | A ball joint swinging as far as its **Swing Span**, and twisting within its **Twist Span** where that's under 180 degrees |
| `Generic6DOFJoint3D` | Lock every axis for a weld, free one angular axis for a hinge or one linear axis for a slider, or free all three angular axes without limits, springs or motors for a ball joint. An axis is locked when its limit is on and Lower is at least Upper. A hinge or slider uses the free axis's limit, spring (Stiffness, Damping, Equilibrium Point) and motor |

## A swinging crane

Under an unrotated `SimulatedIdentity` root, place a static **Mast**, a rigid **Boom** extending from the mast, and a
rigid **Hook** hanging from the boom's tip. Give each a collision shape. Add two joints as siblings of the bodies, with
these Inspector values:

| Joint | Node A | Node B | Position and settings |
|---|---|---|---|
| `HingeJoint3D` | Mast | Boom | At the pivot on top of the mast. Set **Rotation** to (−90°, 0°, 0°) so local +Z points along world +Y. Enable **Use Limit**, and set **Lower** to −75° and **Upper** to 75° |
| `PinJoint3D` | Boom | Hook | At the attachment point on the tip. The hook can swing freely about that point |

The boom's starting direction is zero. In a saved `.tscn` the limits are in radians, so the same hinge has
`angular_limit/enable = true`, `angular_limit/lower = -1.309` and `angular_limit/upper = 1.309`.

For a steady drive, enable the hinge's **Motor**. The match uses **Target Velocity** as the target angular speed in
radians per second and **Max Impulse** as its torque cap.

For player control, leave the motor off and set the boom's angular velocity in its simulated tick, before physics. Use
`angular_velocity = Vector3.UP * speed` in GDScript or `AngularVelocity = Vector3.Up * speed;` in C#. A negative speed
reverses the turn. The hinge limits still apply.

## Joints during play

The build reads joints and their settings from the scene. To spawn a crane during play, instantiate a packed scene
containing its bodies and joints. Free the scene root to remove the assembly. Simulated code can't add or remove a
single joint between existing bodies, retarget it or change its motor.

For a joint that breaks, or that welds two bodies, add a `PurrJoint3D` child to the joint and set its **Break Force**
(newtons), **Break Torque** (newton meters) or **Fixed** (the joint made fully rigid). The body in **Node B** hears the
break:

- in GDScript, with `Simulated.on(joint_broke, fn)` (`fn(other, force, torque)`, on a `SimulatedRigidBody3D` or
  `SimulatedAnimatableBody3D`);
- in C#, with `[On<Events.JointBroke>]` (`e.Joint`, `e.Other`, `e.Force`, `e.Torque`).

The other body is **Node A**. If both bodies need to react, have B notify A from that handler. For a breakable joint
anchored to the world, leave A empty and put the body that needs the event in B.

## What is refused

Both builders refuse a `Generic6DOFJoint3D` with an unsupported combination of free axes, or a spring without a moving
body (PGD0075): lock the extra axes, or connect the spring to a rigid body. For PGD0076, check that each nonempty
Node A or Node B points to a physics body in the same scene.
{% endtab %}
{% tab title="Three.js" %}
## Joints in code

`Physics3D.distanceJoint`, `hingeJoint`, `sliderJoint`, `ballJoint`, `fixedJoint` and `wheelJoint` join two entities
(or an entity's body and a static one) in simulated code, and `Physics3D.ignoreCollision(a, b)` keeps two bodies from
touching.

Each takes:

- `anchorA` and `anchorB`, in each body's own space;
- `rotationA`, `rotationB` and `collideConnected`;
- `breakForce` and `breakTorque` (0, the default, never breaks);
- its own limits, springs (`hertz`, `dampingRatio`) and motor (`enableMotor`, `motorSpeed`, `maxMotorTorque` or
  `maxMotorForce`).

Angles are in radians.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
GDScript also reports PGD0075 for an unsupported joint class, or for a slider whose angular limits let it turn.
{% endtab %}
{% endtabs %}

## Next

- [Where it differs from your engine](differences.md) for the details of how joints settle, spring and break.
- [Characters](character.md) for walking characters that ride and push.
