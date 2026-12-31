---
description: "API reference of Cheetah for Unity. The match's 2D physics: bodies, colliders, joints and queries."
---

# 2D physics

To learn how to use this, read [2D physics](../../world/physics-2d/README.md).

## PurrRigidbody2D

`class PurrRigidbody2D : MonoBehaviour`

A 2D body the match's physics moves, the same on every machine. It has the members of Unity's Rigidbody2D. Unity's own physics doesn't move it. Change it in simulated code: plain C# can only read it while a match runs.

| Property | What it is |
|---|---|
| `RigidbodyType2D bodyType` | Whether physics moves it, only your code does, or nothing does. |
| `bool simulated` | Whether it's in the match's physics. False takes it and its colliders out. |
| `float mass` | Its mass in kilograms. |
| `float linearDamping` | How quickly it slows down by itself. 0 is not at all. |
| `float angularDamping` | How quickly its turning slows down by itself. 0 is not at all. |
| `float gravityScale` | How much gravity pulls it. 1 is normal, and 0 is not at all. |
| `RigidbodySleepMode2D sleepMode` | Whether it starts at rest, and whether it can come to rest. |
| `CollisionDetectionMode2D collisionDetectionMode` | How it's kept from passing through things when it's fast. Continuous also stops it at other moving bodies. |
| `RigidbodyConstraints2D constraints` | The axes it can't move along, and whether it can't turn. |
| `bool rewind` | Whether the match keeps where it was, so [`PurrPhysics2D.Rewind`](#purrphysics2d) can check a shot against what the player saw. Needs the `maxRewind` setting. |
| `bool freezeRotation` | Whether it can't turn. |
| `Vector2 position` | Where it is in the world. |
| `float rotation` | How it's turned, in degrees. |
| `Vector2 linearVelocity` | How fast it moves, in units per second. |
| `float linearVelocityX` | How fast it moves along x, in units per second. |
| `float linearVelocityY` | How fast it moves along y, in units per second. |
| `float angularVelocity` | How fast it turns, in degrees per second. |
| `Vector2 centerOfMass` | Its center of mass, in the object's own space. |
| `Vector2 worldCenterOfMass` | Its center of mass in the world. |

| Method | What it does |
|---|---|
| `void AddForce(Vector2 force)`<br>`void AddForce(Vector2 force, ForceMode2D mode = Force)` | Pushes it: with a force over the tick, or an impulse right away. Simulated code only. |
| `void AddForceX(float force, ForceMode2D mode = Force)` | Pushes it along x. Simulated code only. |
| `void AddForceY(float force, ForceMode2D mode = Force)` | Pushes it along y. Simulated code only. |
| `void AddRelativeForce(Vector2 relativeForce)`<br>`void AddRelativeForce(Vector2 relativeForce, ForceMode2D mode = Force)` | Pushes it along its own axes. Simulated code only. |
| `void AddRelativeForceX(float force, ForceMode2D mode = Force)` | Pushes it along its own x. Simulated code only. |
| `void AddRelativeForceY(float force, ForceMode2D mode = Force)` | Pushes it along its own y. Simulated code only. |
| `void AddForceAtPosition(Vector2 force, Vector2 position)`<br>`void AddForceAtPosition(Vector2 force, Vector2 position, ForceMode2D mode)` | Pushes it at a point in the world, which can also make it turn. Simulated code only. |
| `void AddTorque(float torque)`<br>`void AddTorque(float torque, ForceMode2D mode)` | Turns it with a torque, or a turning impulse right away. Simulated code only. |
| `void MovePosition(Vector2 position)` | Moves it to a place over the next tick, pushing what's in the way when it's kinematic. Simulated code only. |
| `void MoveRotation(float angle)`<br>`void MoveRotation(Quaternion rotation)` | Turns it to a rotation over the next tick, in degrees or as a rotation. Simulated code only. |
| `void MovePositionAndRotation(Vector2 position, float angle)`<br>`void MovePositionAndRotation(Vector2 position, Quaternion rotation)` | Moves and turns it over the next tick. Simulated code only. |
| `void SetRotation(float angle)`<br>`void SetRotation(Quaternion rotation)` | Turns it right away, in degrees or as a rotation. Simulated code only. |
| `void Sleep()` | Puts it to rest until something wakes it. Simulated code only. |
| `void WakeUp()` | Wakes it from rest. Simulated code only. |
| `Vector2 GetPoint(Vector2 point)` | A point in the world, given in its own space. |
| `Vector2 GetRelativePoint(Vector2 relativePoint)` | A point in its own space, given in the world. |
| `Vector2 GetVector(Vector2 vector)` | A direction in the world, given in its own space. |
| `Vector2 GetRelativeVector(Vector2 relativeVector)` | A direction in its own space, given in the world. |
| `bool IsSleeping()` | Whether it's at rest, so physics skips it until something wakes it. |
| `bool IsAwake()` | Whether it isn't at rest. |
| `Vector2 GetPointVelocity(Vector2 point)` | How fast the point of it at this place in the world moves, with its turning. Simulated code only: plain C# gets zero. |
| `Vector2 GetRelativePointVelocity(Vector2 relativePoint)` | How fast a point given in its own space moves, with its turning. Simulated code only: plain C# gets zero. |
| `bool IsTouching(Collider2D collider)`<br>`bool IsTouching(Collider2D collider, ContactFilter2D contactFilter)`<br>`bool IsTouching(ContactFilter2D contactFilter)` | Whether it touches a collider, or anything the filter lets through. Simulated code only: plain C# gets false. |
| `bool IsTouchingLayers()`<br>`bool IsTouchingLayers(int layerMask = -1)` | Whether it touches anything on these layers. Simulated code only: plain C# gets false. |
| `int GetContacts(Collider2D[] colliders)`<br>`int GetContacts(List<Collider2D> colliders)`<br>`int GetContacts(ContactFilter2D contactFilter, Collider2D[] colliders)`<br>`int GetContacts(ContactFilter2D contactFilter, List<Collider2D> colliders)`<br>`int GetContacts(ContactFilter2D contactFilter, ContactPoint2D[] contacts)`<br>`int GetContacts(ContactFilter2D contactFilter, List<ContactPoint2D> contacts)`<br>`int GetContacts(ContactPoint2D[] contacts)`<br>`int GetContacts(List<ContactPoint2D> contacts)` | Fills in what it touches, or where, and returns how many. Simulated code only: plain C# gets 0. |
| `bool OverlapPoint(Vector2 point)` | Whether one of its colliders is over a point. Simulated code only: plain C# gets false. |
| `Vector2 ClosestPoint(Vector2 position)` | The point of its colliders nearest to a place. Simulated code only: plain C# gets the place back. |
| `ColliderDistance2D Distance(Collider2D collider)`<br>`ColliderDistance2D Distance(Vector2 thisPosition, float thisAngle, Collider2D collider, Vector2 position, float angle)` | The shortest distance between its colliders and another one. Simulated code only. |
| `int Cast(Vector2 direction, RaycastHit2D[] results)`<br>`int Cast(Vector2 direction, RaycastHit2D[] results, float distance)`<br>`int Cast(Vector2 direction, List<RaycastHit2D> results, float distance = Infinity)`<br>`int Cast(Vector2 direction, ContactFilter2D contactFilter, RaycastHit2D[] results)`<br>`int Cast(Vector2 direction, ContactFilter2D contactFilter, RaycastHit2D[] results, float distance = Infinity)`<br>`int Cast(Vector2 direction, ContactFilter2D contactFilter, List<RaycastHit2D> results, float distance = Infinity)`<br>`int Cast(Vector2 position, float angle, Vector2 direction, List<RaycastHit2D> results, float distance = Infinity)`<br>`int Cast(Vector2 position, float angle, Vector2 direction, ContactFilter2D contactFilter, List<RaycastHit2D> results, float distance = Infinity)` | Fills in what it would hit if it moved this way, and returns how many. Simulated code only: plain C# gets 0. |
| `int Overlap(List<Collider2D> results)`<br>`int Overlap(ContactFilter2D contactFilter, Collider2D[] results)`<br>`int Overlap(ContactFilter2D contactFilter, List<Collider2D> results)`<br>`int Overlap(Vector2 position, float angle, List<Collider2D> results)`<br>`int Overlap(Vector2 position, float angle, ContactFilter2D contactFilter, List<Collider2D> results)` | Fills in the colliders it's over, and returns how many. Simulated code only: plain C# gets 0. |

## PurrPhysics2D

`static class PurrPhysics2D`

Checks 2D shots against where bodies were on the shooter's screen (lag compensation). Tick `rewind` on the bodies that can be hit, and set `maxRewind` in the settings.

| Method | What it does |
|---|---|
| `bool Rewind(out PurrPhysicsScene2D scene)` | The match's 2D collision as the player who owns this object saw it. False if it can't go back that far. Simulated code only. |
| `bool Rewind(ViewTime time, out PurrPhysicsScene2D scene)` | The match's 2D collision at the moment a player's screen showed, like a [`ViewTime`](match.md#viewtime) kept in an input. False if it can't go back that far. Simulated code only. |

## PurrPhysicsScene2D

`struct PurrPhysicsScene2D`

The 2D bodies with `rewind` where they were at an earlier moment, from [`PurrPhysics2D.Rewind`](#purrphysics2d). Its queries are those of Unity's `Physics2D`.

| Method | What it does |
|---|---|
| `RaycastHit2D Raycast(Vector2 origin, Vector2 direction, float distance = Infinity, int layerMask = -5)` | The first thing a ray hits. |
| `RaycastHit2D[] RaycastAll(Vector2 origin, Vector2 direction, float distance = Infinity, int layerMask = -5)` | Everything a ray goes through. |
| `RaycastHit2D Linecast(Vector2 start, Vector2 end, int layerMask = -5)` | The first thing between two points. |
| `RaycastHit2D[] LinecastAll(Vector2 start, Vector2 end, int layerMask = -5)` | Everything between two points. |
| `RaycastHit2D CircleCast(Vector2 origin, float radius, Vector2 direction, float distance = Infinity, int layerMask = -5)` | The first thing a circle moved along a line hits. |
| `RaycastHit2D[] CircleCastAll(Vector2 origin, float radius, Vector2 direction, float distance = Infinity, int layerMask = -5)` | Everything a circle moved along a line hits. |
| `RaycastHit2D BoxCast(Vector2 origin, Vector2 size, float angle, Vector2 direction, float distance = Infinity, int layerMask = -5)` | The first thing a box moved along a line hits. The angle is in degrees. |
| `RaycastHit2D[] BoxCastAll(Vector2 origin, Vector2 size, float angle, Vector2 direction, float distance = Infinity, int layerMask = -5)` | Everything a box moved along a line hits. The angle is in degrees. |
| `RaycastHit2D CapsuleCast(Vector2 origin, Vector2 size, CapsuleDirection2D capsuleDirection, float angle, Vector2 direction, float distance = Infinity, int layerMask = -5)` | The first thing a capsule moved along a line hits. The angle is in degrees. |
| `RaycastHit2D[] CapsuleCastAll(Vector2 origin, Vector2 size, CapsuleDirection2D capsuleDirection, float angle, Vector2 direction, float distance = Infinity, int layerMask = -5)` | Everything a capsule moved along a line hits. The angle is in degrees. |
| `Collider2D OverlapPoint(Vector2 point, int layerMask = -5)` | A collider at a point, or null. |
| `Collider2D[] OverlapPointAll(Vector2 point, int layerMask = -5)` | Every collider at a point. |
| `Collider2D OverlapCircle(Vector2 point, float radius, int layerMask = -5)` | A collider that touches a circle, or null. |
| `Collider2D[] OverlapCircleAll(Vector2 point, float radius, int layerMask = -5)` | Every collider that touches a circle. |
| `Collider2D OverlapBox(Vector2 point, Vector2 size, float angle, int layerMask = -5)` | A collider that touches a box, or null. The angle is in degrees. |
| `Collider2D[] OverlapBoxAll(Vector2 point, Vector2 size, float angle, int layerMask = -5)` | Every collider that touches a box. The angle is in degrees. |
| `Collider2D OverlapArea(Vector2 pointA, Vector2 pointB, int layerMask = -5)` | A collider that touches the rectangle between two corners, or null. |
| `Collider2D[] OverlapAreaAll(Vector2 pointA, Vector2 pointB, int layerMask = -5)` | Every collider that touches the rectangle between two corners. |
| `Collider2D OverlapCapsule(Vector2 point, Vector2 size, CapsuleDirection2D capsuleDirection, float angle, int layerMask = -5)` | A collider that touches a capsule, or null. The angle is in degrees. |
| `Collider2D[] OverlapCapsuleAll(Vector2 point, Vector2 size, CapsuleDirection2D capsuleDirection, float angle, int layerMask = -5)` | Every collider that touches a capsule. The angle is in degrees. |

## PurrJoint2D

`class PurrJoint2D : MonoBehaviour`

What every 2D joint shares. A joint holds a [`PurrRigidbody2D`](#purrrigidbody2d) to another one, or to the world, the same on every machine. It has the members of Unity's joint of the same name. Change it in simulated code.

| Property | What it is |
|---|---|
| `PurrRigidbody2D attachedRigidbody` | The body on this object. |
| `PurrRigidbody2D connectedBody` | The other body it holds this one to. Null is the world. |
| `bool enableCollision` | Whether the two bodies hit each other. |
| `float breakForce` | The force that breaks it. Infinity never does. |
| `float breakTorque` | The torque that breaks it. Infinity never does. |
| `JointBreakAction2D breakAction` | What happens when it breaks: nothing, only your code is told, the joint is turned off, or the joint is destroyed. Set it in the Inspector. |
| `Vector2 reactionForce` | The force it held the bodies with in the last tick. |
| `float reactionTorque` | The torque it held the bodies with in the last tick. |

| Method | What it does |
|---|---|
| `Vector2 GetReactionForce(float timeStep)` | The same as `reactionForce`, which simulated code reads instead. |
| `float GetReactionTorque(float timeStep)` | The same as `reactionTorque`, which simulated code reads instead. |

## PurrAnchoredJoint2D

`class PurrAnchoredJoint2D : PurrJoint2D`

What the 2D joints that hold a point of each body share. Every joint here does.

It has everything [`PurrJoint2D`](#purrjoint2d) has, and:

| Property | What it is |
|---|---|
| `Vector2 anchor` | Where it holds this body, in the object's own space. Set it in the Inspector. |
| `Vector2 connectedAnchor` | Where it holds the other body, in that object's own space. A place in the world if there's no other body. Set it in the Inspector. |
| `bool autoConfigureConnectedAnchor` | Whether `connectedAnchor` follows from where the two bodies start. Set it in the Inspector. |

## PurrDistanceJoint2D

`class PurrDistanceJoint2D : PurrAnchoredJoint2D`

Keeps two bodies a distance apart, like a rod or a rope.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `bool autoConfigureDistance` | Whether `distance` follows from where the two bodies start. Set it in the Inspector. |
| `float distance` | How far apart the bodies are kept. |
| `bool maxDistanceOnly` | Whether the bodies can also come closer, like on a rope. |

## PurrFixedJoint2D

`class PurrFixedJoint2D : PurrAnchoredJoint2D`

Holds two bodies together as if they were one. With a `frequency`, they can turn against each other a little.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `float dampingRatio` | How quickly its turning stops bouncing. 0 bounces longest, and 1 not at all. |
| `float frequency` | How stiff its turning is, in bounces per second. 0 doesn't give at all. |
| `float referenceAngle` | The angle between the two bodies that it keeps, in degrees. |

## PurrFrictionJoint2D

`class PurrFrictionJoint2D : PurrAnchoredJoint2D`

Slows two bodies down against each other until they move together.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `float maxForce` | The most force it slows their moving with. |
| `float maxTorque` | The most torque it slows their turning with. |

## PurrHingeJoint2D

`class PurrHingeJoint2D : PurrAnchoredJoint2D`

Lets a body turn around a point, like a door or a wheel.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `bool useConnectedAnchor` | Whether it holds the other body at `connectedAnchor`. Set it in the Inspector. |
| `bool useMotor` | Whether the motor turns it. |
| `JointMotor2D motor` | The motor that turns it: the speed to reach, in degrees per second, and the most torque to do it with. |
| `bool useLimits` | Whether it only turns between its limits. |
| `JointAngleLimits2D limits` | The least and the most it can turn, in degrees. |
| `JointLimitState2D limitState` | Not used here: always `Inactive`. Compare `jointAngle` with `limits`. |
| `float referenceAngle` | The angle between the two bodies that counts as 0, in degrees. |
| `float jointAngle` | How far it's turned, in degrees. |
| `float jointSpeed` | How fast it turns, in degrees per second. |

| Method | What it does |
|---|---|
| `float GetMotorTorque(float timeStep)` | Not used here: always 0. Read `reactionTorque`. |

## PurrSliderJoint2D

`class PurrSliderJoint2D : PurrAnchoredJoint2D`

Lets a body slide along a line, like a lift.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `bool autoConfigureAngle` | Whether `angle` follows from where the two bodies start. Set it in the Inspector. |
| `float angle` | The line's angle, in degrees. Set it in the Inspector. |
| `bool useMotor` | Whether the motor moves it. |
| `JointMotor2D motor` | The motor that moves it: the speed to reach, in units per second, and the most force to do it with. |
| `bool useLimits` | Whether it only slides between its limits. |
| `JointTranslationLimits2D limits` | The least and the most it can slide. |
| `JointLimitState2D limitState` | Not used here: always `Inactive`. Compare `jointTranslation` with `limits`. |
| `float referenceAngle` | The angle between the two bodies that it keeps, in degrees. |
| `float jointTranslation` | How far it has slid. Below 0 when the body moved along the line, and above 0 when it moved back. |
| `float jointSpeed` | How fast it slides, in units per second. |

| Method | What it does |
|---|---|
| `float GetMotorForce(float timeStep)` | Not used here: always 0. Read `reactionForce`. |

## PurrSpringJoint2D

`class PurrSpringJoint2D : PurrAnchoredJoint2D`

Keeps two bodies a distance apart with a spring.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `bool autoConfigureDistance` | Whether `distance` follows from where the two bodies start. Set it in the Inspector. |
| `float distance` | How far apart the spring keeps the bodies. |
| `float dampingRatio` | How quickly the spring stops bouncing. 0 bounces longest, and 1 not at all. |
| `float frequency` | How stiff the spring is, in bounces per second. 0 doesn't give at all. |

## PurrWheelJoint2D

`class PurrWheelJoint2D : PurrAnchoredJoint2D`

Holds a wheel, the connected body, on this body's suspension. The wheel turns, and moves up and down.

It has everything [`PurrAnchoredJoint2D`](#purranchoredjoint2d) has, and:

| Property | What it is |
|---|---|
| `JointSuspension2D suspension` | The suspension: how stiff it is, how quickly it stops bouncing, and the angle it moves along. |
| `bool useMotor` | Whether the motor turns it. |
| `JointMotor2D motor` | The motor that turns it: the speed to reach, in degrees per second, and the most torque to do it with. |
| `float jointTranslation` | How far the suspension has moved. |
| `float jointLinearSpeed` | How fast the suspension moves, in units per second. |
| `float jointSpeed` | How fast the wheel turns, in degrees per second. |
| `float jointAngle` | How far the wheel has turned, in degrees. |

| Method | What it does |
|---|---|
| `float GetMotorTorque(float timeStep)` | Not used here: always 0. Read `reactionTorque`. |
