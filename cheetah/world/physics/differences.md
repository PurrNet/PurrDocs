---
description: The ways the match's 3D physics behaves differently from Unity's PhysX and Godot's physics, with measured numbers, and what isn't carried yet.
---

# Where it differs from your engine

The match's physics is built to behave like your engine's, so code you know works the way you expect. It isn't the
same engine underneath, though, and in places it behaves a little differently. This page lists every known difference,
with numbers where they were measured, so you can tell a real bug from an expected difference.

{% tabs %}
{% tab title="Three.js" %}
Three.js has no physics engine of its own, so there is nothing to compare against: the other pages in this section
describe how the match's physics behaves.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Where it behaves differently from Unity

### Timing

- **The tick is your Fixed Timestep.** A `[Simulate]` method runs once a tick, as `FixedUpdate` does, and the match
  ticks at your Fixed Timestep (50 times a second for Unity's 0.02) unless your game sets its own `tickRate`, which is
  then the only place to change it.
- **When code runs against the step.** A method that changes its `PurrRigidbody` or asks `Physics` runs before the
  physics step, as `FixedUpdate` runs before PhysX's: a push is in this tick's step, and a query sees the world as the
  last step left it. A method that only reads its `PurrRigidbody` runs after the step, and reads what this tick's step
  made.
- **In the match's first tick a query meets nothing.** The scene's colliders enter the match's physics at its first
  step, which comes after the first tick's queries. Unity's are in PhysX from the scene's load, so its first
  `FixedUpdate` meets them.
- **A query sees bodies where the last step left them.** A body your code moved this tick (`rb.position = ...`) is met
  where it was until the next step, and one spawned this tick is met from the next tick on.
- **A tag given in `Awake` is seen by every `Start` of the objects made with it, but not at once.** Each `Start` waits
  until the objects made with it have woken and what their `Awake`s gave is theirs. In the method that gives it,
  though, the tag isn't there yet (`tag = "Dead"; if (CompareTag("Dead"))` is false until the tick ends), where Unity
  has it at once. A tag given by the `Awake` of an object that another `Awake` makes comes after those `Start`s. A tag
  the scene or the prefab gives is there from the start.

### Bodies and forces

- **`ForceMode.Acceleration` and `VelocityChange` change the velocity at once.** Code that reads `rb.linearVelocity`
  after one in the same tick sees the new speed, where Unity's shows it after the step. `Force` and `Impulse` are given
  at the step, as in Unity. A speed limit is Unity's where it is kept before the push:
  `if (rb.linearVelocity.magnitude > max) rb.linearVelocity = rb.linearVelocity.normalized * max;` and then
  `rb.AddForce(dir, ForceMode.VelocityChange);`, which is what Unity's own code does in the other order.
- **A kinematic body moves by its velocity.** `rb.linearVelocity = v` on a kinematic body moves it, where Unity's
  ignores it. Write a moving platform with `MovePosition`, as in Unity ([A body sent to a
  place](moving-bodies.md#a-body-sent-to-a-place)). Making a body kinematic stops it, as in Unity.
- **Two colliders' friction and bounce mix one way**: the square root of the product of their frictions, and the
  larger of their bounciness, whatever their materials' **Friction Combine** and **Bounce Combine**. Unity's default is
  Average, which gives about the same friction (0.3 against 0.6 is 0.42 here, 0.45 in Unity) but a different bounce: a
  ball of Bounciness 0.8 bounces by 0.8 here off a floor of the default material, and by 0.4 in Unity. Halve its
  Bounciness for Unity's bounce off the default, or give the floor a material of the same. A material that combines by
  **Minimum** or **Multiply** is reported by the build where that would be far from this (more than 0.1 of friction,
  or a bounce Unity wouldn't have, against the default material), with the value that gives Unity's result.
- **Static Friction isn't read.** Box3D has one friction, the Dynamic Friction, for a body at rest and a sliding one.
- **`FindObjectsByType<PurrRigidbody>(...)` finds the bodies in the order the match keeps them**, the same on every
  machine and every run, where Unity's goes by instance IDs.

### Resting and terrain

- **A body rests about 5 millimeters higher on a mesh or a terrain than Unity's** (Box3D's contact margin). A ball a
  meter across rests with its center 0.5048 m above a mesh's floor or a terrain's flat, where Unity's rests at 0.5000.
  A **Convex** crate half a meter high rests with its center 0.2547 m above the floor and 9 mm aside, where Unity's
  rests at 0.2500 right below where it was dropped. A ball rolls down a mesh or a terrain as Unity's does, within 1
  percent: 2.5 m down the mesh's ramp in 6.945 s against 6.900, and 5 m down a terrain's slope of 14 degrees in 4.348 s
  against 4.300.
- **A terrain's heights are at most one part in 65,535 of its height lower than Unity's** (0.12 mm on a terrain 8 m
  high): Box3D keeps each in 16 bits, rounded down.
- **A terrain's cell that isn't flat may be split the other way.** The match's two triangles share the diagonal from
  the cell's corner at (x + 1, z) to its (x, z + 1), and PhysX's hasn't been compared. Where PhysX's runs the other
  way, a ball on a cell whose four corners aren't on one plane meets a slightly different ground.

### Queries

- **Queries meet triggers unless they say `QueryTriggerInteraction.Ignore`.** That is Unity's default setting. The
  project's own **Queries Hit Triggers** isn't read, and the build warns where it is off and your simulated code asks.
- **A query with no distance reaches 10,000 meters**, where Unity's `Mathf.Infinity` is endless.
- **A cast stops within 5 millimeters of the touch**: a sphere or a capsule that far into what it meets, a box that far
  short (Box3D's tolerance), where PhysX stops at the touch.
- **The `All` forms give each collider's first hit, nearest first**, where Unity promises no order. As in Unity, a cast
  that starts overlapping a collider meets it in its `All` form at distance 0, its normal against the direction and its
  point zero, and passes it by in its single form. A ray never meets what it starts inside.
- **An overlap gives each body once**, as the object of its `PurrRigidbody` (or of its collider, for scenery), where
  Unity's gives each collider: a body of three colliders in the sphere is one element, not three.
- **A query meets the layers it asks for, whatever the matrix says**, as in Unity: a layer that meets no other layer
  is still met by a ray of its mask.

### Characters

- **A CharacterController's `Move` meets the world as the last step left it.** Walkers moved in one tick each meet the
  others where the last step put them, not where an earlier walker's `Move` of this tick did. So the order they are
  moved in changes nothing, and the result is the same on every machine, on one thread or many. In Unity, a walker
  moved later in a frame meets one moved earlier where it now is.
- **Where a walker stops, against PhysX** (the walker on [Characters](character.md) with the same keys held): the
  same within 0.1 mm at a wall, up a slope of 30 degrees, and up a step of 0.25 under its Step Offset of 0.3. At the
  foot of a slope too steep (60 degrees, against a Slope Limit of 45) it stops 3.6 cm short of where PhysX's does
  (2.664 against 2.700 from the same start), its capsule kept the Skin Width from the slope as from a wall. Walked off
  a ledge 2 meters high, it lands a tick later than PhysX's, 15 cm further on at 6 m/s.
- **A `Move` in the match's first tick meets nothing**, as nothing has been stepped yet. A walker standing in the scene
  drops by its first tick's fall (1.25 cm for that walker), and stands on the ground again from the next.
- **`transform.position = spawn;` on a controller's object moves it**: the next `Move` starts there. Unity's starts
  from where PhysX had it unless the transforms are synced first (`Physics.SyncTransforms()`, the controller off while
  it's set, or **Auto Sync Transforms** on).

### Touches and triggers

- **A fast body stays in a trigger a tick or two after it has left it.** A body that moves more than a quarter of its
  smallest size in a tick (a crate a meter across falling faster than 12.5 m/s, at 50 ticks a second) is swept, so it
  can't pass through a thin wall, and what the sweep touched counts as inside: `OnTriggerExit` comes a tick or two
  after Unity sends it. A body that moves less leaves when Unity's does.
- **A collision message comes after the step that found the touch**, as Unity's does. Its contacts are where that step
  left the two, its `impulse` is the push that step gave, and `relativeVelocity` is the two bodies' velocities as the
  tick began (the other's minus this one's: up, for an object landing on the floor, as PhysX gives it). A contact's
  point is midway between the two surfaces.
- **A trigger's Enter and Exit come a step sooner than PhysX's.** The match reports each as the step that brought the
  body in or out ends. PhysX finds what is in a trigger from where a step began, and reports each a step later. The
  body is in the trigger for as many steps either way: for example, a crate falling through a trigger is heard in
  ticks 31 and 53 here, and in PhysX's steps 32 and 54.
- **Two triggers never meet**, where Unity sends trigger messages between two triggers when one has a `Rigidbody`. A
  trigger with no `PurrRigidbody` meets scenery that overlaps it, where Unity's needs a `Rigidbody` on one of the two.
- **A trigger's message reaches the `PurrRigidbody`'s object before its child collider's**, in the same tick, where
  Unity calls the collider's object first. Sending the child's first would cost every game a look at each touch, even
  one with no such script. A script on a child collider's object hears only if it was in the scene or the prefab: one
  added by `AddComponent` there as the game runs hears nothing, nor does one on a collider the game's code makes a
  trigger.

### Joints

- **A joint's spring is worked out from the bodies' masses.** Unity's is a stiffness (newtons per meter, newton meters
  per radian; a hinge's of acceleration needs no masses), the match's a frequency over what the spring moves. So the
  build turns one into the other using the two bodies' masses and how they turn about the hinge, as the scene has
  them; a `PurrSpringJoint`'s by the masses alone, as if it pulled through their centers. It springs as stiffly as
  Unity's for the bodies as they are made. Where the code reaches a spring ([Springs](joints.md#springs)), it is worked
  out again before each step, from the masses then. A joint made in the same tick as its body springs from the body's
  second step, as the match weighs a body in its first. A spring stiffer than the match's stiffest (a frequency of
  10<sup>12</sup> hertz) is as stiff as that.
- **A spring rests a little further out than Unity's.** A kilogram on a `PurrSpringJoint` of 50 newtons per meter rests
  0.224 meters below its anchor, where Unity's rests at 0.221 (its weight's stretch and the Tolerance), and comes back
  slowly after it overshoots.
- **A joint to the world in a prefab spawned turned** starts with its anchor turned the prefab's way and its frame not,
  so the joint turns the body back as the game starts. Spawn such a prefab unturned, or join it to a body.
- **A joint's Break Force and Break Torque are tested from its sixth physics step.** The match's joints settle over
  their first steps, holding more and then less than they will (a hinge holding 9.81 newton meters reads 13.2 at its
  second step), so a joint that would break at once breaks a tenth of a second into the game, five steps after Unity's.
  A joint whose bodies are asleep isn't tested until they wake, as in Unity.
- **A `PurrSpringJoint` pulls harder as it starts.** A kilogram hung from a spring of 100 newtons per meter at its Max
  Distance peaks at 15.25 newtons, a step after Unity's peaks at 12.5, so a Break Force between the two breaks the
  match's spring and not Unity's.
- **A joint whose body is turned off** leaves the match with it, and comes back as it was when the body is on again:
  it pulls its object back to where it held it. In Unity, a joint whose Connected Body was turned off holds nothing
  afterward, and one whose own object was turned off is joined where its object is when it's back.
- **A joint whose Connected Body is destroyed** goes with it, and `GetComponent` finds none afterward. In Unity the
  joint stays, joined to the world.
- **A joint your code adds** has its **Anchor** at the object's own place unless a line after `AddComponent` sets one.
  Unity may put it elsewhere on the object, so set `anchor` where it matters. An object with no `PurrRigidbody` gets no
  joint (`AddComponent` gives `null`), where Unity's joint adds a `Rigidbody` with it.
- **A hinge's limits are held to 178 degrees either way and kept in order**: a `min` set above the `max` moves the
  `max` with it. A limit is kept in radians, so it may read back slightly rounded.
- **A strong motor pushes a hinge past its limit.** A motor much stronger than what holds the bodies at the limit turns
  them a few degrees past it (a door's 1000 newton meters past a limit of 30, to 37). Give a motor the force it needs.
- **A motor or a spring past what the physics takes is capped, and the joint stays.** A hinge motor's speed or force
  past 10^12, `Mathf.Infinity` included, is 10^12. A spring's infinite number is as stiff as a spring gets. A value
  that isn't a number leaves what was there before. This holds from the scene or from code.
- **A `PurrCharacterJoint` swings as far in any direction, and no further than 90 degrees.** `swing1Limit` and
  `swing2Limit` are one cone, the last one set, and read back the same. A swing limit past 90 degrees is held to 90,
  from the scene or from code.
- **A `PurrFixedJoint`'s and a `PurrSpringJoint`'s `axis`** reads (1, 0, 0) whatever was set, as neither turns about
  one.
- **A `PurrSpringJoint` never pushes.** Under Min Distance minus its Tolerance, PhysX's pushes the two apart and the
  match's doesn't, whether from the scene or from code.
- **`connectedAnchor` set while Auto Configure Connected Anchor is on** moves the joint, where Unity works it out again
  at its next step. A scene's joint whose Auto Configure is off reads it as on from code.

## Not carried yet

These Unity physics features aren't supported in the match yet:

- One collider's own **Include Layers** and **Exclude Layers**.
- `AddComponent<PurrConfigurableJoint>()`, and a joint the Inspector names in a field.
- A terrain's trees.
- A `MeshCollider`'s `sharedMesh` in simulated code.
- The inertia tensor, and `SweepTest`.
- A Physics Material's Static Friction and combine modes.
- Another object's `MovePosition`.
- The messages for a script added by code to a child collider's object.
- A collider's `bounds`, another object's `isTrigger`, and a collider kept in a local.
- `OnControllerColliderHit`, and another object's `CharacterController` moved or set.
- Unity's physics following a collider the match turns off.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Where it behaves differently from Godot

### Bodies and shapes

- **Godot's own physics doesn't move a simulated body.** The runner freezes each `RigidBody3D` it shows and sets its
  place from the match, with the scale the scene gives it.
- **A cylinder is a hull of 32 points**, so its sides are flat between them.
- **Only a static body can have a concave shape or a height map**, as Box3D's are static only.
- **A body scaled unevenly with a turned shape** is scaled along the body's axes, not the shape's.

### Joints

- **A slider doesn't turn about its axis**, and a `Generic6DOFJoint3D` doesn't both move and turn on its free axes:
  Box3D has no such joint.
- **A cone-twist's Bias, Softness and Relaxation, and a 6DOF's ERP, restitution and damping of its limits, aren't
  read**: the match's joints have their own softness. A hinge motor's **Max Impulse** is used as the most torque it
  gives.

### Queries and layers

- **`intersect_shape`'s `max_results` isn't applied**: it gives every body met. Its result's `shape`, `rid` and
  `collider_id`, `collide_shape`, `get_rest_info` and a query's `margin` aren't carried.
- **`cast_motion`'s two fractions are one**, where the shape first touches. Godot's safe fraction is a little short of
  it.
- **A query's fields are read where it is cast**, so one set after a cast counts for the next.
- **A layer read is a 32-bit `int`**, so layer 32 doesn't fit. A body's second shapes keep the scene's layer when code
  changes the body's.
- **A character's casts meet the mask its scene gives it**, not one code has set since.

### Characters

- **Start a character clear of the floor** by at least the distance it falls in one tick. The first tick has no bodies
  to cast against. With floor snap enabled, a grounded capsule moving level or down can recover from a walkable floor
  overlap: it checks up to one radius above its starting position, at most 25 cm. If it stays stuck, horizontal
  movement can push it backwards. Place it in clear space, and reset its velocity in a tick without a move.
- **Check the spawn point again when a player joins.** Another rider can move into a spot that was clear at startup,
  and floor snap won't separate two overlapping characters. For two upright capsules at the same height with radius
  0.4 m each, leave more than 0.8 m between their centers. Choose a free spot, or wait if all are occupied. Test that
  each rider lands and can move, even when both peers agree on the position.
- **Leave riders room to move aside.** A level box on an `AnimatableBody3D` can push an upright capsule as it turns
  around the vertical axis or moves sideways. The bar keeps its prescribed motion. A wall can block the push, and a
  fast bar can pass through a rider in one physics tick. Keep the sweep clear of pinch points, and test at the fastest
  speed the bar can reach.
{% endtab %}
{% endtabs %}

## Next

- [Physics overview](README.md)
- [2D physics differences](../physics-2d/differences.md)
