---
description: Bodies, touches, traces and walking characters in PurrNet Cheetah for Unreal.
---

# Physics in Unreal

Your simulated Actors can fall, collide, push each other and walk. You use two components in place of Unreal's:

| Instead of | Add |
|---|---|
| Simulate Physics | **Purr Body** |
| Character Movement Component | **Purr Character Movement** |

Their settings and functions have Unreal's names. Units are Unreal's too: centimeters, Z up, and the World Settings' gravity.

Unreal's own physics doesn't give exactly the same result on two machines, so a match can't use it. Cheetah runs its own physics over the collision your level and Actors already have.

## Make a body that falls and is pushed

1. Give a simulated Actor some collision: a Box, Sphere or Capsule Collision, or a Static Mesh with simple collision.
2. Add a **Purr Body**. In a Blueprint, that's **Add > Purr Body**. In C++, make it in the constructor.

This is the Arena sample's crate:

{% code title="Crate.h" %}
```cpp
UCLASS()
class PURRARENA_API ACrate : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ACrate();

	UPROPERTY(VisibleAnywhere, Category = "Crate") TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() FVector Home = FVector::ZeroVector;
	UPROPERTY() FQuat Facing = FQuat::Identity;

	ON(Spawned) void Setup();
	ON(Restarted) void Reset();

	virtual void BeginPlay() override; // This machine's: its color
};
```
{% endcode %}

{% code title="Crate.cpp" %}
```cpp
ACrate::ACrate()
{
	UBoxComponent* Box = CreateDefaultSubobject<UBoxComponent>(TEXT("Box"));
	Box->SetBoxExtent(FVector(50));
	Box->SetCollisionProfileName(TEXT("BlockAllDynamic"));
	RootComponent = Box;
	Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
	ArenaLook::AddShape(this, TEXT("Mesh"), TEXT("Cube"), FVector::ZeroVector, FVector(1));
}

void ACrate::Setup()
{
	Home = GetActorLocation();
	Facing = GetActorQuat();
}

void ACrate::Reset()
{
	SetActorLocationAndRotation(Home, Facing);
	Body->SetPhysicsLinearVelocity(FVector::ZeroVector);
	Body->SetPhysicsAngularVelocityInRadians(FVector::ZeroVector);
}
```
{% endcode %}

`ArenaLook::AddShape` is the sample's own helper that adds a basic-shape mesh.

The crate falls, and heroes push it. The Arena's bullet knocks it with `Crate->Body->AddImpulse(GetActorForwardVector() * Push, true);`.

### Settings

In the Purr Body's Details:

| Setting | What it does |
|---|---|
| **Type** | **Dynamic**: pushed by gravity, by what it meets and by impulses. **Kinematic**: goes where code puts its Actor, and pushes what's in its way |
| **Mass** | In kilograms. 0 works it out from its shapes' size and their physical materials' density |
| **Gravity Scale** | How much of the gravity pulls it. 0 is none |
| **Linear Damping**, **Angular Damping** | How fast it slows down |
| **Use CCD** | For what is small and fast: it doesn't pass through another moving body between two ticks |
| **Lock X/Y/Z Translation**, **Lock X/Y/Z Rotation** | Keeps it from moving or turning along that axis. The Arena's hero locks all three rotations so it stays upright |

### Functions

Call these in simulated code, or use the same functions as nodes of the Purr Body in a Blueprint:

* **Push**
  * `AddImpulse(Impulse, bVelChange)`. The impulse is in kilogram centimeters a second. With `bVelChange`, it is a change of speed, whatever the body weighs.
  * `AddAngularImpulseInRadians`.
  * `AddForce` and `AddTorqueInRadians` push for one tick. Call them each tick they push.
* **Set**
  * Speed: `SetPhysicsLinearVelocity`, `SetPhysicsAngularVelocityInRadians`, `SetPhysicsAngularVelocityInDegrees`.
  * Behavior: `SetEnableGravity`, `SetLinearDamping`, `SetAngularDamping`, `SetSimulatePhysics` (true for Dynamic, false for Kinematic).
  * Sleep: `WakeAllRigidBodies`, `PutAllRigidBodiesToSleep`.
* **Read**
  * Speed: `GetPhysicsLinearVelocity`, `GetPhysicsAngularVelocityInRadians`, `GetPhysicsAngularVelocityInDegrees`.
  * The rest: `GetMass`, `GetLinearDamping`, `GetAngularDamping`, `IsGravityEnabled`, `IsSimulatingPhysics`, `IsAnyRigidBodyAwake`.

`SetActorLocation` and the rest still work. A dynamic body is put there at once. A kinematic one goes there over the tick, and pushes what's in its way.

## React to a touch

Write an `ON(Touched)` method. A simulated Actor hears its collision meet another's:

{% code title="Bullet.cpp" %}
```cpp
void ABullet::Hit(const FTouched& Touch)
{
	AHero* Hero = Cast<AHero>(Touch.Other);
	if (bSpent || (Hero && Hero == Shooter)) return;
	if (Cast<ABullet>(Touch.Other)) return;
	if (Hero) Hero->Send(FDamaged{.Amount = 1, .From = Shooter});
	if (ATarget* Target = Cast<ATarget>(Touch.Other)) Target->Send(FDamaged{.Amount = 1, .From = Shooter});
	if (ACrate* Crate = Cast<ACrate>(Touch.Other)) Crate->Body->AddImpulse(GetActorForwardVector() * Push, true);
	bSpent = true;
	Destroy();
}
```
{% endcode %}

`Hit` is declared `ON(Touched) void Hit(const FTouched& Touch);`. The bullet's sphere overlaps everything, so it passes through what it meets and hears each touch. A shape like this is called a *sensor*.

| Event | When | What it has |
|---|---|---|
| `ON(Touched)`, `FTouched` | Its collision started touching another's, or it entered one that overlaps | `Other`, `bSensor` (one of the two only overlaps) |
| `ON(Parted)`, `FParted` | They stopped touching | `Other`, `bSensor` |
| `ON(Hit)`, `FHit` | Its body met another faster than 1 m a second, each tick they go on meeting that fast | `Other`, `ImpactPoint`, `ImpactNormal` (the way this Actor was pushed), `Speed` in centimeters a second |

`Other` is `nullptr` for scenery. `Cast` tells you whether it's what you want.

In a Blueprint, these are **On Touched (Simulated)**, **On Parted (Simulated)** and **On Hit (Simulated)**. Unreal's own Event Hit node is local, not part of the match.

## Make a character that walks

**Purr Character Movement** walks, jumps, falls and crouches an Actor.

1. Make the Actor's root a Capsule Collision that blocks (the Collision Preset **Pawn**).
2. Add the component. In a Blueprint, that's **Add > Purr Character Movement**. In C++, hold it in a `UPROPERTY`.
3. Tell it where to go from a `SIMULATE` method:

```cpp
UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrCharacterMovement> Movement;
UPROPERTY(EditAnywhere) TObjectPtr<UInputAction> MoveAction;
UPROPERTY(EditAnywhere) TObjectPtr<UInputAction> JumpAction;

SIMULATE(WithOwner) void Think()
{
	const FVector2D Way = Input::Axis2D(MoveAction);
	Movement->AddMovementInput(FVector(Way.Y, Way.X, 0));
	if (Input::Triggered(JumpAction)) Movement->Jump();
}
```

The component moves the Actor once each tick, after your methods have said what to do.

### Move, jump and crouch

* **`AddMovementInput(Direction, Scale)`** walks that way this tick. A direction shorter than 1 is slower, like a stick held halfway. Its Z is ignored.
* **`Jump()`** jumps on the ground, and in the air while it has jumps left.
  * With `Input::Started`, the player only presses the jump.
  * With `Input::Triggered`, the player can hold it, and it keeps rising up to **Jump Max Hold Time**.
  * If it's still held on landing, it doesn't jump again until it's pressed anew. A press is a call in a tick after one with no call.
* **`Crouch()`** crouches from this tick, or from when it lands. **`UnCrouch()`** stands up as soon as there's room. The Actor stays where it is and its capsule gets shorter, so lower the mesh or camera in `Tick` by asking `IsCrouching()`.
* **`Launch(Speed, bXYOverride, bZOverride)`** throws it. **`StopMovement()`** stops it.
* **`Velocity`**, **`bOnGround`**, **`JumpCurrentCount`**, **`IsMovingOnGround()`**, **`IsFalling()`** and **`IsCrouching()`** say what it's doing.
* **`ON(Landed)`** with an `FLanded` runs when it lands after a fall. `Speed` is how fast it fell, in cm/s.

### Character settings

Its Details have Unreal's settings:

* **Walking**: **Max Walk Speed**, **Max Acceleration**, **Ground Friction**, **Braking Deceleration Walking**, **Max Step Height**, **Walkable Floor Angle**.
* **Crouching**: **Max Walk Speed Crouched**, **Crouched Half Height**.
* **Jumping**: **Jump Z Velocity**, **Jump Max Count**, **Jump Max Hold Time**.
* **In the air**: **Gravity Scale**, **Air Control**, **Falling Lateral Friction**, **Braking Deceleration Falling**.
* **Turning**: **Orient Rotation To Movement**, **Rotation Rate**.

### Make a side scroller

Tick **Constrain to Plane**. The character then keeps to the plane you placed it in, whatever pushes it. **Plane Constraint Normal** is the way that plane faces: (0, 1, 0) is the XZ plane, (1, 0, 0) the YZ plane.

### What it does on its own

* It climbs steps up to Max Step Height. Ground steeper than Walkable Floor Angle is a wall.
* It follows ground that drops by less than a step. Off a ledge, it falls.
* It rides what it stands on: a lift that code moves, a disc that turns, a body the physics moves. Its Velocity is measured against that floor.
* It pushes the bodies it walks into, and presses down on the one it stands on. Set how hard under **Physics Interaction**, or untick **Enable Physics Interaction** to push nothing.
* Bodies that come at it are stopped.
* Without a capsule it walks through everything, and the Output Log warns you.

## Look for things: traces and overlaps

Ask what's along a line or inside a shape. The answer is the same on every machine:

```cpp
FHitResult Hit;
if (Match::LineTrace(Hit, FVector(300, 0, 1000), FVector(300, 0, -1000))) Top = Hit.ImpactPoint.Z;
```

| Function | What it does |
|---|---|
| `Match::LineTrace(Hit, Start, End, Ignore, Channel)` | The first collision from Start to End that blocks Channel (Visibility if you leave it out), passing by Ignore, often `this` |
| `Match::SphereTrace(Hit, Start, End, Radius, Ignore, Channel)` | The same for a ball that goes from Start to End |
| `Match::SphereOverlapActors(Found, Location, Radius, Ignore)` | Fills Found with the match's Actors of its class that a ball there meets, and says whether there's any |
| `Match::BoxOverlapActors(Found, Location, Extent, Ignore)` | The same for a box along the world's axes. Extent is half its size |

**Traces**

* `Hit` has `ImpactPoint`, `ImpactNormal`, `Location`, `Distance` and `Time`. `Hit.GetActor()` is `nullptr` for scenery.
* To pass by several Actors, write `{this, Shield}` or give an array.
* If a trace starts inside a shape, it doesn't meet that shape.

**Overlaps**

* The type of `Found` decides what it finds: `TArray<AHero*> Near;` finds heroes.
* It finds each Actor once, including those that only overlap. The order is the same on every machine, but isn't by distance.
* Put the call on a line of its own. It can't be in a `while`'s condition.

There are also `BoxTrace`, `CapsuleTrace` and `CapsuleOverlapActors`. Each trace has a `Multi` form, which also gives what only overlaps on the way, and a `ForObjects` form, which looks for kinds of object. See [Raycasts and queries](../world/physics/queries.md).

In a Blueprint, use the nodes under **Cheetah > Match > Traces**, such as **Match Line Trace By Channel** and **Match Sphere Overlap Actors**.

## What the match collides with

You don't mark scenery. When you press Play, the match takes the level's collision:

| In your level | In the match |
|---|---|
| A simulated Actor with a Purr Body | A dynamic or kinematic body |
| A simulated Actor with collision and no Purr Body | A kinematic body that code moves, or a static one where its root isn't Movable |
| Any other Actor's collision that blocks (meshes, instanced meshes, Blocking Volumes) | Static scenery |
| Box, Sphere, Capsule and Convex shapes of simple collision | Used at the component's scale |
| A mesh set to Use Complex Collision As Simple | Its triangles, on scenery and on a simulated Actor with no Purr Body |
| A Landscape | Ground, with its collision's heights and holes, and its physical material |
| A physical material | Its Friction, Restitution and Density are the body's |
| A Physics Constraint that holds a simulated Actor | A joint |

**Object Type and channels.** Two shapes collide where each blocks the other. A shape that blocks nothing and overlaps something is a sensor: it reports touches and stops nothing.

**Joints.** A Physics Constraint becomes a welded, hinged, sliding or ball joint, by which of its limits are free. Disable Collision, motors and breaking go with it. Simulated code can also hold things and let go of them. See [Joints](../world/physics/joints.md).

## Details

### Run code after the physics step

A `SIMULATE` method can run after the physics step, to see where bodies ended up:

```cpp
SIMULATE(After = Stages::Physics) void Stepped();
```

`Stages::Physics` does nothing in a match that has no physics.

### Write your own character movement

Derive from `UPurrCharacterMovement` and override `NextVelocity` or `Move`. Or leave the component out and move the capsule yourself:

| Function | What it does |
|---|---|
| `Match::MoveCapsule(Motion, MaxStepHeight, WalkableFloorAngle)` | Takes the Actor along Motion as far as its capsule can go, sliding along walls and climbing steps. Returns an `FCapsuleMove` with `bFloor`, `bCeiling` and `bSide`. Call it on a line of its own |
| `Match::FloorMotion()` | How far what the capsule stands on goes this tick, in cm |
| `Match::CapsuleHalfHeight()` | Half the capsule's height, its round ends included |
| `Match::SetCapsuleHalfHeight(HalfHeight)` | Makes the capsule that tall, its feet where they are. `false`, and nothing changes, where there's no room over it |
| `Match::GravityZ()` | The World Settings' gravity, in cm/s², -980 by default |

### Differences from Unreal

* Mass is size times density. Unreal's own mass is lower for large objects. An impulse copied from another project may need **Mass** set, or `bVelChange`.
* If a component of the Actor has Simulate Physics on, it is turned off when the match shows the Actor, so the two don't fight.

### What it doesn't do

* A Purr Body with only complex collision: it needs simple collision.
* The physical materials painted on a Landscape.
* A Physics Constraint's soft limits, which are held as hard ones, and swings that differ.
* A body's speed in `Tick`: keep it in a `UPROPERTY` in simulated code, and read that.
* Swimming, flying and root motion with Purr Character Movement, and `ACharacter` itself. Put its mesh and Anim Blueprint on a simulated Actor.
* 2D physics. Hold 3D bodies in a plane with a Purr Body's **Plane**, and a character with [Constrain to Plane](#make-a-side-scroller).

[Differences from your engine](../world/physics/differences.md) has more.

## If something falls through

Look in the Output Log. It warns of:

* a mesh that blocks and has no simple collision,
* a Purr Body with no collision,
* a Landscape whose heights weren't loaded,
* a Physics Constraint it leaves out, with what to change.

## Next

* [Cars](../world/physics/cars.md): suspension, tires and a handbrake.
* [Input in Unreal](input.md): the keys and actions a character reads.
* [Events](../simulated-code/events.md): what an `ON` method hears, and local handlers.
* [Physics](../world/physics/README.md): the match's physics, explained for every engine.
