---
description: Physics in Cheetah for Unreal - the Purr Body and Purr Character Movement components, the level's collision, touches, hits, traces and overlaps.
---

# Physics

Unreal's own physics doesn't give exactly the same result on two machines, so the match can't use it. Instead, the match runs physics of its own over the collision your level and your Actors already have. You add a **Purr Body** where you would tick Simulate Physics, and a **Purr Character Movement** where you would use a Character Movement Component. Their settings and functions have Unreal's names, so most of what you know carries over.

Units are Unreal's: centimeters, Z up, and the World Settings' gravity.

[Physics](../world/physics/README.md) explains the match's physics for every engine. This page is what's specific to Unreal.

## A body: Purr Body

Give a simulated Actor some collision (a Box, Sphere or Capsule Collision, or a Static Mesh with simple collision) and a **Purr Body** component. In a Blueprint, that's **Add > Purr Body**. In C++, make it in the constructor. This is the Arena's crate:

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

`ArenaLook::AddShape` is the sample's own helper that adds a basic-shape mesh. The crate falls, is pushed by heroes, and is knocked by bullets: the Arena's bullet calls `Crate->Body->AddImpulse(GetActorForwardVector() * Push, true);` when it hits one.

### Its settings

In the Purr Body's Details:

| Setting | What it does |
|---|---|
| **Type** | **Dynamic**: pushed by gravity, by what it meets and by impulses. **Kinematic**: goes where code puts its Actor, and pushes what's in its way |
| **Mass** | In kilograms. 0 works it out from its shapes' size and their physical materials' density |
| **Gravity Scale** | How much of the gravity pulls it. 0 is none |
| **Linear Damping**, **Angular Damping** | How fast it slows down |
| **Use CCD** | For what is small and fast: it doesn't pass through another moving body between two ticks |
| **Lock X/Y/Z Translation**, **Lock X/Y/Z Rotation** | Keeps it from moving or turning along that axis. The Arena's hero locks all three rotations so it stays upright |

Mass is size times density. Unreal's own mass is lower for large objects, so an impulse copied from another project may need **Mass** set, or `bVelChange`.

### Its functions

Simulated code moves a body with the names Unreal gives a primitive's physics:

* Read: `GetPhysicsLinearVelocity`, `GetPhysicsAngularVelocityInRadians`, `GetPhysicsAngularVelocityInDegrees`, `GetMass`, `GetLinearDamping`, `GetAngularDamping`, `IsGravityEnabled`, `IsSimulatingPhysics`, `IsAnyRigidBodyAwake`.
* Push: `AddImpulse(Impulse, bVelChange)` (in kilogram centimeters a second, or a change of speed whatever it weighs with `bVelChange`), `AddAngularImpulseInRadians`, and `AddForce` and `AddTorqueInRadians`, which push for one tick: call them each tick they push.
* Set: `SetPhysicsLinearVelocity`, `SetPhysicsAngularVelocityInRadians`, `SetPhysicsAngularVelocityInDegrees`, `SetEnableGravity`, `SetSimulatePhysics` (true for Dynamic, false for Kinematic), `SetLinearDamping`, `SetAngularDamping`, `WakeAllRigidBodies`, `PutAllRigidBodiesToSleep`.

`SetActorLocation` and the rest still work: a dynamic body is put there, and a kinematic one goes there over the tick and pushes what's in its way. In a Blueprint, the same functions are nodes of the Purr Body.

## What the match collides with

You don't mark scenery. When you press Play, the level's collision becomes the match's:

* **A simulated Actor with a Purr Body** is a dynamic or kinematic body.
* **A simulated Actor with collision and no Purr Body** is a kinematic body that code moves, or a static one where its root isn't Movable.
* **Any other Actor's collision that blocks** (meshes, instanced meshes, Blocking Volumes) is static scenery.
* **Box, Sphere, Capsule and Convex** shapes of a component's simple collision are used at the component's scale.
* **A mesh set to Use Complex Collision As Simple** collides by its triangles, as scenery.
* **A Landscape** is ground, with its collision's heights and its physical material.
* **A physical material's** Friction, Restitution and Density are the body's.
* **Object Type and the channels it blocks** decide what collides: two shapes collide where each blocks the other. A shape that blocks nothing and overlaps something is a sensor: it reports touches and stops nothing.
* **A Physics Constraint** in the level that holds a simulated Actor becomes a joint: welded, hinged, sliding or a ball joint by which of its limits are free. Disable Collision and breaking go with it.

A component of the Actor that has Simulate Physics on is turned off when the match shows it, so the two don't fight.

The Output Log warns of what would be fallen through: a mesh that blocks and has no simple collision, a Purr Body with no collision, a Landscape whose heights weren't loaded. It also warns of a Physics Constraint it leaves out, with what to change.

## Touches and hits

A simulated Actor hears its collision meet another's:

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

`Hit` is declared `ON(Touched) void Hit(const FTouched& Touch);`. The bullet's sphere overlaps everything, so it's a sensor that passes through what it meets and hears each touch.

| Event | When | What it has |
|---|---|---|
| `ON(Touched)`, `FTouched` | Its collision started touching another's, or it entered one that overlaps | `Other`, `bSensor` (one of the two only overlaps) |
| `ON(Parted)`, `FParted` | They stopped touching | `Other`, `bSensor` |
| `ON(Hit)`, `FHit` | Its body met another faster than 1 m a second, each tick they go on meeting that fast | `Other`, `ImpactPoint`, `ImpactNormal` (the way this Actor was pushed), `Speed` in centimeters a second |

`Other` is `nullptr` for scenery, so `Cast` tells you whether it's what you want. In a Blueprint, these are **On Touched (Simulated)**, **On Parted (Simulated)** and **On Hit (Simulated)**. Unreal's own Event Hit node is this machine's, not the match's.

## Traces and overlaps

Ask the match what's along a line or inside a shape. These look at the match's collision, the same on every machine:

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

* A trace's `Hit` has `ImpactPoint`, `ImpactNormal`, `Location`, `Distance` and `Time`. `Hit.GetActor()` is `nullptr` for scenery.
* A trace passes by only the Actor it's given. One that starts inside a shape doesn't meet it.
* An overlap's class is the type of `Found`: `TArray<AHero*> Near;` finds heroes. It finds each Actor once, those that only overlap too, in an order that is the same on every machine but isn't by distance.
* An overlap needs a line of its own, so a `while`'s condition can't have one.

In a Blueprint: **Match Line Trace** and **Match Sphere Trace** with Break Hit Result, and **Match Sphere Overlap Actors** and **Match Box Overlap Actors** with their **Class** chosen on the node.

## Before and after the physics step

A `SIMULATE` method can run after the physics step, to see where bodies ended up:

```cpp
SIMULATE(After = Stages::Physics) void Stepped();
```

`Stages::Physics` does nothing in a match that has no physics.

## A character that walks: Purr Character Movement

Unreal's Character Movement Component isn't the same on two machines either. **Purr Character Movement** walks, jumps, falls and crouches a simulated Actor as Unreal's does, by its names. Its Actor's root is a Capsule Collision that blocks (the Collision Preset **Pawn**). In a Blueprint, add it with **Add > Purr Character Movement**. In C++, hold it in a `UPROPERTY` and tell it where to go from a `SIMULATE` method:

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

* **`AddMovementInput(Direction, Scale)`** walks that way this tick. A direction shorter than 1 is slower, as a stick held halfway is. Its Z is ignored.
* **`Jump()`** called in a tick it wasn't called the tick before is a press: it jumps on the ground, and in the air while it has jumps left. Called the ticks after, the jump is held, and keeps rising up to **Jump Max Hold Time**. Held as it lands, it doesn't jump again until pressed anew. So `Input::Triggered` holds the jump, and `Input::Started` only presses.
* **`Crouch()`** crouches from this tick, or from when it lands, until **`UnCrouch()`**, which stands up as soon as there's room. The Actor stays where it is and its capsule gets shorter, so lower a mesh or camera in `Tick` by asking `IsCrouching()`.
* **`Launch(Speed, bXYOverride, bZOverride)`** throws it, and **`StopMovement()`** stops it.
* **`Velocity`**, **`bOnGround`**, **`JumpCurrentCount`**, **`IsMovingOnGround()`**, **`IsFalling()`** and **`IsCrouching()`** say what it's doing.
* **`ON(Landed)`** with an `FLanded` hears it land after a fall. `Speed` is how fast it fell, in cm/s.

Its Details have Unreal's settings: **Max Walk Speed**, **Max Acceleration**, **Ground Friction**, **Braking Deceleration Walking**, **Max Step Height**, **Walkable Floor Angle**, **Max Walk Speed Crouched**, **Crouched Half Height**, **Jump Z Velocity**, **Jump Max Count**, **Jump Max Hold Time**, **Gravity Scale**, **Air Control**, **Falling Lateral Friction**, **Braking Deceleration Falling**, **Orient Rotation To Movement** and **Rotation Rate**.

* It climbs steps up to Max Step Height, and takes ground steeper than Walkable Floor Angle for a wall. On the ground it follows what falls away by less than a step; off a ledge it falls.
* It rides what it stands on: a lift that code moves, a disc that turns, a body the physics moves. Its Velocity is measured against that floor.
* It's a kinematic body: it pushes nothing by walking, and bodies that come at it are stopped.
* Without a capsule it walks through everything, and the Output Log warns you.

### A movement of your own

Derive from `UPurrCharacterMovement` and override `NextVelocity` or `Move`, or leave the component out and move the capsule yourself:

| Function | What it does |
|---|---|
| `Match::MoveCapsule(Motion, MaxStepHeight, WalkableFloorAngle)` | Takes the Actor along Motion as far as its capsule can go, sliding along walls and climbing steps. Returns an `FCapsuleMove` with `bFloor`, `bCeiling` and `bSide`. Call it on a line of its own |
| `Match::FloorMotion()` | How far what the capsule stands on goes this tick, in cm |
| `Match::CapsuleHalfHeight()` | Half the capsule's height, its round ends included |
| `Match::SetCapsuleHalfHeight(HalfHeight)` | Makes the capsule that tall, its feet where they are. `false`, and nothing changes, where there's no room over it |
| `Match::GravityZ()` | The World Settings' gravity, in cm/s², -980 by default |

{% hint style="info" %}
Not available in Unreal yet:

* Complex collision on simulated Actors (it works on scenery), a Landscape's holes and the physical materials painted on it, tapered capsules, and shapes changed while playing.
* A Physics Constraint's motors, soft limits and swings that differ, and a constraint in a class that code spawns.
* Multi traces, a body spawned at another scale than its class's, and teleporting a kinematic body.
* Reading a body's speed in `Tick`: keep it in a `UPROPERTY` in simulated code, and read that.
* For Purr Character Movement: swimming, flying, being turned by what it stands on, sliding down ground too steep to walk, pushing bodies, and `ACharacter` itself. Put its mesh and Anim Blueprint on a simulated Actor.
* 2D physics.
{% endhint %}

## Next

* [Input](input.md): the keys and actions a character reads.
* [Events](../simulated-code/events.md): what an `ON` method hears, and handlers on this machine.
