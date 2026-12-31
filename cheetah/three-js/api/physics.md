---
description: "API reference of Cheetah for the web. The match's 3D physics: bodies, colliders, joints, cars and queries."
---

# 3D physics

To learn how to use this, read [Physics](../../world/physics/README.md).

## Physics3D

`namespace Physics3D`

3D deterministic physics (Box3D).

| Property | What it is |
|---|---|
| `gravity: Vec3` | World gravity in meters/second² (default `(0, -10, 0)`). Read or write in simulated code. |
| `substeps: i32` | Solver substeps per tick (default `4`). Read or write in simulated code. |
| `hitSpeed: f32` | Minimum closing speed (m/s) that emits [`Physics3D.Hit`](#physics3dhit) (default `1`). Read or write in simulated code. |
| `bounceSpeed: f32` | Minimum closing speed (m/s) for restitution bounce (default `1`). Read or write in simulated code. |
| `sleeping: boolean` | Whether resting bodies fall asleep (default `true`). Read or write in simulated code. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `maxAngularVelocity: f32` | The fastest a body with no `maxAngularVelocity` of its own spins, in radians/second. Below 0 for no limit (default `-1`). Read or write in simulated code. |
{% endversion %}

| Method | What it does |
|---|---|
| `raycast(from: Vec3, to: Vec3, options?: QueryOptions): RayHit \| null` | Casts a 3D ray from `from` to `to`, returning the first hit or `null`. Only in simulated code. |
| `raycastAll(from: Vec3, to: Vec3, options?: QueryOptions): RayHit[]` | Casts a 3D ray from `from` to `to`, returning all hits nearest-first. Only in simulated code. |
| `cast(shape: CastShape, from: Vec3, to: Vec3, options?: CastOptions): RayHit \| null` | Sweeps a 3D shape from `from` to `to`, returning the first hit or `null`. Only in simulated code. |
| `castAll(shape: CastShape, from: Vec3, to: Vec3, options?: CastOptions): RayHit[]` | Sweeps a 3D shape from `from` to `to`, returning all hits nearest-first. Only in simulated code. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `sweep(body: EntityTarget, way: Vec3, options?: SweepOptions): RayHit \| null` | What a body would hit if it moved along `way`, without moving it: the first hit or `null`. Every collider of the body is swept and hits what it collides with. What the body overlaps or touches at the start is skipped. Only in simulated code. |
| `sweepAll(body: EntityTarget, way: Vec3, options?: SweepOptions): RayHit[]` | What a body would hit if it moved along `way`, without moving it: all hits, nearest-first, one for each of the body's colliders that hits. Only in simulated code. |
{% endversion %}

| Method | What it does |
|---|---|
| `overlap(shape: CastShape, at: Vec3, options?: OverlapOptions): Simulated[]` | Returns every entity whose body overlaps `shape` at `at`. Only in simulated code. |
| `inside(sensor: EntityTarget): Simulated[]` | Returns every entity currently inside `sensor`'s sensor shapes. Only in simulated code. |
| `distanceJoint(a: EntityTarget, b: EntityTarget, options?: DistanceJointOptions): EntityHandle` | Spawns a 3D distance joint between bodies `a` and `b`. Only in simulated code. |
| `hingeJoint(a: EntityTarget, b: EntityTarget, options?: HingeJointOptions): EntityHandle` | Spawns a 3D hinge joint between bodies `a` and `b`. Only in simulated code. |
| `sliderJoint(a: EntityTarget, b: EntityTarget, options?: SliderJointOptions): EntityHandle` | Spawns a 3D slider joint between bodies `a` and `b`. Only in simulated code. |
| `ballJoint(a: EntityTarget, b: EntityTarget, options?: BallJointOptions): EntityHandle` | Spawns a 3D ball-and-socket joint between bodies `a` and `b`. Only in simulated code. |
| `fixedJoint(a: EntityTarget, b: EntityTarget, options?: FixedJointOptions): EntityHandle` | Spawns a 3D fixed joint between bodies `a` and `b`. Only in simulated code. |
| `wheelJoint(a: EntityTarget, b: EntityTarget, options?: WheelJointOptions): EntityHandle` | Spawns a 3D wheel joint between bodies `a` and `b`. Only in simulated code. |
| `ignoreCollision(a: EntityTarget, b: EntityTarget, options?: IgnoreCollisionOptions): EntityHandle` | Disables collision between bodies `a` and `b`. Only in simulated code. |

### Physics3D.BallJointOptions

`interface Physics3D.BallJointOptions extends JointOptions`

What `ballJoint` takes.

| Property | What it is |
|---|---|
| `hertz?: f32` | How stiff the spring is, in hertz (default `0`). Turns the spring on unless `enableSpring` is `false`. |
| `dampingRatio?: f32` | How quickly the spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `targetRotation?: Quat` | The rotation the spring turns `b` to, seen from `a` (default [`Quat.identity`](math.md#quat)). |
| `coneAngle?: f32` | How far `b` may lean away from the joint's z, in radians, with `enableConeLimit` (default `0`). |
| `lowerTwistAngle?: f32` | How far `b` may twist around the joint's z one way, in radians and below 0, with `enableTwistLimit` (default `0`). |
| `upperTwistAngle?: f32` | How far `b` may twist around the joint's z the other way, in radians, with `enableTwistLimit` (default `0`). |
| `maxMotorTorque?: f32` | The most the motor turns with, in newton meters (default `0`). |
| `motorVelocity?: Vec3` | How fast the motor turns `b` against `a` around each axis of the world, in radians/second (default [`Vec3.zero`](math.md#vec3)). |
| `enableSpring?: boolean` | Turns the spring on. Default: `true` when `hertz` is set. |
| `enableConeLimit?: boolean` | Turns the limit on leaning on (default `false`). |
| `enableTwistLimit?: boolean` | Turns the limits on twisting on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

### Physics3D.Body

`class Physics3D.Body`

A 3D rigid body (`Box3D.Body`).

| Property | What it is |
|---|---|
| `type: BodyType` | `"dynamic"` is moved by physics, `"kinematic"` only by code, and `"static"` never moves. |
| `position: Vec3` | Where it is in the world. |
| `rotation: Quat` | How it is turned in the world. |
| `velocity: Vec3` | How fast it moves, in meters/second. |
| `angularVelocity: Vec3` | How fast it turns around each axis, in radians/second. |
| `impulse: Vec3` | A push given once, in the next step, in newton seconds. Add to it. |
| `angularImpulse: Vec3` | A push that turns it, given once, in the next step. Add to it. |
| `gravityScale: f32` | How much of the gravity pulls it: 0 is none, 2 is twice as much. |
| `linearDamping: f32` | How quickly it slows down by itself: 0 is not at all. |
| `angularDamping: f32` | How quickly its turning slows down by itself: 0 is not at all. |
| `bullet: boolean` | Keeps something small and fast from passing through a thin body between two ticks. |
| `asleep: boolean` | Whether it is at rest, and left out of the physics until something wakes it. |
| `rewind: boolean` | Keeps where it was, so a query with `rewind` can hit it where a player saw it. Needs `purr({ maxRewind })`. |
| `mass: f32` | Its mass in kilograms. 0 is what its colliders' sizes and densities make it. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `maxAngularVelocity: f32` | The fastest it spins, in radians/second. Below 0 for [`Physics3D.maxAngularVelocity`](#physics3d) (default `-1`). |
{% endversion %}

| Property | What it is |
|---|---|
| `layer: i32` | The layers it's on, as bits. |
| `mask: i32` | The layers it collides with, as bits. `-1` is all of them. |
| `group: i32` | Bodies of the same group above 0 always collide, and those of the same group below 0 never do, whatever their layers. 0 is no group. |
| `force: Vec3` | A push over the next step, in newtons. Set it each tick it pushes. |
| `torque: Vec3` | A push that turns it over the next step, in newton meters. Set it each tick it pushes. |
| `sleepSpeed: f32` | It falls asleep once it's slower than this for a while, in meters/second. |
| `enabled: boolean` | Off, it is out of the physics: nothing collides with it and nothing moves it. |
| `sleeping: boolean` | Whether it may fall asleep at rest. |
| `lockPositionX: boolean` | Whether it never moves along x. |
| `lockPositionY: boolean` | Whether it never moves along y. |
| `lockPositionZ: boolean` | Whether it never moves along z. |
| `lockRotationX: boolean` | Whether it never turns around x. |
| `lockRotationY: boolean` | Whether it never turns around y. |
| `lockRotationZ: boolean` | Whether it never turns around z. |

### Physics3D.BodyOptions

`interface Physics3D.BodyOptions`

What `new Physics3D.Body()` takes.

| Property | What it is |
|---|---|
| `type?: BodyType` | `"dynamic"` is moved by physics, `"kinematic"` only by code, and `"static"` never moves (default `"dynamic"`). |
| `position?: Vec3` | Where it is in the world (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | How it is turned in the world (default [`Quat.identity`](math.md#quat)). |
| `velocity?: Vec3` | How fast it moves, in meters/second (default [`Vec3.zero`](math.md#vec3)). |
| `angularVelocity?: Vec3` | How fast it turns around each axis, in radians/second (default [`Vec3.zero`](math.md#vec3)). |
| `gravityScale?: f32` | How much of the gravity pulls it (default `1`): 0 is none, 2 is twice as much. |
| `linearDamping?: f32` | How quickly it slows down by itself (default `0`): 0 is not at all. |
| `angularDamping?: f32` | How quickly its turning slows down by itself (default `0`): 0 is not at all. |
| `bullet?: boolean` | Keeps something small and fast from passing through a thin body between two ticks (default `false`). |
| `asleep?: boolean` | Whether it is at rest, and left out of the physics until something wakes it (default `false`). |
| `rewind?: boolean` | Keeps where it was, so a query with `rewind` can hit it where a player saw it (default `false`). Needs `purr({ maxRewind })`. |
| `mass?: f32` | Its mass in kilograms (default `0`): 0 is what its colliders' sizes and densities make it. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `maxAngularVelocity?: f32` | The fastest it spins, in radians/second. Below 0 for [`Physics3D.maxAngularVelocity`](#physics3d) (default `-1`). |
{% endversion %}

| Property | What it is |
|---|---|
| `layer?: i32` | The layers it's on, as bits (default `1`). |
| `mask?: i32` | The layers it collides with, as bits (default `-1`): `-1` is all of them. |
| `group?: i32` | Bodies of the same group above 0 always collide, and those of the same group below 0 never do, whatever their layers (default `0`). 0 is no group. |
| `sleepSpeed?: f32` | It falls asleep once it's slower than this for a while, in meters/second (default `0.05`). |
| `enabled?: boolean` | Off, it is out of the physics (default `true`): nothing collides with it and nothing moves it. |
| `sleeping?: boolean` | Whether it may fall asleep at rest (default `true`). |
| `lockPositionX?: boolean` | Whether it never moves along x (default `false`). |
| `lockPositionY?: boolean` | Whether it never moves along y (default `false`). |
| `lockPositionZ?: boolean` | Whether it never moves along z (default `false`). |
| `lockRotationX?: boolean` | Whether it never turns around x (default `false`). |
| `lockRotationY?: boolean` | Whether it never turns around y (default `false`). |
| `lockRotationZ?: boolean` | Whether it never turns around z (default `false`). |

### Physics3D.BoxCollider

`class Physics3D.BoxCollider`

A 3D box collider (`Box3D.Box`).

| Property | What it is |
|---|---|
| `size: Vec3` | Full width, height, and depth in meters (not half-extents). |
| `offset: Vec3` | Its center, from the entity's position. |
| `rotation: Quat` | How it is turned on the entity. |
| `density: f32` | How heavy it is for its size, in kilograms per cubic meter. Water is 1000. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics3D.BoxColliderOptions

`interface Physics3D.BoxColliderOptions`

What `new Physics3D.BoxCollider()` takes.

| Property | What it is |
|---|---|
| `size?: Vec3` | Full width, height, and depth in meters (not half-extents). |
| `offset?: Vec3` | Its center, from the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | How it is turned on the entity (default [`Quat.identity`](math.md#quat)). |
| `density?: f32` | How heavy it is for its size, in kilograms per cubic meter (default `1000`). Water is 1000. |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics3D.CapsuleCollider

`class Physics3D.CapsuleCollider`

A 3D capsule collider (`Box3D.Capsule`), standing along local Y.

| Property | What it is |
|---|---|
| `radius: f32` | Radius in meters. |
| `height: f32` | Total height in meters, round ends included. |
| `offset: Vec3` | Its center, from the entity's position. |
| `rotation: Quat` | How it is turned on the entity. |
| `density: f32` | How heavy it is for its size, in kilograms per cubic meter. Water is 1000. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics3D.CapsuleColliderOptions

`interface Physics3D.CapsuleColliderOptions`

What `new Physics3D.CapsuleCollider()` takes.

| Property | What it is |
|---|---|
| `radius?: f32` | Radius in meters (default `0.5`). |
| `height?: f32` | Total height in meters, round ends included (default `2`). |
| `offset?: Vec3` | Its center, from the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | How it is turned on the entity (default [`Quat.identity`](math.md#quat)). |
| `density?: f32` | How heavy it is for its size, in kilograms per cubic meter (default `1000`). Water is 1000. |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

{% version range=">=0.52.0" %}
### Physics3D.Car

`class Physics3D.Car`

Drives a car by its pedals: it sets the motor, the brake and the angle of every `WheelCollider` of its entity, each tick. Put one beside the Body and the wheels in [`defineEntity`](attributes.md#defineentity), and ask for it: `@simulate drive(car: Physics3D.Car)`.

| Property | What it is |
|---|---|
| `throttle: f32` | 1 forward, -1 backward. Against the way the car goes it brakes first. Stays until it's set again. |
| `steer: f32` | 1 turns the front wheels all the way to +x, the left of a car that faces +z, and -1 to its right: a wheel's `steerAngle` the same. |
| `brake: f32` | 0 to 1. |
| `handbrake: boolean` | Locks the rear wheels, so the tail slides out. |
| `drive: CarDrive` | Which wheels the motor turns. |
| `topSpeed: f32` | Top speed forward, in meters/second. |
| `reverseSpeed: f32` | Top speed backward, in meters/second. |
| `acceleration: f32` | How much speed it gains each second, in meters/second. The tires still have to hold. |
| `brakeForce: f32` | How much speed full brakes take each second, in meters/second. |
| `steerAngle: f32` | How far the front wheels turn standing still, in degrees. |
| `steerAngleAtTopSpeed: f32` | How far the front wheels turn at top speed, in degrees. |
| `steerSpeed: f32` | How quickly they turn there, in degrees/second. |
| `antiRoll: f32` | How much the car resists leaning in a turn. `0` leaves it to the springs. |
| `downforce: f32` | What presses the car on the road at top speed. `1` is its own weight again. |
| `speed: f32` | How fast it goes forward, in meters/second, as the last step left it. Below 0 is backward. |
{% endversion %}

{% version range=">=0.52.0" %}
### Physics3D.CarDrive

`type Physics3D.CarDrive = "rear" | "front" | "all"`

Which of a car's wheels its engine turns.
{% endversion %}

{% version range=">=0.52.0" %}
### Physics3D.CarOptions

`interface Physics3D.CarOptions`

What `new Physics3D.Car()` takes.

| Property | What it is |
|---|---|
| `throttle?: f32` | Throttle from the start: 1 forward, -1 backward (default `0`). |
| `steer?: f32` | Steering from the start, -1 to 1 (default `0`). |
| `brake?: f32` | Brake from the start, 0 to 1 (default `0`). |
| `handbrake?: boolean` | Handbrake from the start (default `false`). |
| `drive?: CarDrive` | Which wheels the engine turns (default `"rear"`). |
| `topSpeed?: f32` | Top speed in meters/second (default `40`, which is 144 km/h). |
| `reverseSpeed?: f32` | Top speed backward, in meters/second (default `10`). |
| `acceleration?: f32` | How much speed it gains each second, in meters/second (default `6`). The tires still have to hold. |
| `brakeForce?: f32` | How much speed full brakes take each second, in meters/second (default `9`). |
| `steerAngle?: f32` | How far the front wheels turn standing still, in degrees (default `35`). |
| `steerAngleAtTopSpeed?: f32` | How far the front wheels turn at top speed, in degrees (default `8`). |
| `steerSpeed?: f32` | How quickly they turn there, in degrees/second (default `120`). |
| `antiRoll?: f32` | How much the car resists leaning in a turn (default `0.5`). `0` leaves it to the springs. |
| `downforce?: f32` | What presses the car on the road at top speed (default `0.3`). `1` is its own weight again. |
{% endversion %}

### Physics3D.CastOptions

`interface Physics3D.CastOptions extends QueryOptions`

What a shape that is cast may hit, and how it is turned.

| Property | What it is |
|---|---|
| `rotation?: Quat` | How the shape is turned. |
| `includeStart?: boolean` | Also hit what the shape overlaps where it starts (default `true`). |

### Physics3D.CastShape

`type Physics3D.CastShape = BoxCollider | SphereCollider | CapsuleCollider`

Shapes supported by 3D `cast`, `castAll` and `overlap` queries.

### Physics3D.CharacterController

`class Physics3D.CharacterController`

A 3D kinematic character controller (`Box3D.CharacterController` + kinematic `Box3D.Body` + `Box3D.Capsule`).

| Property | What it is |
|---|---|
| `radius: f32` | Radius in meters. |
| `height: f32` | Total height in meters, round ends included. |
| `offset: Vec3` | Its capsule's center, from the entity's position. |
| `slopeLimit: f32` | Maximum walkable slope angle in degrees. |
| `stepOffset: f32` | Maximum step height climbed automatically in meters. |
| `skinWidth: f32` | Distance kept from surfaces in meters. |
| `minMoveDistance: f32` | Motions shorter than this, in meters, are ignored. |
| `velocity: Vec3` | How fast the last `move` or `simpleMove` moved it, in meters/second. |
| `collisionFlags: i32` | What the last move touched, as bits: 1 at its sides, 2 above, 4 below. |
| `enabled: boolean` | When off, `move` and `simpleMove` do nothing and nothing collides with it. |
| `detectCollisions: boolean` | When off, other bodies pass through it, but its own moves still collide. |
| `isGrounded: boolean` | True when the last `move` or `simpleMove` touched ground below. |

| Method | What it does |
|---|---|
| `move(motion: Vec3): i32` | Moves by `motion` meters this tick, sliding and climbing steps. Returns collision flags: 1 sides, 2 above, 4 below. Only in simulated code. |
| `simpleMove(speed: Vec3): boolean` | Moves horizontally at `speed` (m/s) with gravity; in the air at the speed it was last given on the ground. Returns whether it's on the ground. Only in simulated code. |

### Physics3D.CharacterControllerOptions

`interface Physics3D.CharacterControllerOptions`

What `new Physics3D.CharacterController()` takes.

| Property | What it is |
|---|---|
| `radius?: f32` | Capsule radius in meters (default `0.5`). |
| `height?: f32` | Total capsule height in meters (default `2`). |
| `offset?: Vec3` | Capsule offset relative to the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `slopeLimit?: f32` | Maximum walkable slope angle in degrees (default `45`). |
| `stepOffset?: f32` | Maximum step height climbed automatically in meters (default `0.3`). |
| `skinWidth?: f32` | Distance kept from surfaces in meters (default `0.08`). |
| `minMoveDistance?: f32` | Motions shorter than this, in meters, are ignored (default `0.001`). |
| `enabled?: boolean` | When off, `move` and `simpleMove` do nothing and nothing collides with it (default `true`). |
| `detectCollisions?: boolean` | When off, other bodies pass through it, but its own moves still collide (default `true`). |

### Physics3D.DistanceJointOptions

`interface Physics3D.DistanceJointOptions extends JointOptions`

What `distanceJoint` takes.

| Property | What it is |
|---|---|
| `length?: f32` | How far apart the two anchors are kept, in meters (default `1`). |
| `lowerSpringForce?: f32` | The most the spring pulls the bodies together with, in newtons, as a number below 0. No limit if left out. |
| `upperSpringForce?: f32` | The most the spring pushes the bodies apart with, in newtons. No limit if left out. |
| `hertz?: f32` | How stiff the spring is, in hertz (default `0`). Turns the spring on unless `enableSpring` is `false`. |
| `dampingRatio?: f32` | How quickly the spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `minLength?: f32` | The nearest the anchors may come, in meters, with `enableLimit` (default `0`). |
| `maxLength?: f32` | The farthest the anchors may go, in meters, with `enableLimit`. No limit if left out. |
| `maxMotorForce?: f32` | The most the motor pushes with, in newtons (default `0`). |
| `motorSpeed?: f32` | How fast the motor moves the anchors apart, in meters/second (default `0`). |
| `enableSpring?: boolean` | Turns the spring on. Default: `true` when `hertz` is set. |
| `enableLimit?: boolean` | Turns the limits on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

### Physics3D.FixedJointOptions

`interface Physics3D.FixedJointOptions extends JointOptions`

What `fixedJoint` takes.

| Property | What it is |
|---|---|
| `linearHertz?: f32` | How stiffly it holds the two in place, in hertz (default `0`): 0 is as stiffly as it can. |
| `angularHertz?: f32` | How stiffly it keeps the two from turning, in hertz (default `0`): 0 is as stiffly as it can. |
| `linearDampingRatio?: f32` | How quickly it settles after a push (default `0`): 1 is without swinging back. |
| `angularDampingRatio?: f32` | How quickly it settles after a turn (default `0`): 1 is without swinging back. |

### Physics3D.HingeJointOptions

`interface Physics3D.HingeJointOptions extends JointOptions`

What `hingeJoint` takes.

| Property | What it is |
|---|---|
| `targetAngle?: f32` | The angle the spring turns to, in radians (default `0`). |
| `hertz?: f32` | How stiff the spring is, in hertz (default `0`). Turns the spring on unless `enableSpring` is `false`. |
| `dampingRatio?: f32` | How quickly the spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `lowerAngle?: f32` | The lowest angle, in radians, with `enableLimit` (default `0`). |
| `upperAngle?: f32` | The highest angle, in radians, with `enableLimit` (default `0`). |
| `maxMotorTorque?: f32` | The most the motor turns with, in newton meters (default `0`). |
| `motorSpeed?: f32` | How fast the motor turns `b`, in radians/second (default `0`). |
| `enableSpring?: boolean` | Turns the spring on. Default: `true` when `hertz` is set. |
| `enableLimit?: boolean` | Turns the limits on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

### Physics3D.Hit

`class Physics3D.Hit`

Two 3D bodies collided faster than [`Physics3D.hitSpeed`](#physics3d). Heard with `@on(Physics3D.Hit)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `point: Vec3` | Where they met, in the world. |
| `normal: Vec3` | The way this entity was pushed: from the other towards it. |
| `speed: f32` | How fast they came together, in meters/second. |

### Physics3D.HullCollider

`class Physics3D.HullCollider`

A 3D convex hull collider (`Box3D.HullCollider`).

| Property | What it is |
|---|---|
| `vertices: Vec3[]` | The points it is wrapped around, like shrink wrap. |
| `scale: Vec3` | Its size: what its points are multiplied by. |
| `offset: Vec3` | Where its points start from, from the entity's position. |
| `rotation: Quat` | How it is turned on the entity. |
| `density: f32` | How heavy it is for its size, in kilograms per cubic meter. Water is 1000. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics3D.HullColliderOptions

`interface Physics3D.HullColliderOptions`

What `new Physics3D.HullCollider()` takes.

| Property | What it is |
|---|---|
| `vertices?: readonly Vec3[]` | The points it is wrapped around, like shrink wrap. |
| `scale?: Vec3` | Its size (default [`Vec3.one`](math.md#vec3)): what its points are multiplied by. |
| `offset?: Vec3` | Where its points start from, from the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | How it is turned on the entity (default [`Quat.identity`](math.md#quat)). |
| `density?: f32` | How heavy it is for its size, in kilograms per cubic meter (default `1000`). Water is 1000. |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics3D.IgnoreCollisionOptions

`interface Physics3D.IgnoreCollisionOptions extends JointOptions`

What `ignoreCollision` takes.

### Physics3D.JointBroke

`class Physics3D.JointBroke`

A breakable 3D joint broke, told to both bodies it held. Heard with `@on(Physics3D.JointBroke)`.

| Property | What it is |
|---|---|
| `joint: Simulated \| null` | The joint that broke. |
| `other: Simulated \| null` | The entity it was joined to. |
| `force: Vec3` | The force it broke at, in newtons. |
| `torque: Vec3` | The torque it broke at, in newton meters. |

### Physics3D.JointOptions

`interface Physics3D.JointOptions`

What every joint takes.

| Property | What it is |
|---|---|
| `anchorA?: Vec3` | Where the joint holds `a`, in that body's own space (default [`Vec3.zero`](math.md#vec3)). |
| `anchorB?: Vec3` | Where the joint holds `b`, in that body's own space (default [`Vec3.zero`](math.md#vec3)). |
| `rotationA?: Quat` | How the joint is turned on `a` (default [`Quat.identity`](math.md#quat)): a hinge turns around its z, and a slider slides along its x. |
| `rotationB?: Quat` | How the joint is turned on `b` (default [`Quat.identity`](math.md#quat)): a hinge turns around its z, and a slider slides along its x. |
| `constraintHertz?: f32` | How stiffly the joint holds, in hertz (default `60`). Rarely needs a change. |
| `constraintDampingRatio?: f32` | How quickly the joint settles after a pull (default `2`). Rarely needs a change. |
| `enabled?: boolean` | Off, the joint holds nothing (default `true`). |
| `collideConnected?: boolean` | Whether the two bodies collide with each other (default `false`). |
| `breakForce?: f32` | Force in N that breaks the joint and fires `@on(Physics3D.JointBroke)`. 0 means unbreakable. |
| `breakTorque?: f32` | Torque in N·m that breaks the joint and fires `@on(Physics3D.JointBroke)`. 0 means unbreakable. |

### Physics3D.MeshCollider

`class Physics3D.MeshCollider`

A 3D static triangle mesh collider (`Box3D.MeshCollider`).

| Property | What it is |
|---|---|
| `vertices: Vec3[]` | The points of the mesh. |
| `indices: i32[]` | The triangles, as three indices into `vertices` each. |
| `scale: Vec3` | Its size: what its points are multiplied by. |
| `offset: Vec3` | Where its points start from, from the entity's position. |
| `rotation: Quat` | How it is turned on the entity. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics3D.MeshColliderOptions

`interface Physics3D.MeshColliderOptions`

What `new Physics3D.MeshCollider()` takes.

| Property | What it is |
|---|---|
| `vertices?: readonly Vec3[]` | The points of the mesh. |
| `indices?: readonly i32[]` | The triangles, as three indices into `vertices` each. |
| `scale?: Vec3` | Its size (default [`Vec3.one`](math.md#vec3)): what its points are multiplied by. |
| `offset?: Vec3` | Where its points start from, from the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | How it is turned on the entity (default [`Quat.identity`](math.md#quat)). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics3D.OverlapOptions

`interface Physics3D.OverlapOptions`

How the shape is turned, and what it may find.

| Property | What it is |
|---|---|
| `rotation?: Quat` | How the shape is turned. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `category?: i32` | The layers the query is on, which a body's `mask` must have one of (default `-1`: a body's `mask` isn't asked). |
| `mask?: i32` | Body `layer` bits this query can hit (default `-1`, all layers). |
| `rewind?: boolean` | Test against where colliders were on the owning player's screen. Needs `purr({ maxRewind })`. |

### Physics3D.Parted

`class Physics3D.Parted`

Two 3D bodies stopped touching (or left a trigger). Heard with `@on(Physics3D.Parted)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `part: Simulated \| null` | Which of this entity's colliders touched, where it has several. |
| `otherPart: Simulated \| null` | Which of the other's colliders touched, where it has several. |
| `trigger: boolean` | Whether one of the two is a trigger. |

### Physics3D.QueryOptions

`interface Physics3D.QueryOptions`

What a raycast may hit.

| Property | What it is |
|---|---|
| `ignore?: EntityTarget \| null` | An entity to pass through, like the one that shoots. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `category?: i32` | The layers the query is on, which a body's `mask` must have one of (default `-1`: a body's `mask` isn't asked). |
| `mask?: i32` | Body `layer` bits this query can hit (default `-1`, all layers). |
| `rewind?: boolean` | Test against where colliders were on the owning player's screen. Needs `purr({ maxRewind })`. |

### Physics3D.RayHit

`interface Physics3D.RayHit`

Result of a 3D raycast or shape cast (`Box3D.RayHit`).

| Property | What it is |
|---|---|
| `entity: Simulated \| null` | The entity that was hit. |
| `part: Simulated \| null` | Which of its colliders was hit, where it has several. |
| `point: Vec3` | Where it was hit, in the world. |
| `normal: Vec3` | The way the surface faces there. |
| `fraction: f32` | How far along the way it was hit: 0 is at the start, 1 at the end. |

### Physics3D.SliderJointOptions

`interface Physics3D.SliderJointOptions extends JointOptions`

What `sliderJoint` takes.

| Property | What it is |
|---|---|
| `hertz?: f32` | How stiff the spring is, in hertz (default `0`). Turns the spring on unless `enableSpring` is `false`. |
| `dampingRatio?: f32` | How quickly the spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `targetTranslation?: f32` | Where along its way the spring moves `b` to, in meters (default `0`). |
| `lowerTranslation?: f32` | The farthest back `b` may slide, in meters, with `enableLimit` (default `0`). |
| `upperTranslation?: f32` | The farthest on `b` may slide, in meters, with `enableLimit` (default `0`). |
| `maxMotorForce?: f32` | The most the motor pushes with, in newtons (default `0`). |
| `motorSpeed?: f32` | How fast the motor slides `b` along, in meters/second (default `0`). |
| `enableSpring?: boolean` | Turns the spring on. Default: `true` when `hertz` is set. |
| `enableLimit?: boolean` | Turns the limits on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

### Physics3D.SphereCollider

`class Physics3D.SphereCollider`

A 3D sphere collider (`Box3D.Sphere`).

| Property | What it is |
|---|---|
| `radius: f32` | Radius in meters. |
| `offset: Vec3` | Its center, from the entity's position. |
| `density: f32` | How heavy it is for its size, in kilograms per cubic meter. Water is 1000. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics3D.SphereColliderOptions

`interface Physics3D.SphereColliderOptions`

What `new Physics3D.SphereCollider()` takes.

| Property | What it is |
|---|---|
| `radius?: f32` | Radius in meters (default `0.5`). |
| `offset?: Vec3` | Its center, from the entity's position (default [`Vec3.zero`](math.md#vec3)). |
| `density?: f32` | How heavy it is for its size, in kilograms per cubic meter (default `1000`). Water is 1000. |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

{% version range=">=0.51.0" %}
### Physics3D.SweepOptions

`interface Physics3D.SweepOptions`

Where a body is swept from, and what it may hit.

| Property | What it is |
|---|---|
| `from?: Vec3` | Where the body starts: where it is, if left out. |
| `rotation?: Quat` | How the body is turned: as it is, if left out. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `includeStart?: boolean` | Also hit what the body overlaps or touches where it starts, with a `fraction` of 0 and no normal. |
| `category?: i32` | With `category` or `mask`, every shape uses this filter in place of its own layers. |
| `mask?: i32` | Body `layer` bits this sweep can hit. |
{% endversion %}

### Physics3D.Touched

`class Physics3D.Touched`

Two 3D bodies started touching (or entered a trigger). Heard with `@on(Physics3D.Touched)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `part: Simulated \| null` | Which of this entity's colliders touched, where it has several. |
| `otherPart: Simulated \| null` | Which of the other's colliders touched, where it has several. |
| `trigger: boolean` | Whether one of the two is a trigger. |

### Physics3D.WheelCollider

`class Physics3D.WheelCollider`

A wheel of a car (Unity's WheelCollider): a suspension and a tire, on the Body of the entity it is part of. Name each one in [`defineEntity`](attributes.md#defineentity), and ask for it by that name: `@simulate drive(frontLeft: Physics3D.WheelCollider)`.

| Property | What it is |
|---|---|
| `center: Vec3` | Top of the suspension from the entity's position, where the wheel is at its highest. |
| `rotation: Quat` | Turns the wheel and its suspension on the car: forward is +Z, up is +Y. |
| `radius: f32` | Radius in meters. |
| `mesh: string \| undefined` | The child of the model it moves. The page's: simulated code can't use it. |
| `mass: f32` | Mass in kilograms: how hard the wheel is to spin. The car weighs what its Body weighs. |
| `wheelDampingRate: f32` | How fast a wheel left alone stops spinning. |
| `suspensionDistance: f32` | How far the wheel travels down from `center`, in meters. |
| `suspensionSpring: WheelSpring` | The suspension's spring. |
| `forceAppPointDistance: f32` | Height over the wheel's bottom at which the tire's forces push the car, in meters. |
| `forwardFriction: WheelFrictionCurve` | Grip along the wheel's roll. |
| `sidewaysFriction: WheelFrictionCurve` | Grip to the wheel's side. |
| `suspensionExpansionLimited: boolean` | The suspension never pushes the wheel down faster than its spring can. |
| `motorTorque: f32` | Torque that drives the wheel, in newton meters. Stays until it's set again. |
| `brakeTorque: f32` | Torque that brakes the wheel, in newton meters. Stays until it's set again. |
| `steerAngle: f32` | Steering in degrees about the wheel's up. Positive turns it to +x, the left of a car that faces +z. |
| `enabled: boolean` | When off, the wheel holds nothing up and pushes nothing. |
| `layer: i32` | The wheel's layer bits. |
| `mask: i32` | Layer bits the wheel stands on. |
| `sprungMass: f32` | Mass the suspension holds up, in kilograms: the wheel's share of the Body's, or what it was set to. |
| `rotationSpeed: f32` | How fast it spins, in degrees/second. |
| `rpm: f32` | Turns a minute, as the last step left them. Set `rotationSpeed` to change it. |
| `isGrounded: boolean` | Whether it stood on something in the last step. |

| Method | What it does |
|---|---|
| `groundHit(): WheelHit \| null` | What the wheel stands on, as the last step left it: null in the air. |
| `worldPose(): WheelPose` | Where the wheel is now, steered and spun, for something placed by hand. `mesh` needs no code. |
| `configureVehicleSubsteps(speed: f32, below: i32, above: i32): void` | Steps the car's wheels `below` times a tick under `speed` meters/second, and `above` times over it. Only in simulated code. |
| `resetSprungMasses(): void` | Gives the wheel its share of the Body's mass again, after `sprungMass` was set. Only in simulated code. |

### Physics3D.WheelColliderOptions

`interface Physics3D.WheelColliderOptions`

What `new Physics3D.WheelCollider()` takes.

| Property | What it is |
|---|---|
| `center?: Vec3` | Top of the suspension from the entity's position, where the wheel is at its highest (default [`Vec3.zero`](math.md#vec3)). |
| `rotation?: Quat` | Turns the wheel and its suspension on the car (default [`Quat.identity`](math.md#quat)): forward is +Z, up is +Y. |
| `radius?: f32` | Radius in meters (default `0.5`). |
| `mesh?: string` | The child of the entity's model that this wheel moves, by its name: it rides the suspension, steers and spins on this machine, blended between ticks. Needs `models()` of `@purrnet/three`. |
| `mass?: f32` | Mass in kilograms (default `20`): how hard the wheel is to spin. The car weighs what its Body weighs. |
| `wheelDampingRate?: f32` | How fast a wheel left alone stops spinning (default `0.25`). |
| `suspensionDistance?: f32` | How far the wheel travels down from `center`, in meters (default `0.3`). |
| `suspensionSpring?: Partial<WheelSpring>` | The suspension's spring (default `{ spring: 35000, damper: 4500, targetPosition: 0.5 }`); what's left out keeps its default. |
| `forceAppPointDistance?: f32` | Height over the wheel's bottom at which the tire's forces push the car, in meters (default `0`). |
| `forwardFriction?: Partial<WheelFrictionCurve>` | Grip along the wheel's roll (default `{ extremumSlip: 0.4, extremumValue: 1, asymptoteSlip: 0.8, asymptoteValue: 0.5, stiffness: 1 }`). |
| `sidewaysFriction?: Partial<WheelFrictionCurve>` | Grip to the wheel's side (default `{ extremumSlip: 0.2, extremumValue: 1, asymptoteSlip: 0.5, asymptoteValue: 0.75, stiffness: 1 }`). |
| `suspensionExpansionLimited?: boolean` | The suspension never pushes the wheel down faster than its spring can (default `false`). |
| `motorTorque?: f32` | Torque that drives the wheel, in newton meters (default `0`). |
| `brakeTorque?: f32` | Torque that brakes the wheel, in newton meters (default `0`). |
| `steerAngle?: f32` | Steering in degrees about the wheel's up (default `0`). Positive turns it to +x, the left of a car that faces +z. |
| `enabled?: boolean` | When off, the wheel holds nothing up and pushes nothing (default `true`). |
| `layer?: i32` | The wheel's layer bits (default: the Body's `layer`). |
| `mask?: i32` | Layer bits the wheel stands on (default: the Body's `mask`). |
| `sprungMass?: f32` | Mass the suspension holds up, in kilograms (default: the wheel's share of the Body's). |
| `rotationSpeed?: f32` | How fast it spins, in degrees/second (default `0`). |

### Physics3D.WheelFrictionCurve

`interface Physics3D.WheelFrictionCurve`

How a tire grips along one direction, by how fast it slides (Unity's WheelFrictionCurve): from zero up to `extremumValue` at `extremumSlip`, then down to `asymptoteValue` at `asymptoteSlip` and beyond.

| Property | What it is |
|---|---|
| `extremumSlip: f32` | Slide at the curve's top, in meters/second for a wheel that slides. |
| `extremumValue: f32` | Grip at the curve's top. |
| `asymptoteSlip: f32` | Slide from which on the grip stays the same. |
| `asymptoteValue: f32` | Grip of a wheel that slides that much or more. |
| `stiffness: f32` | How much of the curve's grip the tire has: `0` slides freely (ice), `2` holds twice as hard. |

### Physics3D.WheelHit

`interface Physics3D.WheelHit`

What a wheel stands on, as the last step left it: `wheel.groundHit()`.

| Property | What it is |
|---|---|
| `entity: Simulated \| null` | The object it stands on. |
| `part: Simulated \| null` | Where the object has several colliders, the one it stands on. |
| `point: Vec3` | Where it stands, in the world. |
| `normal: Vec3` | The way the ground faces there. |
| `forwardDir: Vec3` | The way the wheel rolls, along the ground. |
| `sidewaysDir: Vec3` | The way out of the wheel's side, along the ground. |
| `force: f32` | How hard the wheel is pressed on the ground, in newtons. |
| `forwardSlip: f32` | How it slides along `forwardDir`: a wheel that spins or locks. |
| `sidewaysSlip: f32` | How it slides along `sidewaysDir`: a car that drifts. |

### Physics3D.WheelJointOptions

`interface Physics3D.WheelJointOptions extends JointOptions`

What `wheelJoint` takes.

| Property | What it is |
|---|---|
| `suspensionHertz?: f32` | How stiff the suspension is, in hertz (default `1`). |
| `suspensionDampingRatio?: f32` | How quickly the suspension stops swinging (default `0.7`): 0 is never, 1 is without swinging back. |
| `lowerSuspensionLimit?: f32` | The lowest the wheel may go, in meters, with `enableSuspensionLimit` (default `0`). |
| `upperSuspensionLimit?: f32` | The highest the wheel may go, in meters, with `enableSuspensionLimit` (default `0`). |
| `maxSpinTorque?: f32` | The most the motor turns the wheel with, in newton meters (default `0`). |
| `spinSpeed?: f32` | How fast the motor turns the wheel, in radians/second (default `0`). |
| `steeringHertz?: f32` | How stiffly the wheel is held to its steering angle, in hertz (default `1`). |
| `steeringDampingRatio?: f32` | How quickly the steering stops swinging (default `0.7`): 0 is never, 1 is without swinging back. |
| `targetSteeringAngle?: f32` | The angle the wheel is steered to, in radians, with `enableSteering` (default `0`). |
| `maxSteeringTorque?: f32` | The most the steering turns the wheel with, in newton meters (default `0`). |
| `lowerSteeringLimit?: f32` | The lowest steering angle, in radians, with `enableSteeringLimit` (default `0`). |
| `upperSteeringLimit?: f32` | The highest steering angle, in radians, with `enableSteeringLimit` (default `0`). |
| `enableSuspensionSpring?: boolean` | Turns the suspension on (default `true`). |
| `enableSuspensionLimit?: boolean` | Turns the limits of the suspension on (default `false`). |
| `enableSpinMotor?: boolean` | Turns the motor on (default `false`). |
| `enableSteering?: boolean` | Lets the wheel steer (default `false`). Otherwise it always points forward. |
| `enableSteeringLimit?: boolean` | Turns the limits of the steering on (default `false`). |

### Physics3D.WheelPose

`interface Physics3D.WheelPose`

Where a wheel is in the world, for something placed by hand: `wheel.worldPose()`.

| Property | What it is |
|---|---|
| `position: Vec3` | Its middle in the world. |
| `rotation: Quat` | How it is turned in the world, its steering and its roll included. |

### Physics3D.WheelSpring

`interface Physics3D.WheelSpring`

A wheel's suspension spring (Unity's JointSpring).

| Property | What it is |
|---|---|
| `spring: f32` | Force per meter of compression, in newtons/meter. |
| `damper: f32` | Force per meter/second of compression, in newton seconds/meter. |
| `targetPosition: f32` | Where the wheel rests along `suspensionDistance`: `0` at its bottom, `1` at its top. |

## PurrMeshCollider

`constant PurrMeshCollider`

Runtime procedural 3D triangle mesh collider (Box3D.MeshCollider) in simulated code.
