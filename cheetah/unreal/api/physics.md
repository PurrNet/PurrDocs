---
description: "API reference of Cheetah for Unreal. The match's 3D physics: bodies, colliders, joints, cars and queries."
---

# 3D physics

To learn how to use this, read [Physics](../../world/physics/README.md) or [Physics in Unreal](../../unreal/physics.md).

## EPurrBodyType

`enum EPurrBodyType`

What moves a Purr Body.

| Value | What it means |
|---|---|
| `Dynamic` | Pushed by gravity, by what it meets, and by impulses. |
| `Kinematic` | Goes where code puts its Actor, and pushes what's in its way. |

## UPurrBodyComponent

`class UPurrBodyComponent : UActorComponent`

Makes a simulated Actor a body of the match's physics, the same on every machine. Its shapes are the Actor's own collision: a Box, Sphere or Capsule Component, or a Static Mesh's simple collision. Unreal's Simulate Physics isn't the same on two machines, so the match doesn't use it.

| Property | What it is |
|---|---|
| `EPurrBodyType Type` | Whether physics moves it, or code does. |
| `float Mass` | In kilograms. 0 is what its shapes' size and their physical materials' density make it. |

{% version range=">=0.42.0" %}
| Property | What it is |
|---|---|
| `FVector CenterOfMassOffset` | How far from where its shapes put it its weight is centered, in the Actor's own axes. Lower, and a car tips over less. |
{% endversion %}

| Property | What it is |
|---|---|
| `float GravityScale` | How much of the project's gravity pulls it: 0 is none. |
| `float LinearDamping` | How quickly it slows down by itself. 0 is not at all. |
| `float AngularDamping` | How quickly its turning slows down by itself. 0 is not at all. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `float MaxAngularVelocity` | The fastest it spins. Unticked, it's Project Settings > Engine > Physics > Max Angular Velocity. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool bUseCCD` | For what is small and fast: it doesn't pass through another moving body between two ticks. |
| `bool bRewind` | Keeps where it was, for Match::Rewind: a shot is held against it where the player who fired saw it. For what can be shot, and Max Rewind in Project Settings > Plugins > PurrNet Cheetah says how far back. |

{% version range=">=0.42.0" %}
| Property | What it is |
|---|---|
| `EPurrPlane Plane` | For a 2D game: it never leaves this plane, and turns only within it. The locks below hold it besides. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool bLockXTranslation` | It never moves along the world's X. |
| `bool bLockYTranslation` | It never moves along the world's Y. |
| `bool bLockZTranslation` | It never moves along the world's Z. |
| `bool bLockXRotation` | It never turns around X. |
| `bool bLockYRotation` | It never turns around Y. |
| `bool bLockZRotation` | It never turns around Z. |

| Method | What it does |
|---|---|
| `FVector GetPhysicsLinearVelocity() const` | How fast it goes, in centimeters a second. |
| `FVector GetPhysicsAngularVelocityInRadians() const` | How fast it turns around each axis, in radians a second. |
| `FVector GetPhysicsAngularVelocityInDegrees() const` | How fast it turns around each axis, in degrees a second. |
| `float GetMass() const` | What it weighs, in kilograms. |
| `float GetLinearDamping() const` | How quickly it slows down by itself. |
| `float GetAngularDamping() const` | How quickly its turning slows down by itself. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `float GetMaxAngularVelocityInRadians() const` | The fastest it spins, in radians a second: its own Max Angular Velocity, or else the project's. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool IsGravityEnabled() const` | Whether gravity pulls it. |
| `bool IsRewindEnabled() const` | Whether it keeps where it was, for Match::Rewind. |
| `bool IsSimulatingPhysics() const` | Whether physics moves it: it's Dynamic. |
| `bool IsAnyRigidBodyAwake() const` | Whether it's awake. A body at rest falls asleep, until something wakes it. |
| `void SetPhysicsLinearVelocity(FVector NewVelocity, bool bAddToCurrent = false)` | How fast it goes from now on, in centimeters a second. bAddToCurrent adds that to its speed. |
| `void SetPhysicsAngularVelocityInRadians(FVector NewVelocity, bool bAddToCurrent = false)` | How fast it turns around each axis from now on, in radians a second. bAddToCurrent adds that to its turning. |
| `void SetPhysicsAngularVelocityInDegrees(FVector NewVelocity, bool bAddToCurrent = false)` | How fast it turns around each axis from now on, in degrees a second. bAddToCurrent adds that to its turning. |
| `void AddImpulse(FVector Impulse, bool bVelChange = false)` | In kilogram centimeters a second, or a change of its speed whatever it weighs. |
| `void AddAngularImpulseInRadians(FVector Impulse, bool bVelChange = false)` | A push that turns it, once. bVelChange: a change of how fast it turns, in radians a second, whatever it weighs. |

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `void AddAngularImpulseInDegrees(FVector Impulse, bool bVelChange = false)` | A push that turns it, once. bVelChange: a change of how fast it turns, in degrees a second, whatever it weighs. |
| `void AddForce(FVector Force, bool bAccelChange = false)` | For this tick: call it each tick it pushes. bAccelChange: whatever it weighs. |
| `void AddTorqueInRadians(FVector Torque, bool bAccelChange = false)` | Turns it for this tick: call it each tick it pushes. bAccelChange: in radians a second squared, whatever it weighs. |
| `void AddTorqueInDegrees(FVector Torque, bool bAccelChange = false)` | Turns it for this tick: call it each tick it pushes. bAccelChange: in degrees a second squared, whatever it weighs. |
| `void AddForceAtLocation(FVector Force, FVector Location)` | At a point of the level, so it turns about its center of mass as it goes. For this tick. |
| `void AddImpulseAtLocation(FVector Impulse, FVector Location)` | A push at a point of the level, once, so it turns about its center of mass as it goes. In kilogram centimeters a second. |
| `void AddRadialForce(FVector Origin, float Radius, float Strength, ERadialImpulseFalloff Falloff, bool bAccelChange = false)` | Away from Origin, where its center of mass is within Radius of it. RIF_Linear: the farther, the weaker. |
| `void AddRadialImpulse(FVector Origin, float Radius, float Strength, ERadialImpulseFalloff Falloff, bool bVelChange = false)` | An explosion's push of this body, away from Origin. RIF_Linear: the farther, the weaker, and none past Radius. |
| `FVector GetPhysicsLinearVelocityAtPoint(FVector Point) const` | How fast that point of it goes, its turning included. |
| `FVector GetCenterOfMass() const` | Where its weight is centered in the level. |
| `void SetCenterOfMass(FVector Offset)` | Centers its weight that far from where its shapes put it, in the Actor's own axes: Center Of Mass Offset in its Details. |
| `void SetMassOverrideInKg(float MassInKg, bool bOverrideMass = true)` | What it weighs from now on, in kilograms, or as its shapes make it where bOverrideMass is false. |
| `void SetUseCCD(bool bInUseCCD)` | Whether it stops at another moving body it would pass through between two ticks (Use CCD in its Details). |
{% endversion %}

| Method | What it does |
|---|---|
| `void SetEnableGravity(bool bGravityEnabled)` | Whether gravity pulls it from now on. |
| `void SetEnableRewind(bool bKeepsPast)` | Whether it keeps where it was from now on, for Match::Rewind (Rewind in its Details). |
| `void SetSimulatePhysics(bool bSimulate)` | Dynamic, or else Kinematic. |
| `void SetLinearDamping(float InDamping)` | How quickly it slows down by itself from now on. 0 is not at all. |
| `void SetAngularDamping(float InDamping)` | How quickly its turning slows down by itself from now on. 0 is not at all. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `void SetPhysicsMaxAngularVelocityInDegrees(float NewMaxAngVel, bool bAddToCurrent = false)` | The fastest it spins from now on, in degrees a second, whatever the project says (Max Angular Velocity in its Details). |
| `void SetPhysicsMaxAngularVelocityInRadians(float NewMaxAngVel, bool bAddToCurrent = false)` | The fastest it spins from now on, in radians a second, whatever the project says. |
{% endversion %}

| Method | What it does |
|---|---|
| `void SetMesh(const FMatchMesh& Mesh)` | What it meets from now on is the mesh's triangles, by their front: the ground of a level made in the match. A body of triangles stands still, so it's Static from then on. Give it again after a change to the mesh. |
| `void SetMesh(const TArray<FVector>& Vertices, const TArray<int32>& Indices)` | The same by the mesh's own points and triangles, in the order FMatchMesh's Indices are. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `void SetCollisionResponseToChannel(ECollisionChannel Channel, ECollisionResponse NewResponse)` | What each collision component of the Actor does from now on with what is of that channel: ECR_Block, ECR_Overlap or ECR_Ignore. |
| `void SetCollisionResponseToAllChannels(ECollisionResponse NewResponse)` | What each collision component of the Actor does from now on with everything: with ECR_Ignore it goes through the level. |
| `void SetCollisionObjectType(ECollisionChannel Channel)` | The kind of object the Actor is from now on, to what it meets and to traces: ECC_Pawn, or one of the project's own. |
{% endversion %}

| Method | What it does |
|---|---|
| `void ClearMesh()` | Takes away what SetMesh gave it. |
| `void WakeAllRigidBodies()` | Wakes it, where it fell asleep at rest. |
| `void PutAllRigidBodiesToSleep()` | Puts it to sleep: it stays where it is until something touches or pushes it. |

{% version range="<0.42.0" %}
| Method | What it does |
|---|---|
| `void AddForce(FVector Force)` | For this tick: call it each tick it pushes. |
{% endversion %}

{% version range=">=0.42.0" %}
## EPurrPlane

`enum EPurrPlane`

The plane a Purr Body is held to, for a 2D game.

| Value | What it means |
|---|---|
| `Project` | As Project Settings > Engine > Physics > Default Degrees of Freedom has it. |
| `None` | Moves and turns every way. |

And: `YZPlane`, `XZPlane`, `XYPlane`
{% endversion %}

## FCapsuleMove

`struct FCapsuleMove`

What Match::MoveCapsule met.

| Property | What it is |
|---|---|
| `bool bFloor` | It ended on ground it can stand on, going down. |
| `bool bCeiling` | Something over it stopped it, going up. |
| `bool bSide` | Something beside it stopped it or turned it, or ground too steep to stand on. |

{% version range=">=0.42.0" %}
| Property | What it is |
|---|---|
| `bool bSimulatingPhysics` | ...and that is a body the physics moves, which a push would move. |
{% endversion %}

{% version range=">=0.37.0" %}
## FActorsToIgnore

`struct FActorsToIgnore`

Who a trace or an overlap of the match's passes by: an Actor, {this, Mate}, a TArray of Actors, or nullptr.
{% endversion %}

## FMatchRewind

`struct FMatchRewind`

The match's collision as a player saw it: FMatchRewind Past; if (Match::Rewind(Past) && Past.LineTrace(Hit, From, To, this)) ... Its traces and overlaps are Match's own. What has a Purr Body with Rewind ticked is where it was, and the rest where it is now.

## FPurrWheelFriction

`struct FPurrWheelFriction`

How hard a tire holds by how much it slides, one way along the ground: it rises to ExtremumValue at ExtremumSlip, falls to AsymptoteValue at AsymptoteSlip, and stays there. As Unity's WheelFrictionCurve.

| Property | What it is |
|---|---|
| `float ExtremumSlip` | How much it slides where it holds hardest. |
| `float ExtremumValue` | How hard it holds there. |
| `float AsymptoteSlip` | How much it slides where it holds no less from there on. |
| `float AsymptoteValue` | How hard it holds from there on. |
| `float Stiffness` | What both values are times: 0 is ice. |

## UPurrWheelComponent

`class UPurrWheelComponent : USceneComponent`

A wheel of a simulated Actor that has a Purr Body, the same on every machine: a spring that holds the body up, and a tire that a motor turns, a brake stops and the ground drags. Put it where the wheel is at rest, with the wheel's mesh attached under it: this component goes up and down on its suspension, steers and rolls, and the mesh with it. The wheel rolls along the Actor's X, and its suspension is along the Actor's Z.

Simulated code drives it: FrontLeft->SetSteerAngle(30); RearLeft->SetDriveTorque(800); Every Get... reads in Tick and an Event Graph too, as the last frame showed the wheel. Its settings are what the match makes it with.

| Property | What it is |
|---|---|
| `float WheelRadius` | From the middle of the wheel to the ground it rolls on. |
| `float WheelMass` | Only what it takes to spin it: the body weighs what the body weighs. |
| `float WheelDampingRate` | How its spin dies down by itself. |
| `bool bWheelEnabled` | Off, it finds no ground and holds nothing up. |
| `float SuspensionMaxRaise` | How far it goes up from where it is. |
| `float SuspensionMaxDrop` | How far it goes down, where it hangs. |
| `float SpringRate` | In newtons a meter: a quarter of a 1500 kg car presses 3,700 N, which takes 35,000 of these 10.5 cm. |
| `float SuspensionDamping` | In newtons for a meter a second. |
| `float SuspensionForceHeight` | How far above the bottom of the wheel the body is pushed by it. Higher, and a car leans less in a turn. |
| `bool bSuspensionExpansionLimited` | It falls away from its body no faster than its spring and its weight take it. |
| `FPurrWheelFriction ForwardFriction` | The way it rolls: how a motor and a brake hold. |
| `FPurrWheelFriction SidewaysFriction` | Across it: how it holds in a turn. |
| `FCollisionResponseContainer WheelTraceCollisionResponses` | It stands on what it blocks, and goes through the rest. |

| Method | What it does |
|---|---|
| `ASimulatedActor* GetOwner() const` | The Actor this is a wheel of. |
| `float GetSteerAngle() const` | In degrees, to the right above 0. |
| `float GetDriveTorque() const` | In newton meters. |
| `float GetBrakeTorque() const` | How hard it's braked, in newton meters. |
| `bool IsGrounded() const` | Whether it stands on something. |
| `float GetForwardSlip() const` | How much it slides the way it rolls: above 0 where it turns faster than the ground goes by. |
| `float GetSidewaysSlip() const` | How much it slides across the way it rolls. |
| `float GetGroundForce() const` | How hard it presses on the ground, in newtons. |
| `FVector GetGroundPoint() const` | Where it stands. |
| `FVector GetGroundNormal() const` | The way the ground faces where it stands. |
| `FVector GetGroundForwardVector() const` | The way it rolls along the ground. |
| `FVector GetGroundRightVector() const` | The way to its right along the ground. |
| `ASimulatedActor* GetGroundActor() const` | The simulated Actor it stands on. Nothing in the air, and on scenery. |
| `float GetRPM() const` | Turns a minute. |
| `float GetWheelAngularVelocity() const` | In radians a second. |
| `float GetSuspensionOffset() const` | How far above where it rests it is, in centimeters: below 0 where it hangs lower. |
| `float GetSprungMass() const` | How much of its body it holds up, in kilograms. |
| `float GetWheelRadius() const` | In centimeters. |
| `float GetWheelMass() const` | In kilograms: what it takes to spin it. |
| `float GetWheelDampingRate() const` | How its spin dies down by itself. |
| `bool IsWheelEnabled() const` | Whether it finds ground and holds its body up. |
| `float GetSuspensionMaxRaise() const` | How far it goes up from where it rests, in centimeters. |
| `float GetSuspensionMaxDrop() const` | How far it goes down from where it rests, in centimeters. |
| `float GetSpringRate() const` | How stiff its spring is, in newtons a meter. |
| `float GetSuspensionDamping() const` | How its spring stops bouncing, in newtons for a meter a second. |
| `float GetSuspensionForceHeight() const` | How far above the bottom of the wheel the body is pushed by it, in centimeters. |
| `bool IsSuspensionExpansionLimited() const` | Whether it falls away from its body no faster than its spring and its weight take it. |
| `FPurrWheelFriction GetForwardFriction() const` | How its tire holds the way it rolls. |
| `FPurrWheelFriction GetSidewaysFriction() const` | How its tire holds across the way it rolls. |
| `FVector GetRestLocation() const` | Where it rests, from its Actor's own place. |
| `bool BlocksChannel(ECollisionChannel Channel) const` | Whether it stands on what is of a channel. |
| `void SetSteerAngle(float Degrees)` | In degrees, to the right above 0. It stays so until the next call, as the torques do. |
| `void SetDriveTorque(float NewtonMeters)` | In newton meters, forward above 0. |
| `void SetBrakeTorque(float NewtonMeters)` | In newton meters, against the way it turns. |
| `void SetWheelAngularVelocity(float RadiansPerSecond)` | In radians a second. |
| `void SetSprungMass(float Kilograms)` | How much of its body it holds up, in kilograms, where that isn't its share of the weight. |
| `void ResetSprungMasses()` | Has all the body's wheels share its weight again, by where they are. |
| `void ConfigureVehicleSubsteps(float SpeedThreshold, int32 StepsBelow, int32 StepsAbove)` | How many small steps a tick takes all the body's wheels in: StepsBelow while it goes slower than SpeedThreshold, in centimeters a second, and StepsAbove above it. More for a stiff spring or a light wheel. |
| `void SetWheelRadius(float Centimeters)` | In centimeters. |
| `void SetWheelMass(float Kilograms)` | In kilograms: what it takes to spin it. |
| `void SetWheelDampingRate(float InRate)` | How its spin dies down by itself. |
| `void SetWheelEnabled(bool bEnabled)` | Off, it finds no ground and holds nothing up. |
| `void SetSuspensionMaxRaise(float Centimeters)` | Where it rests stays where it is. |
| `void SetSuspensionMaxDrop(float Centimeters)` | How far it goes down from where it rests, in centimeters. |
| `void SetSpringRate(float NewtonsPerMeter)` | How stiff its spring is, in newtons a meter. |
| `void SetSuspensionDamping(float InDamping)` | How its spring stops bouncing, in newtons for a meter a second. |
| `void SetSuspensionForceHeight(float Centimeters)` | How far above the bottom of the wheel the body is pushed by it, in centimeters. Higher, and a car leans less in a turn. |
| `void SetSuspensionExpansionLimited(bool bLimited)` | Whether it falls away from its body no faster than its spring and its weight take it. |
| `void SetForwardFriction(const FPurrWheelFriction& Friction)` | How its tire holds the way it rolls: how a motor and a brake hold. |
| `void SetSidewaysFriction(const FPurrWheelFriction& Friction)` | How its tire holds across the way it rolls: how it holds in a turn. |
| `void SetRestLocation(FVector Location)` | Where it rests, from its Actor's own place. |
| `void SetCollisionResponseToChannel(ECollisionChannel Channel, ECollisionResponse NewResponse)` | ECR_Block, and it stands on what is of the channel, or ECR_Ignore. |
| `void SetCollisionResponseToAllChannels(ECollisionResponse NewResponse)` | ECR_Block, and it stands on everything, or ECR_Ignore, and on nothing. |
| `Purr::FWheelState Made() const` | As its settings and its place on its Actor make it. |
