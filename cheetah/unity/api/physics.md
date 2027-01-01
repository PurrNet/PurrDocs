---
description: "API reference of Cheetah for Unity. The match's 3D physics: bodies, colliders, joints, cars and queries."
---

# 3D physics

To learn how to use this, read [Physics](../../world/physics/README.md).

## PurrRigidbody

`class PurrRigidbody : MonoBehaviour`

A body the match's physics moves, the same on every machine. It has the members of Unity's Rigidbody. Unity's own physics doesn't move it. Change it in simulated code: plain C# can only read it while a match runs.

| Property | What it is |
|---|---|
| `Vector3 linearVelocity` | How fast it moves, in units per second. |
| `Vector3 angularVelocity` | How fast it turns around each axis, in radians per second. |
| `Vector3 position` | Where it is in the world. |
| `Quaternion rotation` | How it's turned in the world. |
| `bool isKinematic` | Whether only your code moves it. Forces, gravity and collisions then don't. |
| `bool useGravity` | Whether gravity pulls it. |
| `float linearDamping` | How quickly it slows down by itself. 0 is not at all. |
| `float angularDamping` | How quickly its turning slows down by itself. 0 is not at all. |
| `float mass` | Its mass in kilograms. |
| `bool automaticCenterOfMass` | Whether its colliders decide its center of mass. |
| `Vector3 centerOfMass` | Its center of mass, in the object's own space. Setting it turns `automaticCenterOfMass` off. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `float maxAngularVelocity` | The fastest it spins, in radians per second: its own, where simulated code set one, or else the project's. As Unity's, it isn't in the Inspector. |
{% endversion %}

| Property | What it is |
|---|---|
| `Vector3 worldCenterOfMass` | Its center of mass in the world. |
| `CollisionDetectionMode collisionDetectionMode` | How it's kept from passing through things when it's fast. Continuous Dynamic also stops it at other moving bodies. |
| `RigidbodyConstraints constraints` | The axes it can't move along or turn around. |
| `bool rewind` | Whether the match keeps where it was, so [`PurrPhysics.Rewind`](#purrphysics) can check a shot against what the player saw. Needs the `maxRewind` setting. |
| `bool freezeRotation` | Whether it can't turn at all. |

| Method | What it does |
|---|---|
| `bool IsSleeping()` | Whether it's at rest, so physics skips it until something wakes it. |
| `void ResetCenterOfMass()` | Lets its colliders decide its center of mass again. |
| `void AddForce(Vector3 force)`<br>`void AddForce(Vector3 force, ForceMode mode)`<br>`void AddForce(float x, float y, float z)`<br>`void AddForce(float x, float y, float z, ForceMode mode)` | Pushes it. `ForceMode` says how: a force over the tick, or a change right away, with its mass or without. Simulated code only. |
| `void AddRelativeForce(Vector3 force)`<br>`void AddRelativeForce(Vector3 force, ForceMode mode)`<br>`void AddRelativeForce(float x, float y, float z)`<br>`void AddRelativeForce(float x, float y, float z, ForceMode mode)` | Pushes it along its own axes. Simulated code only. |
| `void AddTorque(Vector3 torque)`<br>`void AddTorque(Vector3 torque, ForceMode mode)`<br>`void AddTorque(float x, float y, float z)`<br>`void AddTorque(float x, float y, float z, ForceMode mode)` | Turns it with a torque around the world's axes. Simulated code only. |
| `void AddRelativeTorque(Vector3 torque)`<br>`void AddRelativeTorque(Vector3 torque, ForceMode mode)`<br>`void AddRelativeTorque(float x, float y, float z)`<br>`void AddRelativeTorque(float x, float y, float z, ForceMode mode)` | Turns it with a torque around its own axes. Simulated code only. |
| `void AddForceAtPosition(Vector3 force, Vector3 position)`<br>`void AddForceAtPosition(Vector3 force, Vector3 position, ForceMode mode)` | Pushes it at a point in the world, which can also make it turn. Simulated code only. |
| `void AddExplosionForce(float explosionForce, Vector3 explosionPosition, float explosionRadius)`<br>`void AddExplosionForce(float explosionForce, Vector3 explosionPosition, float explosionRadius, float upwardsModifier)`<br>`void AddExplosionForce(float explosionForce, Vector3 explosionPosition, float explosionRadius, float upwardsModifier, ForceMode mode)` | Pushes it away from an explosion, less the farther it is. 0 for the radius is the same push at any distance. Simulated code only. |
| `void MovePosition(Vector3 position)` | Moves it to a place over the next tick, pushing what's in the way when it's kinematic. Simulated code only. |
| `void MoveRotation(Quaternion rotation)` | Turns it to a rotation over the next tick. Simulated code only. |
| `void Move(Vector3 position, Quaternion rotation)` | Moves and turns it over the next tick. Simulated code only. |
| `void Sleep()` | Puts it to rest until something wakes it. Simulated code only. |
| `void WakeUp()` | Wakes it from rest. Simulated code only. |
| `Vector3 GetPointVelocity(Vector3 worldPoint)` | How fast the point of it at this place in the world moves, with its turning. |
| `Vector3 GetRelativePointVelocity(Vector3 relativePoint)` | How fast a point given in its own space moves, with its turning. |
| `Vector3 ClosestPointOnBounds(Vector3 position)` | The point of its colliders' bounds nearest to a place in the world. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `bool SweepTest(Vector3 direction, out RaycastHit hitInfo)`<br>`bool SweepTest(Vector3 direction, out RaycastHit hitInfo, float maxDistance)`<br>`bool SweepTest(Vector3 direction, out RaycastHit hitInfo, float maxDistance, QueryTriggerInteraction queryTriggerInteraction)` | Whether it would hit something if it moved this way. Simulated code only: plain C# always gets false. |
| `RaycastHit[] SweepTestAll(Vector3 direction)`<br>`RaycastHit[] SweepTestAll(Vector3 direction, float maxDistance)`<br>`RaycastHit[] SweepTestAll(Vector3 direction, float maxDistance, QueryTriggerInteraction queryTriggerInteraction)` | Everything it would hit if it moved this way. Simulated code only: plain C# gets an empty array. |
{% endversion %}

## PurrCharacterController

`class PurrCharacterController : MonoBehaviour`

A character that walks, climbs steps and slides along walls, the same on every machine. It has the members of Unity's CharacterController. Move it in simulated code: plain C# can only read it while a match runs.

| Property | What it is |
|---|---|
| `bool enabled` | Whether it can move and be hit. |
| `float slopeLimit` | The steepest slope it can walk up, in degrees. |
| `float stepOffset` | The highest step it walks up without a jump. |
| `float skinWidth` | How far it keeps from what it touches, so it doesn't get stuck. |
| `float minMoveDistance` | The shortest move it makes. A shorter one is left out. |
| `Vector3 center` | The middle of its capsule, in the object's own space. |
| `float radius` | Its capsule's radius. |
| `float height` | Its capsule's height, with the round ends. |
| `bool detectCollisions` | Whether other bodies and queries can hit it. |
| `bool rewind` | Whether the match keeps where it was, so [`PurrPhysics.Rewind`](#purrphysics) can check a shot against what the player saw. Needs the `maxRewind` setting. |
| `Vector3 velocity` | How fast its last move went, in units per second, after walls and steps. |
| `bool isGrounded` | Whether its last move ended on the ground. |
| `CollisionFlags collisionFlags` | Which sides its last move touched something with. |

| Method | What it does |
|---|---|
| `CollisionFlags Move(Vector3 motion)` | Moves it by this much, around what's in the way. It has no gravity of its own. Returns the sides it touched. Simulated code only. |
| `bool SimpleMove(Vector3 speed)` | Moves it at this speed, in units per second, with gravity. Call it once a tick. Returns whether it's on the ground. Simulated code only. |

## PurrPhysics

`static class PurrPhysics`

Checks shots against where bodies were on the shooter's screen (lag compensation). Tick `rewind` on the bodies that can be hit, and set `maxRewind` in the settings.

| Method | What it does |
|---|---|
| `bool Rewind(out PurrPhysicsScene scene)` | The match's collision as the player who owns this object saw it. False if it can't go back that far. Simulated code only. |
| `bool Rewind(ViewTime time, out PurrPhysicsScene scene)` | The match's collision at the moment a player's screen showed, like a [`ViewTime`](match.md#viewtime) kept in an input. False if it can't go back that far. Simulated code only. |

## PurrPhysicsScene

`struct PurrPhysicsScene`

The bodies with `rewind` where they were at an earlier moment, from [`PurrPhysics.Rewind`](#purrphysics). Its queries are those of Unity's `Physics`.

| Method | What it does |
|---|---|
| `bool Raycast(Vector3 origin, Vector3 direction, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool Raycast(Vector3 origin, Vector3 direction, out RaycastHit hitInfo, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool Raycast(Ray ray, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool Raycast(Ray ray, out RaycastHit hitInfo, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether a ray hits something, and what it hits first. |
| `RaycastHit[] RaycastAll(Vector3 origin, Vector3 direction, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`RaycastHit[] RaycastAll(Ray ray, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Everything a ray goes through. |
| `bool Linecast(Vector3 start, Vector3 end, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool Linecast(Vector3 start, Vector3 end, out RaycastHit hitInfo, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether something is between two points, and what comes first. |
| `bool SphereCast(Vector3 origin, float radius, Vector3 direction, out RaycastHit hitInfo, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool SphereCast(Ray ray, float radius, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool SphereCast(Ray ray, float radius, out RaycastHit hitInfo, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether a sphere moved along a line hits something, and what it hits first. |
| `RaycastHit[] SphereCastAll(Vector3 origin, float radius, Vector3 direction, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`RaycastHit[] SphereCastAll(Ray ray, float radius, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Everything a sphere moved along a line hits. |
| `bool BoxCast(Vector3 center, Vector3 halfExtents, Vector3 direction)`<br>`bool BoxCast(Vector3 center, Vector3 halfExtents, Vector3 direction, Quaternion orientation, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool BoxCast(Vector3 center, Vector3 halfExtents, Vector3 direction, out RaycastHit hitInfo)`<br>`bool BoxCast(Vector3 center, Vector3 halfExtents, Vector3 direction, out RaycastHit hitInfo, Quaternion orientation, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether a box moved along a line hits something, and what it hits first. |
| `RaycastHit[] BoxCastAll(Vector3 center, Vector3 halfExtents, Vector3 direction)`<br>`RaycastHit[] BoxCastAll(Vector3 center, Vector3 halfExtents, Vector3 direction, Quaternion orientation, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Everything a box moved along a line hits. |
| `bool CapsuleCast(Vector3 point1, Vector3 point2, float radius, Vector3 direction, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)`<br>`bool CapsuleCast(Vector3 point1, Vector3 point2, float radius, Vector3 direction, out RaycastHit hitInfo, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether a capsule moved along a line hits something, and what it hits first. |
| `RaycastHit[] CapsuleCastAll(Vector3 point1, Vector3 point2, float radius, Vector3 direction, float maxDistance = Infinity, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Everything a capsule moved along a line hits. |
| `Collider[] OverlapSphere(Vector3 position, float radius, int layerMask = -1, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Every collider that touches a sphere. |
| `bool CheckSphere(Vector3 position, float radius, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether any collider touches a sphere. |
| `Collider[] OverlapBox(Vector3 center, Vector3 halfExtents)`<br>`Collider[] OverlapBox(Vector3 center, Vector3 halfExtents, Quaternion orientation, int layerMask = -1, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Every collider that touches a box. Give it half the box's size. |
| `bool CheckBox(Vector3 center, Vector3 halfExtents)`<br>`bool CheckBox(Vector3 center, Vector3 halfExtents, Quaternion orientation, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether any collider touches a box. Give it half the box's size. |
| `Collider[] OverlapCapsule(Vector3 point0, Vector3 point1, float radius, int layerMask = -1, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Every collider that touches a capsule. The two points are the middles of its round ends. |
| `bool CheckCapsule(Vector3 start, Vector3 end, float radius, int layerMask = -5, QueryTriggerInteraction queryTriggerInteraction = UseGlobal)` | Whether any collider touches a capsule. The two points are the middles of its round ends. |

{% version range=">=0.52.0" %}
## PurrCar

`class PurrCar : MonoBehaviour`

Drives a car by its pedals. Put it on the PurrRigidbody that has the PurrWheelColliders under it.

| Property | What it is |
|---|---|
| `float throttle` | How far the gas is pressed: 1 is full speed ahead, below zero drives backward. Against its way, it brakes first. |
| `float steer` | How far the wheel is turned: 1 is all the way right, -1 all the way left. |
| `float brake` | How far the brakes are pressed, 0 to 1. |
| `bool handbrake` | Whether the handbrake is pulled. It locks the rear wheels, so the car slides. |
| `float speed` | How fast it drives forward, in meters per second. Below zero it drives backward. |
| `CarDrive drive` | Which wheels the throttle drives. |
| `float topSpeed` | The fastest it drives forward, in meters per second. |
| `float reverseSpeed` | The fastest it drives backward, in meters per second. |
| `float acceleration` | How fast it gains speed at full throttle, in meters per second each second. |
| `float brakeForce` | How fast it loses speed at full brakes, in meters per second each second. |
| `float steerAngle` | How far the front wheels turn when it stands still, in degrees. |
| `float steerAngleAtTopSpeed` | How far the front wheels turn at top speed, in degrees. |
| `float steerSpeed` | How fast the front wheels turn, in degrees per second. |
| `float antiRoll` | How much the car resists leaning in a turn. 0 is springs alone. |
| `float downforce` | How hard the air presses it down at top speed. 1 is its own weight. |
{% endversion %}

{% version range=">=0.52.0" %}
## CarDrive

`enum CarDrive`

Which wheels a [`PurrCar`](#purrcar)'s throttle drives.

| Value | What it means |
|---|---|
| `Rear` | The rear wheels. |
| `Front` | The front wheels. |
| `All` | All the wheels. |
{% endversion %}

## PurrWheelCollider

`class PurrWheelCollider : MonoBehaviour`

A wheel of the [`PurrRigidbody`](#purrrigidbody) on this object or above it, the same on every machine. It has the members of Unity's WheelCollider. Drive it in simulated code: plain C# can only read it while a match runs.

| Property | What it is |
|---|---|
| `Transform wheelMesh` | The object this machine moves as the wheel is, each frame: to where `PurrWheelCollider.GetWorldPose` says, on its suspension, steered and turning. How it was turned on the car is kept. |
| `PurrRigidbody attachedRigidbody` | The body it's a wheel of. |
| `bool enabled` | Whether it holds the body up and drives it. |
| `float mass` | Its mass in kilograms. |
| `float radius` | Its radius. |
| `float wheelDampingRate` | How quickly its turning slows down by itself. |
| `float suspensionDistance` | How far its suspension can move, from pushed all the way in to hanging free. |
| `float forceAppPointDistance` | How far above the wheel's lowest point its forces push the body. Higher makes a car lean less. |
| `Vector3 center` | The middle of the wheel, in the object's own space. |
| `JointSpring suspensionSpring` | Its suspension's spring and damper, and where it rests: 0 is hanging free, and 1 is pushed all the way in. |
| `WheelFrictionCurve forwardFriction` | How it grips when it speeds up or brakes. |
| `WheelFrictionCurve sidewaysFriction` | How it grips in a turn. |
| `LayerMask excludeLayers` | The layers it doesn't touch. |
| `float motorTorque` | The torque that turns it, in newton meters. Below 0 drives backward. |
| `float brakeTorque` | The torque that brakes it, in newton meters. |
| `float steerAngle` | How far it's steered, in degrees. |
| `bool suspensionExpansionLimited` | Whether its suspension pushes out only as fast as its spring can move it. |
| `float rotationSpeed` | How fast it turns, in degrees per second. |
| `float rpm` | How fast it turns, in turns per minute. |
| `float sprungMass` | How much of the body's mass it holds up, in kilograms. |
| `bool isGrounded` | Whether it touches the ground. |

| Method | What it does |
|---|---|
| `void ConfigureVehicleSubsteps(float speedThreshold, int stepsBelowThreshold, int stepsAboveThreshold)` | How many steps the body's wheels take in a tick, below a speed and above it. More is steadier and costs more. Simulated code only. |
| `void ResetSprungMasses()` | Shares the body's mass between its wheels again, after you set `sprungMass` yourself. Simulated code only. |
| `bool GetGroundHit(out WheelHit hit)` | What the wheel stands on, as the match's last step left it. False in the air. |
| `void GetWorldPose(out Vector3 pos, out Quaternion quat)` | Where the wheel is and how it's turned, on its body as this frame shows it: for a wheel mesh moved by hand in a \[View\]. |

## PurrJoint

`class PurrJoint : MonoBehaviour`

What every 3D joint shares. A joint holds a [`PurrRigidbody`](#purrrigidbody) to another one, or to the world, the same on every machine. It has the members of Unity's joint of the same name. Change it in simulated code.

| Property | What it is |
|---|---|
| `PurrRigidbody connectedBody` | The other body it holds this one to. Null is the world. |
| `Vector3 anchor` | Where it holds this body, in the object's own space. |
| `Vector3 axis` | The axis it turns or moves around, in the object's own space. |
| `bool autoConfigureConnectedAnchor` | Whether `connectedAnchor` follows from where the two bodies start. |
| `Vector3 connectedAnchor` | Where it holds the other body, in that object's own space. A place in the world if there's no other body. |
| `float breakForce` | The force that breaks it. Infinity never does. |
| `float breakTorque` | The torque that breaks it. Infinity never does. |
| `bool enableCollision` | Whether the two bodies hit each other. |
| `Vector3 currentForce` | The force it held the bodies with in the last tick. |
| `Vector3 currentTorque` | The torque it held the bodies with in the last tick. |

## PurrCharacterJoint

`class PurrCharacterJoint : PurrJoint`

Lets a body swing and twist around a point, like a shoulder. Ragdolls use it.

It has everything [`PurrJoint`](#purrjoint) has, and:

| Property | What it is |
|---|---|
| `Vector3 swingAxis` | The axis it swings around, in the object's own space. |
| `SoftJointLimit lowTwistLimit` | The least it can twist around `axis`, in degrees. |
| `SoftJointLimit highTwistLimit` | The most it can twist around `axis`, in degrees. |
| `SoftJointLimit swing1Limit` | How far it can swing any way, in degrees. No more than 90. |
| `SoftJointLimit swing2Limit` | The same limit as `swing1Limit`: the one you set last counts for both. |

## PurrConfigurableJoint

`class PurrConfigurableJoint : PurrJoint`

A joint you set up in the Inspector: which ways the body can move and turn, how far, and what drives it. Simulated code changes its drives and their targets. The rest is set in the Inspector.

It has everything [`PurrJoint`](#purrjoint) has, and:

| Property | What it is |
|---|---|
| `Vector3 targetPosition` | Where its drives move the body to, from where it started. Like in Unity, the body goes the other way from it. |
| `Vector3 targetVelocity` | How fast its drives move the body. |
| `Quaternion targetRotation` | The rotation its drives turn the body to. |
| `Vector3 targetAngularVelocity` | How fast its drives turn the body. |
| `RotationDriveMode rotationDriveMode` | Whether `slerpDrive` turns the body, or `angularXDrive` and `angularYZDrive` do. |
| `JointDrive xDrive` | What moves the body along its x. |
| `JointDrive yDrive` | What moves the body along its y. |
| `JointDrive zDrive` | What moves the body along its z. |
| `JointDrive angularXDrive` | What turns the body around its x. |
| `JointDrive angularYZDrive` | What turns the body around its y and z. |
| `JointDrive slerpDrive` | What turns the body around all its axes together. |
| `Vector3 secondaryAxis` | The joint's y axis. `axis` is its x. |
| `ConfigurableJointMotion xMotion` | Whether the body can move along x: freely, up to `linearLimit`, or not at all. |
| `ConfigurableJointMotion yMotion` | Whether the body can move along y: freely, up to `linearLimit`, or not at all. |
| `ConfigurableJointMotion zMotion` | Whether the body can move along z: freely, up to `linearLimit`, or not at all. |
| `ConfigurableJointMotion angularXMotion` | Whether the body can turn around x: freely, between its two limits, or not at all. |
| `ConfigurableJointMotion angularYMotion` | Whether the body can turn around y: freely, up to `angularYLimit`, or not at all. |
| `ConfigurableJointMotion angularZMotion` | Whether the body can turn around z: freely, up to `angularZLimit`, or not at all. |
| `SoftJointLimitSpring linearLimitSpring` | Not used here: the limit is always a hard stop. |
| `SoftJointLimit linearLimit` | How far the body can move from the joint's middle. |
| `SoftJointLimitSpring angularXLimitSpring` | Not used here: the limits are always hard stops. |
| `SoftJointLimit lowAngularXLimit` | The least the body can turn around x, in degrees. |
| `SoftJointLimit highAngularXLimit` | The most the body can turn around x, in degrees. |
| `SoftJointLimitSpring angularYZLimitSpring` | Not used here: the limits are always hard stops. |
| `SoftJointLimit angularYLimit` | How far the body can turn around y to either side, in degrees. |
| `SoftJointLimit angularZLimit` | How far the body can turn around z to either side, in degrees. |
| `JointProjectionMode projectionMode` | Not used here. |
| `float projectionDistance` | Not used here. |
| `float projectionAngle` | Not used here. |
| `bool configuredInWorldSpace` | Not used here: the targets are always in the joint's own axes. |
| `bool swapBodies` | Whether its targets move the body the other way round. |

## PurrFixedJoint

`class PurrFixedJoint : PurrJoint`

Holds two bodies together as if they were one.

It has everything [`PurrJoint`](#purrjoint) has.

## PurrHingeJoint

`class PurrHingeJoint : PurrJoint`

Lets a body turn around one axis, like a door.

It has everything [`PurrJoint`](#purrjoint) has, and:

| Property | What it is |
|---|---|
| `bool useSpring` | Whether the spring turns it. |
| `JointSpring spring` | The spring that turns it to an angle, in degrees. |
| `bool useMotor` | Whether the motor turns it. |
| `JointMotor motor` | The motor that turns it: the speed to reach, in degrees per second, and the most force to do it with. |
| `bool useLimits` | Whether it only turns between its limits. |
| `JointLimits limits` | The least and the most it can turn, in degrees. No more than 178 either way. |
| `bool useAcceleration` | Whether the spring turns a heavy body as fast as a light one. |
| `float angle` | How far it's turned from where it started, in degrees. |
| `float velocity` | How fast it turns, in degrees per second. |

## PurrSpringJoint

`class PurrSpringJoint : PurrJoint`

Pulls two bodies together like a spring when they're too far apart.

It has everything [`PurrJoint`](#purrjoint) has, and:

| Property | What it is |
|---|---|
| `float spring` | How strong the spring is. |
| `float damper` | How quickly the spring stops bouncing. |
| `float minDistance` | Not used here: the spring never pushes the bodies apart. |
| `float maxDistance` | The spring pulls when the bodies are farther apart than this. |
| `float tolerance` | How much farther than `maxDistance` they may be before it pulls. |

## PurrMeshCollider

`class PurrMeshCollider : MonoBehaviour`

A collider for a mesh made in simulated code, like ground built from the match's seed.

| Method | What it does |
|---|---|
| `void Set(Geometry.Mesh mesh)` | Collides as this mesh from now on. Simulated code only. |
| `void Set(List<Vector3> vertices, List<int> indices)` | Collides as these triangles from now on: three indices into `vertices` each. Simulated code only. |
| `void Clear()` | Removes the mesh, so nothing collides with it. Simulated code only. |

## PhysicsMirror

`enum PhysicsMirror`

What Unity's own physics sees of the match's objects.

| Value | What it means |
|---|---|
| `Off` | Nothing the match moves: those colliders are turned off, and cost Unity's physics nothing. A collider without a body is scenery and stays on, so Unity's own bodies land on it. |
| `WhenAsked` | Every collider, updated when you run a query or Unity's physics steps. |
| `EveryFrame` | Every collider, updated every frame in which one moved. This costs the most. |

## UnityOnlyPhysics

`class UnityOnlyPhysics : MonoBehaviour`

Keeps this object's colliders, and those under it, in Unity's own physics, so nothing in the match touches them. For a trigger that only this machine's scripts hear, for example.
