---
description: Put a hitbox on a hand, read where a bone is, move a bone, and make a hand reach for a place.
---

# Bones and hitboxes

A character with a [`PurrAnimator`](../animation.md) has its bones in the match. Your simulated code can read them, move them and put hitboxes on them.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
On the web, simulated code can read an animator's states, but not its bones. For a hit at a moment of a swing, use the state's [`events`](../animation.md).
{% endhint %}
{% endtab %}
{% tab title="Unity" %}
## Put a hitbox on a bone

Add a collider, such as a `BoxCollider`, to the bone's object or to a child of it. It moves with the animation.

It can be part of the character's `PurrRigidbody`. If you give the bone a separate `PurrRigidbody`, turn on **Is Kinematic** there.

## Read where a bone is

Drag the bone into a field, and read its `Transform`:

```csharp
public class Shooter : SimulatedIdentity
{
    public Transform muzzle;
    public Vector3 firedFrom;

    [Simulate]
    void Fire()
    {
        if (Input.GetButtonDown("Fire1"))
            firedFrom = muzzle.position;
    }
}
```

Anything under a bone moves with it: `sword.SetParent(hand)`. On a Humanoid, `anim.GetBoneTransform(HumanBodyBones.RightHand)` needs no field.

## Move a bone

Set it in a method that runs after the animation, every tick:

```csharp
public class Recoil : SimulatedIdentity
{
    public Transform upperArm;
    public float kick;

    [Simulate, After(Stages.Animation)]
    void Kick()
    {
        upperArm.localRotation *= Quaternion.Euler(0, 0, kick);
    }
}
```

The bones and hitboxes under it move too.

## Reach for a place

A hand can hold a ledge, and a head can look at a player:

```csharp
public class Climber : SimulatedIdentity
{
    public Vector3 ledge, target;

    [Simulate]
    void Hold(PurrAnimator anim)
    {
        anim.SetIKPosition(AvatarIKGoal.RightHand, ledge);
        anim.SetIKPositionWeight(AvatarIKGoal.RightHand, 1);
        anim.SetLookAtPosition(target);
        anim.SetLookAtWeight(1);
    }
}
```

* `SetIKHintPosition` and its weight choose where the elbow or knee points.
* `SetIKRotation` and its weight turn the hand or foot.
* On a Generic rig, name the bone by its path: `anim.SetIKPosition("Hips/Leg/Foot", place)`.
{% endtab %}
{% tab title="Godot" %}
## Put a hitbox on a bone

1. Add a `BoneAttachment3D` to the `Skeleton3D`, and choose its bone.
2. Put an `AnimatableBody3D` with its shape under it.

In 2D, put an `AnimatableBody2D` with its shape under the limb.

## Read where a bone is

Put a `Marker3D` under the `BoneAttachment3D`, and set a field to it. The marker needs no script:

{% code title="shooter.gd" %}
```gdscript
class_name Shooter
extends SimulatedIdentity

@export var muzzle: Marker3D

var fired_from := Vector3.ZERO


#@simulate
func _fire(_delta: float) -> void:
	if muzzle != null and Input.is_action_just_pressed("fire"):
		fired_from = muzzle.global_position
```
{% endcode %}

In 2D, put a `Marker2D` under the limb, or set the field to the limb itself.

## Move a bone

Set a field to the bone's `BoneAttachment3D`, or in 2D to the limb. Move it in a function that runs after the animation, every tick:

{% code title="recoil.gd" %}
```gdscript
class_name Recoil
extends SimulatedIdentity

@export var upper_arm: Node3D

var kick := 0.0


#@simulate @after(Stages.ANIMATION)
func _kick(_delta: float) -> void:
	if upper_arm != null:
		upper_arm.quaternion *= Quaternion(Vector3.BACK, kick)
```
{% endcode %}

The bones and hitboxes under it move too.

## Reach for a place

A hand can hold a ledge, and a head can look at a player. This is for 3D:

{% code title="climber.gd" %}
```gdscript
class_name Climber
extends SimulatedIdentity

@onready var anim: PurrAnimator = $PurrAnimator

var ledge := Vector3.ZERO
var target := Vector3.ZERO


#@simulate
func _hold(_delta: float) -> void:
	anim.set_ik_position("RightHand", ledge)
	anim.set_ik_position_weight("RightHand", 1.0)
	anim.set_look_at_position(target)
	anim.set_look_at_weight(1.0)
```
{% endcode %}

* `RightHand` is the bone's name in the `Skeleton3D`. The two bones above it bend.
* `set_ik_hint_position` and its weight choose where the elbow or knee points.
* `set_ik_rotation` and its weight turn the hand or foot.
* The bone that looks is named `Head`. For another name, call `anim.set_look_at_head("skull")` in the same tick.
{% endtab %}
{% tab title="Godot C#" %}
## Put a hitbox on a bone

1. Add a `BoneAttachment3D` to the `Skeleton3D`, and choose its bone.
2. Put an `AnimatableBody3D` with its shape under it.

In 2D, put an `AnimatableBody2D` with its shape under the limb.

## Read where a bone is

Put a `Marker3D` under the `BoneAttachment3D`, and set a field to it. The marker needs no script:

{% code title="Shooter.cs" %}
```csharp
public partial class Shooter : SimulatedIdentity
{
    [Export] public Marker3D Muzzle;
    public Vector3 FiredFrom;

    [Simulate]
    void Fire()
    {
        if (Muzzle != null && Input.IsActionJustPressed("fire"))
            FiredFrom = Muzzle.GlobalPosition;
    }
}
```
{% endcode %}

In 2D, put a `Marker2D` under the limb, or set the field to the limb itself.

## Move a bone

Set a field to the bone's `BoneAttachment3D`, or in 2D to the limb. Move it in a method that runs after the animation, every tick:

{% code title="Recoil.cs" %}
```csharp
public partial class Recoil : SimulatedIdentity
{
    [Export] public Node3D UpperArm;
    public float Kick;

    [Simulate, After(Stages.Animation)]
    void Turn()
    {
        if (UpperArm != null)
            UpperArm.Quaternion *= new Quaternion(Vector3.Back, Kick);
    }
}
```
{% endcode %}

The bones and hitboxes under it move too.

## Reach for a place

A hand can hold a ledge, and a head can look at a player. This is for 3D:

{% code title="Climber.cs" %}
```csharp
public partial class Climber : SimulatedIdentity
{
    public Vector3 Ledge, Target;

    [Simulate]
    void Hold(PurrAnimator anim)
    {
        anim.SetIKPosition("RightHand", Ledge);
        anim.SetIKPositionWeight("RightHand", 1);
        anim.SetLookAtPosition(Target);
        anim.SetLookAtWeight(1);
    }
}
```
{% endcode %}

* `RightHand` is the bone's name in the `Skeleton3D`. The two bones above it bend.
* `SetIKHintPosition` and its weight choose where the elbow or knee points.
* `SetIKRotation` and its weight turn the hand or foot.
* The bone that looks is named `Head`. For another name, call `anim.SetLookAtHead("skull")` in the same tick.
{% endtab %}
{% tab title="Unreal" %}
## Hit a bone

The bodies of the mesh's **Physics Asset** follow the match's bones. A trace meets the arm where players see it, and `Hit.BoneName` says which bone it met.

## Read where a bone is

Call `GetSocketLocation` on the animator, with the name of a bone or a socket:

```cpp
const FVector From = Animator->GetSocketLocation(TEXT("hand_r"));
```

`GetSocketRotation` and `GetSocketTransform` give you the rest.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
## Good to know

* **Set the animator in one method, and use the bones in another.** A method that sets a parameter or a trigger runs before the animation. There, a bone is still where the last tick had it.
* **Moving a bone never adds up.** Each tick starts from the animation again. If you stop setting a bone, it returns to its place in the animation.
* **A weight is from 0 to 1,** and starts at 0. Change it over a few ticks to ease in and out.
* **Move first, then reach.** If one method does both, set the place after the move.
* **If the place is too far away,** the arm or leg points there, fully stretched.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](../physics/queries.md): find what a shot or a punch hits.
* [More about animation](details.md): all calls of the animator, and exact timing.
