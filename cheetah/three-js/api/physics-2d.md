---
description: "API reference of Cheetah for the web. The match's 2D physics: bodies, colliders, joints and queries."
---

# 2D physics

To learn how to use this, read [2D physics](../../world/physics-2d/README.md).

## Physics2D

`namespace Physics2D`

2D deterministic physics (Box2D).

| Property | What it is |
|---|---|
| `gravity: Vec2` | World gravity in meters/second² (default `(0, -10)`). Read or write in simulated code. |
| `substeps: i32` | Solver substeps per tick (default `4`). Read or write in simulated code. |
| `hitSpeed: f32` | Minimum closing speed (m/s) that emits [`Physics2D.Hit`](#physics2dhit) (default `1`). Read or write in simulated code. |
| `bounceSpeed: f32` | Minimum closing speed (m/s) for restitution bounce (default `1`). Read or write in simulated code. |
| `sleeping: boolean` | Whether resting bodies fall asleep (default `true`). Read or write in simulated code. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `maxSpin: f32` | The fastest any body spins, in radians/second. Below 0 for no limit (default `-1`). Read or write in simulated code. |
{% endversion %}

| Method | What it does |
|---|---|
| `raycast(from: Vec2, to: Vec2, options?: QueryOptions): RayHit \| null` | Casts a 2D ray from `from` to `to`, returning the first hit or `null`. Only in simulated code. |
| `raycastAll(from: Vec2, to: Vec2, options?: QueryOptions): RayHit[]` | Casts a 2D ray from `from` to `to`, returning all hits nearest-first. Only in simulated code. |
| `cast(shape: CastShape, from: Vec2, to: Vec2, options?: CastOptions): RayHit \| null` | Sweeps a 2D shape from `from` to `to`, returning the first hit or `null`. Only in simulated code. |
| `castAll(shape: CastShape, from: Vec2, to: Vec2, options?: CastOptions): RayHit[]` | Sweeps a 2D shape from `from` to `to`, returning all hits nearest-first. Only in simulated code. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `sweep(body: EntityTarget, way: Vec2, options?: SweepOptions): RayHit \| null` | What a body would hit if it moved along `way`, without moving it: the first hit or `null`. Every collider of the body is swept and hits what it collides with. What the body overlaps or touches at the start is skipped. Only in simulated code. |
| `sweepAll(body: EntityTarget, way: Vec2, options?: SweepOptions): RayHit[]` | What a body would hit if it moved along `way`, without moving it: all hits, nearest-first, one for each of the body's colliders that hits. Only in simulated code. |
{% endversion %}

| Method | What it does |
|---|---|
| `overlap(shape: OverlapShape, at: Vec2, options?: OverlapOptions): Simulated[]` | Returns every entity whose body overlaps `shape` at `at`. Only in simulated code. |
| `overlapPoint(at: Vec2, options?: OverlapPointOptions): Simulated[]` | Returns every entity whose body contains the point `at`. Only in simulated code. |
| `inside(sensor: EntityTarget): Simulated[]` | Returns every entity currently inside `sensor`'s sensor shapes. Only in simulated code. |
| `distanceJoint(a: EntityTarget, b: EntityTarget, options?: DistanceJointOptions): EntityHandle` | Spawns a 2D distance joint between bodies `a` and `b`. Only in simulated code. |
| `hingeJoint(a: EntityTarget, b: EntityTarget, options?: HingeJointOptions): EntityHandle` | Spawns a 2D hinge joint between bodies `a` and `b`. Only in simulated code. |
| `sliderJoint(a: EntityTarget, b: EntityTarget, options?: SliderJointOptions): EntityHandle` | Spawns a 2D slider joint between bodies `a` and `b`. Only in simulated code. |
| `fixedJoint(a: EntityTarget, b: EntityTarget, options?: FixedJointOptions): EntityHandle` | Spawns a 2D fixed joint between bodies `a` and `b`. Only in simulated code. |
| `wheelJoint(a: EntityTarget, b: EntityTarget, options?: WheelJointOptions): EntityHandle` | Spawns a 2D wheel joint between bodies `a` and `b`. Only in simulated code. |
| `motorJoint(a: EntityTarget, b: EntityTarget, options?: MotorJointOptions): EntityHandle` | Spawns a 2D motor joint between bodies `a` and `b`. Only in simulated code. |
| `ignoreCollision(a: EntityTarget, b: EntityTarget, options?: IgnoreCollisionOptions): EntityHandle` | Disables collision between bodies `a` and `b`. Only in simulated code. |

### Physics2D.Body

`class Physics2D.Body`

A 2D rigid body (`Box2D.Body`).

| Property | What it is |
|---|---|
| `type: BodyType` | `"dynamic"` is moved by physics, `"kinematic"` only by code, and `"static"` never moves. |
| `position: Vec2` | Where it is in the world. |
| `angle: f32` | How far it is turned, in radians. |
| `velocity: Vec2` | How fast it moves, in meters/second. |
| `spin: f32` | How fast it turns, in radians/second. |
| `impulse: Vec2` | A push given once, in the next step, in newton seconds. Add to it. |
| `turn: f32` | A push that turns it, given once, in the next step. Add to it. |
| `gravityScale: f32` | How much of the gravity pulls it: 0 is none, 2 is twice as much. |
| `linearDamping: f32` | How quickly it slows down by itself: 0 is not at all. |
| `angularDamping: f32` | How quickly its turning slows down by itself: 0 is not at all. |
| `sleepSpeed: f32` | It falls asleep once it's slower than this for a while, in meters/second. |
| `fixedRotation: boolean` | Whether it never turns. |
| `bullet: boolean` | Keeps something small and fast from passing through a thin body between two ticks. |
| `asleep: boolean` | Whether it is at rest, and left out of the physics until something wakes it. |
| `rewind: boolean` | Keeps where it was, so a query with `rewind` can hit it where a player saw it. Needs `purr({ maxRewind })`. |
| `lockPositionX: boolean` | Whether it never moves along x. |
| `lockPositionY: boolean` | Whether it never moves along y. |
| `paused: boolean` | Whether it is out of the physics: nothing collides with it and nothing moves it. It keeps its speed for when it is back. |
| `layer: i32` | The layers it's on, as bits. |
| `mask: i32` | The layers it collides with, as bits. `-1` is all of them. |
| `group: i32` | Bodies of the same group above 0 always collide, and those of the same group below 0 never do, whatever their layers. 0 is no group. |

### Physics2D.BodyOptions

`interface Physics2D.BodyOptions`

What `new Physics2D.Body()` takes.

| Property | What it is |
|---|---|
| `type?: BodyType` | `"dynamic"` is moved by physics, `"kinematic"` only by code, and `"static"` never moves (default `"dynamic"`). |
| `position?: Vec2` | Where it is in the world (default [`Vec2.zero`](math.md#vec2)). |
| `angle?: f32` | How far it is turned, in radians (default `0`). |
| `velocity?: Vec2` | How fast it moves, in meters/second (default [`Vec2.zero`](math.md#vec2)). |
| `spin?: f32` | How fast it turns, in radians/second (default `0`). |
| `gravityScale?: f32` | How much of the gravity pulls it (default `1`): 0 is none, 2 is twice as much. |
| `linearDamping?: f32` | How quickly it slows down by itself (default `0`): 0 is not at all. |
| `angularDamping?: f32` | How quickly its turning slows down by itself (default `0`): 0 is not at all. |
| `sleepSpeed?: f32` | It falls asleep once it's slower than this for a while, in meters/second (default `0.05`). |
| `fixedRotation?: boolean` | Whether it never turns (default `false`). |
| `bullet?: boolean` | Keeps something small and fast from passing through a thin body between two ticks (default `false`). |
| `asleep?: boolean` | Whether it is at rest, and left out of the physics until something wakes it (default `false`). |
| `rewind?: boolean` | Keeps where it was, so a query with `rewind` can hit it where a player saw it (default `false`). Needs `purr({ maxRewind })`. |
| `lockPositionX?: boolean` | Whether it never moves along x (default `false`). |
| `lockPositionY?: boolean` | Whether it never moves along y (default `false`). |
| `paused?: boolean` | Whether it is out of the physics (default `false`): nothing collides with it and nothing moves it. It keeps its speed for when it is back. |
| `layer?: i32` | Collision layer bitmask this body belongs to (default `1`). |
| `mask?: i32` | Layers this body collides with and can be found by queries from (default `-1`, all). `0` also hides it from raycasts and overlaps. |
| `group?: i32` | Bodies of the same group above 0 always collide, and those of the same group below 0 never do, whatever their layers (default `0`). 0 is no group. |

### Physics2D.BoxCollider

`class Physics2D.BoxCollider`

A 2D box collider (`Box2D.Box`).

| Property | What it is |
|---|---|
| `size: Vec2` | Full width and height in meters (not half-extents). |
| `offset: Vec2` | Its center, from the entity's position. |
| `density: f32` | How heavy it is for its size, in kilograms per square meter. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.BoxColliderOptions

`interface Physics2D.BoxColliderOptions`

What `new Physics2D.BoxCollider()` takes.

| Property | What it is |
|---|---|
| `size?: Vec2` | Full width and height in meters (not half-extents). |
| `offset?: Vec2` | Its center, from the entity's position (default [`Vec2.zero`](math.md#vec2)). |
| `density?: f32` | How heavy it is for its size, in kilograms per square meter (default `1`). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.CapsuleCollider

`class Physics2D.CapsuleCollider`

A 2D capsule collider (`Box2D.Capsule`).

| Property | What it is |
|---|---|
| `a: Vec2` | The middle of one round end, from the entity's position. |
| `b: Vec2` | The middle of the other round end, from the entity's position. |
| `radius: f32` | Radius in meters. |
| `density: f32` | How heavy it is for its size, in kilograms per square meter. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.CapsuleColliderOptions

`interface Physics2D.CapsuleColliderOptions`

What `new Physics2D.CapsuleCollider()` takes.

| Property | What it is |
|---|---|
| `a?: Vec2` | The middle of one round end, from the entity's position (default `new Vec2(0, -0.5)`). |
| `b?: Vec2` | The middle of the other round end, from the entity's position (default `new Vec2(0, 0.5)`). |
| `radius?: f32` | Radius in meters (default `0.5`). |
| `density?: f32` | How heavy it is for its size, in kilograms per square meter (default `1`). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.CastOptions

`interface Physics2D.CastOptions extends QueryOptions`

What a shape that is cast may hit, and how it is turned.

| Property | What it is |
|---|---|
| `angle?: f32` | How far the shape is turned, in radians. |
| `skin?: f32` | Grows a box's, a polygon's or a segment's outline by this much where the hit's `point` is told (default `0`; Unity has `0.01`). With one, a shape cast from where a body is also goes along what the body rests on without meeting it, and one that starts in a collider has the way out as its `normal`. |

### Physics2D.CastShape

`type Physics2D.CastShape = BoxCollider | CircleCollider | CapsuleCollider | PolygonCollider | SegmentCollider`

Shapes supported by 2D `cast` and `castAll` queries.

### Physics2D.ChainCollider

`class Physics2D.ChainCollider`

A 2D one-sided chain collider (`Box2D.Chain`).

| Property | What it is |
|---|---|
| `points: Vec2[]` | The points it goes through, from the entity's position. It stops only what comes from the right of its way. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `loop: boolean` | Whether the last point leads back to the first. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.ChainColliderOptions

`interface Physics2D.ChainColliderOptions`

What `new Physics2D.ChainCollider()` takes.

| Property | What it is |
|---|---|
| `points?: readonly Vec2[]` | The points it goes through, from the entity's position. It stops only what comes from the right of its way. |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `loop?: boolean` | Whether the last point leads back to the first (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.CircleCollider

`class Physics2D.CircleCollider`

A 2D circle collider (`Box2D.Circle`).

| Property | What it is |
|---|---|
| `radius: f32` | Radius in meters. |
| `offset: Vec2` | Its center, from the entity's position. |
| `density: f32` | How heavy it is for its size, in kilograms per square meter. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.CircleColliderOptions

`interface Physics2D.CircleColliderOptions`

What `new Physics2D.CircleCollider()` takes.

| Property | What it is |
|---|---|
| `radius?: f32` | Radius in meters (default `0.5`). |
| `offset?: Vec2` | Its center, from the entity's position (default [`Vec2.zero`](math.md#vec2)). |
| `density?: f32` | How heavy it is for its size, in kilograms per square meter (default `1`). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.DistanceJointOptions

`interface Physics2D.DistanceJointOptions extends JointOptions`

What `distanceJoint` takes.

| Property | What it is |
|---|---|
| `length?: f32` | How far apart the two anchors are kept, in meters (default `1`). |
| `lowerSpringForce?: f32` | The most the spring pulls the bodies together with, in newtons, as a number below 0. No limit if left out. |
| `upperSpringForce?: f32` | The most the spring pushes the bodies apart with, in newtons. No limit if left out. |
| `hertz?: f32` | Spring stiffness in Hz. Turns the spring on unless `enableSpring` is `false`. |
| `dampingRatio?: f32` | Spring damping ratio (`0` = undamped, `1` = critically damped). |
| `minLength?: f32` | The nearest the anchors may come, in meters, with `enableLimit` (default `0`). |
| `maxLength?: f32` | The farthest the anchors may go, in meters, with `enableLimit`. No limit if left out. |
| `maxMotorForce?: f32` | The most the motor pushes with, in newtons (default `0`). |
| `motorSpeed?: f32` | How fast the motor moves the anchors apart, in meters/second (default `0`). |
| `enableSpring?: boolean` | Turns the spring on. Default: `true` when `hertz` is set. |
| `enableLimit?: boolean` | Turns the limits on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

### Physics2D.FixedJointOptions

`interface Physics2D.FixedJointOptions extends JointOptions`

What `fixedJoint` takes.

| Property | What it is |
|---|---|
| `linearHertz?: f32` | How stiffly it holds the two in place, in hertz (default `0`): 0 is as stiffly as it can. |
| `angularHertz?: f32` | How stiffly it keeps the two from turning, in hertz (default `0`): 0 is as stiffly as it can. |
| `linearDampingRatio?: f32` | How quickly it settles after a push (default `0`): 1 is without swinging back. |
| `angularDampingRatio?: f32` | How quickly it settles after a turn (default `0`): 1 is without swinging back. |

### Physics2D.HingeJointOptions

`interface Physics2D.HingeJointOptions extends JointOptions`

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

### Physics2D.Hit

`class Physics2D.Hit`

Two 2D bodies collided faster than [`Physics2D.hitSpeed`](#physics2d). Heard with `@on(Physics2D.Hit)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `part: Simulated \| null` | Which of this entity's colliders touched, where it has several. |
| `otherPart: Simulated \| null` | Which of the other's colliders touched, where it has several. |
| `point: Vec2` | Where they met, in the world. |
| `normal: Vec2` | The way from this entity into the other. |
| `speed: f32` | How fast they came together, in meters/second. |

### Physics2D.IgnoreCollisionOptions

`interface Physics2D.IgnoreCollisionOptions extends JointOptions`

What `ignoreCollision` takes.

### Physics2D.JointOptions

`interface Physics2D.JointOptions`

What every joint takes.

| Property | What it is |
|---|---|
| `anchorA?: Vec2` | Where the joint holds `a`, in that body's own space (default [`Vec2.zero`](math.md#vec2)). |
| `anchorB?: Vec2` | Where the joint holds `b`, in that body's own space (default [`Vec2.zero`](math.md#vec2)). |
| `angleA?: f32` | How far the joint is turned on `a`, in radians (default `0`). |
| `angleB?: f32` | How far the joint is turned on `b`, in radians (default `0`). |
| `constraintHertz?: f32` | How stiffly the joint holds, in hertz (default `60`). Rarely needs a change. |
| `constraintDampingRatio?: f32` | How quickly the joint settles after a pull (default `2`). Rarely needs a change. |
| `enabled?: boolean` | Off, the joint holds nothing (default `true`). |
| `collideConnected?: boolean` | Whether the two bodies collide with each other (default `false`). |

### Physics2D.MotorJointOptions

`interface Physics2D.MotorJointOptions extends JointOptions`

What `motorJoint` takes.

| Property | What it is |
|---|---|
| `linearVelocity?: Vec2` | How fast it moves `b`, seen from `a`, in meters/second (default [`Vec2.zero`](math.md#vec2)). |
| `angularVelocity?: f32` | How fast it turns `b`, seen from `a`, in radians/second (default `0`). |
| `maxVelocityForce?: f32` | The most it moves `b` with to reach `linearVelocity`, in newtons (default `0`). |
| `maxVelocityTorque?: f32` | The most it turns `b` with to reach `angularVelocity`, in newton meters (default `0`). |
| `linearHertz?: f32` | How stiffly a spring pulls the two anchors together, in hertz (default `0`). |
| `linearDampingRatio?: f32` | How quickly that spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `maxSpringForce?: f32` | The most that spring pulls with, in newtons (default `0`). |
| `angularHertz?: f32` | How stiffly a spring turns `b` as `a` is turned, in hertz (default `0`). |
| `angularDampingRatio?: f32` | How quickly that spring stops swinging (default `0`): 0 is never, 1 is without swinging back. |
| `maxSpringTorque?: f32` | The most that spring turns with, in newton meters (default `0`). |

### Physics2D.OverlapOptions

`interface Physics2D.OverlapOptions`

How the shape is turned, and what it may find.

| Property | What it is |
|---|---|
| `angle?: f32` | How far the shape is turned, in radians. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `category?: i32` | The layers the query is on, which a body's `mask` must have one of (default `-1`: a body's `mask` isn't asked). |
| `mask?: i32` | Body `layer` bits this query can hit (default `-1`, all layers). |
| `rewind?: boolean` | Test against where colliders were on the owning player's screen. Needs `purr({ maxRewind })`. |

### Physics2D.OverlapPointOptions

`interface Physics2D.OverlapPointOptions`

What a point may find.

| Property | What it is |
|---|---|
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `category?: i32` | The layers the query is on, which a body's `mask` must have one of (default `-1`: a body's `mask` isn't asked). |
| `mask?: i32` | Body `layer` bits this query can hit (default `-1`, all layers). |
| `rewind?: boolean` | Test against where colliders were on the owning player's screen. Needs `purr({ maxRewind })`. |

### Physics2D.OverlapShape

`type Physics2D.OverlapShape = BoxCollider | CircleCollider | CapsuleCollider | PolygonCollider`

Shapes supported by 2D `overlap` queries.

### Physics2D.Parted

`class Physics2D.Parted`

Two 2D bodies stopped touching (or left a trigger). Heard with `@on(Physics2D.Parted)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `part: Simulated \| null` | Which of this entity's colliders touched, where it has several. |
| `otherPart: Simulated \| null` | Which of the other's colliders touched, where it has several. |
| `trigger: boolean` | Whether one of the two is a trigger. |

### Physics2D.PolygonCollider

`class Physics2D.PolygonCollider`

A 2D convex polygon collider (`Box2D.Polygon`, up to 8 vertices).

| Property | What it is |
|---|---|
| `points: Vec2[]` | Its corners, 3 to 8 of them, from the entity's position. |
| `radius: f32` | How much its corners are rounded, in meters, which makes it that much bigger. |
| `density: f32` | How heavy it is for its size, in kilograms per square meter. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.PolygonColliderOptions

`interface Physics2D.PolygonColliderOptions`

What `new Physics2D.PolygonCollider()` takes.

| Property | What it is |
|---|---|
| `points?: readonly Vec2[]` | Its corners, 3 to 8 of them, from the entity's position. |
| `radius?: f32` | How much its corners are rounded, in meters, which makes it that much bigger (default `0`). |
| `density?: f32` | How heavy it is for its size, in kilograms per square meter (default `1`). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.QueryOptions

`interface Physics2D.QueryOptions`

What a raycast may hit.

| Property | What it is |
|---|---|
| `ignore?: EntityTarget \| null` | An entity to pass through, like the one that shoots. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `category?: i32` | The layers the query is on, which a body's `mask` must have one of (default `-1`: a body's `mask` isn't asked). |
| `mask?: i32` | Body `layer` bits this query can hit (default `-1`, all layers). |
| `rewind?: boolean` | Test against where colliders were on the owning player's screen. Needs `purr({ maxRewind })`. |

### Physics2D.RayHit

`interface Physics2D.RayHit`

Result of a 2D raycast or shape cast (`Box2D.RayHit`).

| Property | What it is |
|---|---|
| `entity: Simulated \| null` | The entity that was hit. |
| `part: Simulated \| null` | Which of its colliders was hit, where it has several. |
| `point: Vec2` | Where it was hit, in the world. |
| `normal: Vec2` | The way the surface faces there. |
| `fraction: f32` | How far along the way it was hit: 0 is at the start, 1 at the end. |

### Physics2D.SegmentCollider

`class Physics2D.SegmentCollider`

A 2D line segment collider (`Box2D.Segment`).

| Property | What it is |
|---|---|
| `a: Vec2` | One end, from the entity's position. |
| `b: Vec2` | The other end, from the entity's position. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight. |
{% endversion %}

### Physics2D.SegmentColliderOptions

`interface Physics2D.SegmentColliderOptions`

What `new Physics2D.SegmentCollider()` takes.

| Property | What it is |
|---|---|
| `a?: Vec2` | One end, from the entity's position (default `new Vec2(-0.5, 0)`). |
| `b?: Vec2` | The other end, from the entity's position (default `new Vec2(0.5, 0)`). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.45.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | False: nothing collides with it, no query finds it and it adds nothing to its body's weight (default `true`). |
{% endversion %}

### Physics2D.SliderJointOptions

`interface Physics2D.SliderJointOptions extends JointOptions`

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

{% version range=">=0.51.0" %}
### Physics2D.SweepOptions

`interface Physics2D.SweepOptions`

Where a body is swept from, and what it may hit.

| Property | What it is |
|---|---|
| `from?: Vec2` | Where the body starts: where it is, if left out. |
| `angle?: f32` | How the body is turned: as it is, if left out. |
| `includeSensors?: boolean` | Also hit triggers (default `false`). |
| `includeStart?: boolean` | Also hit what the body overlaps or touches where it starts, with a `fraction` of 0 and no normal. |
| `category?: i32` | With `category` or `mask`, every shape uses this filter in place of its own layers. |
| `mask?: i32` | Body `layer` bits this sweep can hit. |
{% endversion %}

### Physics2D.TilemapCollider

`class Physics2D.TilemapCollider`

A grid of solid tiles, merged at build time: a body slides over them with no seam to catch on. Cell `(col, row)` is at index `row * columns + col`, with its lowest corner at `offset + (col, row) * tileSize`. `setSolid` changes one as the match runs, and `enabled` turns them all off and on.

| Property | What it is |
|---|---|
| `columns: i32` | How many tiles there are along x. |
| `rows: i32` | How many tiles there are along y. |
| `tileSize: Vec2` | The size of a tile in meters. |
| `solid: readonly (boolean \| number)[]` | Its tiles as [`defineEntity`](attributes.md#defineentity) has them. `isSolid` says what's there now. |
| `offset: Vec2` | The lowest corner of cell `(0, 0)`, from the entity's position. |
| `friction: f32` | How much it holds what slides on it: 0 is ice. |
| `bounce: f32` | How much it bounces: 0 is not at all, 1 is as high as it fell from. |
| `trigger: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `enabled: boolean` | Off, nothing of the match meets the tiles, and no query finds them. |
{% endversion %}

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `isSolid(col: i32, row: i32): boolean` | Whether the tile at a cell is solid now: in simulated code, a [`@view`](attributes.md#view) or the page. False outside the grid. |
| `setSolid(col: i32, row: i32, solid: boolean): void` | Makes the tile at a cell solid, or takes it away, for every player: in simulated code. What's outside the grid stays empty. |
{% endversion %}

### Physics2D.TilemapColliderOptions

`interface Physics2D.TilemapColliderOptions`

What `new Physics2D.TilemapCollider()` takes.

| Property | What it is |
|---|---|
| `columns: i32` | How many tiles there are along x. |
| `rows: i32` | How many tiles there are along y. |
| `tileSize: Vec2` | The size of a tile in meters. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `solid?: readonly (boolean \| number)[]` | Left out where the match's own code builds every tile, with `setSolid`. |
{% endversion %}

| Property | What it is |
|---|---|
| `offset?: Vec2` | The lowest corner of cell `(0, 0)`, from the entity's position (default [`Vec2.zero`](math.md#vec2)). |
| `friction?: f32` | How much it holds what slides on it (default `0.6`): 0 is ice. |
| `bounce?: f32` | How much it bounces (default `0`): 0 is not at all, 1 is as high as it fell from. |
| `trigger?: boolean` | Bodies pass through it, and `Touched` and `Parted` say which are in it (default `false`). |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `enabled?: boolean` | Off, nothing of the match meets the tiles, and no query finds them (default `true`). |
{% endversion %}

{% version range="<=0.58.0" %}
| Property | What it is |
|---|---|
| `solid: readonly (boolean \| number)[]` | Left out where the match's own code builds every tile, with `setSolid`. |
{% endversion %}

### Physics2D.Touched

`class Physics2D.Touched`

Two 2D bodies started touching (or entered a trigger). Heard with `@on(Physics2D.Touched)`.

| Property | What it is |
|---|---|
| `other: Simulated \| null` | The other entity, or `null` if it is gone. |
| `part: Simulated \| null` | Which of this entity's colliders touched, where it has several. |
| `otherPart: Simulated \| null` | Which of the other's colliders touched, where it has several. |
| `trigger: boolean` | Whether one of the two is a trigger. |

### Physics2D.WheelJointOptions

`interface Physics2D.WheelJointOptions extends JointOptions`

What `wheelJoint` takes.

| Property | What it is |
|---|---|
| `hertz?: f32` | How stiff the suspension is, in hertz (default `1`). |
| `dampingRatio?: f32` | How quickly the spring stops swinging (default `0.7`): 0 is never, 1 is without swinging back. |
| `lowerTranslation?: f32` | The farthest back `b` may slide, in meters, with `enableLimit` (default `0`). |
| `upperTranslation?: f32` | The farthest on `b` may slide, in meters, with `enableLimit` (default `0`). |
| `maxMotorTorque?: f32` | The most the motor turns with, in newton meters (default `0`). |
| `motorSpeed?: f32` | How fast the motor turns the wheel, in radians/second (default `0`). |
| `enableSpring?: boolean` | Turns the suspension on (default `true`). |
| `enableLimit?: boolean` | Turns the limits on (default `false`). |
| `enableMotor?: boolean` | Turns the motor on (default `false`). |

## BodyType

`type BodyType = "static" | "kinematic" | "dynamic"`

How a physics body moves in the simulation.
