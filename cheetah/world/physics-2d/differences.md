---
description: The ways the match's 2D physics behaves differently from Unity's and Godot's 2D physics, with measured numbers, and what isn't carried yet.
---

# Where it differs from your engine

The match's 2D physics is built to behave like your engine's, but it is Box2D underneath, and in places it behaves a
little differently. This page lists every known difference, with numbers where they were measured, so you can tell a
real bug from an expected difference.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% tab title="Three.js" %}
Three.js has no physics engine of its own, so there is nothing to compare against: the other pages in this section
describe how the match's 2D physics behaves.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Where it behaves differently from Unity

### Timing

- **The tick is your Fixed Timestep.** The match ticks at your Fixed Timestep (50 times a second for Unity's 0.02)
  unless your game sets its own `tickRate`, which is then the only place to change it.
- **When code runs against the step.** A method that changes its `PurrRigidbody2D` runs before the physics step, as
  `FixedUpdate` runs before Unity's 2D physics: a push is in this tick's step, given there as in Unity, so code that
  reads `rb.linearVelocity` after an `AddForce` in the same method sees the speed from before it. A method that should
  read what this tick's step made says so with `[Simulate, After(Stages.Physics)]`.

### Bodies

- **`rotation` comes back between -180 and 180 degrees.** Unity's keeps counting past 360 as a body turns; here a body
  turned 370 degrees reads 10. A rotation reads back as set to within two thousandths of a degree (22.5 reads
  22.50004): the match turns a body by the exact angle and reads it back with Box2D's own arctangent.
- **`(int)rb.bodyType` gives the match's numbers** (Static 0, Kinematic 1, Dynamic 2; Unity's are the other way round).
  Compare by name: `rb.bodyType == RigidbodyType2D.Dynamic`.
- **Sleep comes at Box2D's speeds.** A body sleeps once it and everything touching it has moved slower than 5
  centimeters per second for half a second. Unity's **Time To Sleep**, **Linear Sleep Tolerance** and **Angular Sleep
  Tolerance** aren't read.
- **Damping is applied in Box2D's four steps per tick**, so a damped body slows a hair more each tick than in Unity
  (two thousandths of its speed more at a damping of 4, 50 ticks a second).
- **A Dynamic body sent to a place** (`MovePosition`) falls 5/8 of what Unity's does in that step (Box2D's four steps a
  tick: 2.5 millimeters at 50 ticks a second, where Unity's falls 3.9), turns no more than about 45 degrees a tick
  where Unity's turns 90, and is stopped by a static wall in its way, where Unity's Discrete body goes through.
- **A body turns at most an eighth of a turn per tick** (Box2D's cap: 39.27 radians, 2250 degrees, a second at 50
  ticks a second), where Unity's 2D lets it turn twice that. A push at a point that would spin a small body faster than
  that spins it at that speed. A body spinning fast turns a hair less per tick than Unity's (1% at 30 radians a second).
- **Discrete bodies are swept against static ones.** Box2D sweeps every fast body against scenery, so a Discrete ball
  doesn't pass through a thin wall where Unity's would. Continuous sweeps it against other bodies too.
- **A body whose colliders are all triggers turns as its triggers make it.** It has its mass, as in Unity, spread over
  the triggers; Unity turns it as if each meter of it weighed nothing (an inertia of 1).
- **A rounded box turns as rounded.** It weighs what Unity weighs it (its box without the radius), but turns a little
  more slowly, as its rounded edges make it, and reads that inertia.
- **A Use Auto Mass body made Kinematic by code reads its colliders' mass**, as it had while Dynamic, where Unity's
  reads the mass it last had in the Inspector.
- **In the tick an object is made, `inertia` is worked out by the build**, as the physics would, and can differ by a
  millionth from what it reads the next tick: 0.666666687 then 0.666666746 for a box a meter across that weighs 4.
- **A body out of the physics (`simulated` false) goes back in from where its body is.** A `position` set while it's
  out moves it there, where Unity's goes back to where its object's Transform is (the match moves its object with it,
  so the two are the same place). It comes back awake, where Unity's that was asleep stays asleep.
- **A body under a turned object** takes its turn from its own object's turn against its parent (its `localRotation`),
  not from its turn in the world, and is shown that way. Keep the objects above a body unturned about z. Where it is is
  the world's, as in Unity.
- **Another object's Static `PurrRigidbody2D` is none**, as scenery is. `other.GetComponent<PurrRigidbody2D>()` (of
  what touched, of what a ray met) and a collider's `GetComponentInParent<PurrRigidbody2D>()` of a body that is Static
  (in the Inspector, or made so by code) are null, where Unity's `Rigidbody2D` of a Static body is given. The match
  bakes the two alike. Where code reaches another object's body to change it, give that body **Body Type** Kinematic,
  which nothing moves either. A field the Inspector fills names it whatever its type.
- **A collider turned off still weighs.** The shape stays in its body's mass and the body's center stays where it was,
  where Unity works the mass and the center out again without it. Turning off a body's only collider, as a dying enemy
  does, changes nothing of how it falls.
- **A box your code's collider lifts can creep along it.** A collider with no `PurrRigidbody2D` that your code moves up
  into a box resting on it pushes the box up, as in Unity. A box free to turn tilts a little as it rises and creeps
  along (10 centimeters over a meter lifted at a meter a second, in the case tested), where Unity's goes straight up.
  One that can't turn (**Freeze Rotation**, as a character has) goes straight up. A lift that carries what's on it is a
  kinematic `PurrRigidbody2D` sent by `MovePosition`.
- **Scenery is placed by its body.** An object with a 2D collider and no `PurrRigidbody2D` on it or above it, with
  nothing under it and no script of your game's on it, never moves, so the match keeps no Transform for it. What a query
  met there reads its body's place: `hit.transform.position`, `rotation`, `up` and the other world-space values are
  Unity's, with a z of 0, but `lossyScale` reads 1 and its local values (`localPosition`, `localRotation`,
  `localScale`) read zero. Read the world values of what a query met.
- **Solver settings aren't read**: Velocity and Position Iterations, the speed limits, Baumgarte and the rest of
  Physics 2D's settings, except Gravity, Bounce Threshold, the Layer Collision Matrix, and the two query settings,
  which are taken as on.

### Contacts and shapes

- **Contacts keep Box2D's own gap**, not Unity's **Default Contact Offset**, which Unity gives every polygon and box as
  a skin. A ball rests within a centimeter of where Unity rests it, and a box or a polygon on another within two.
- **An edge's segments don't know their neighbors.** Unity smooths an `EdgeCollider2D` where two of its segments meet;
  each of the match's is a shape of its own (Box2D's chains know their neighbors, but are solid from one side only), so
  a body sliding fast across the joint of two segments in a line can catch on it. Leave no point in the middle of a
  flat stretch.
- **A contact's `point` is midway between the two surfaces** where they overlap, within millimeters of Unity's.
- **`relativeVelocity` is the two bodies' as the tick began**, before the step that found the touch: within what a
  tick's gravity adds (0.2 meters per second at 50 ticks a second) of how fast they met.

### Touches and triggers

- **Two triggers never touch.** Unity's 2D physics says a trigger inside another touches it (`IsTouching`). The match's
  triggers only see solid colliders, as Box2D's sensors do, so neither asks about nor hears of the other.
- **Layers set to meet again touch a step sooner.** Two colliders that overlap while their layers are set apart, and
  whose layers your code sets to meet again (`IgnoreLayerCollision(a, b, false)` or `SetLayerCollisionMask`), touch in
  that tick's step. Unity's 2D physics touches in the step after, and its body goes on falling one step more.
- **A message reaches a body's object before its child collider's**, in the same tick, where Unity calls the collider's
  object first. Sending the child's first would cost every game a look at each touch, even one with no such script. A
  script on a child collider's object hears only if it was in the scene or the prefab: one added by `AddComponent`
  there as the game runs hears nothing.
- **A touch a one-way platform lets through sends nothing**, and **a one-way platform decides by the touch's direction
  alone** ([One-way platforms](one-way-platforms.md#good-to-know)).

### Queries

- **The skin is Unity's default.** `ClosestPoint` and `Distance` measure with 0.01, Unity's Default Contact Offset,
  whatever your Project Settings > Physics 2D say. Two colliders in the same place may be measured along another axis
  than Unity's.
- **A cast's `point` can be a centimeter from Unity's along a face.** `BoxCast`, `CircleCast`, `CapsuleCast` and a
  collider's or a body's `Cast` give the middle of where the two shapes meet, as Unity's do, with Unity's skin on boxes
  and polygons. Where a box's face lies along another's and runs past its end (a box half over a ledge's end), Unity's
  middle is 1 cm nearer the box's middle. Their `distance` is Unity's: both stop within Box2D's slop of the face (5
  millimeters), a box that far short of it, a circle or a capsule that far past it. A circle or a capsule cast at a
  circle or a capsule goes 1 cm further than Unity's, which stops round shapes 1.5 cm into each other.
- **An endless query goes 10 kilometers.** A query with no `distance` (Unity's infinity) reaches 10,000 meters.
- **An overlap's collider is its body's object.** `Physics2D.OverlapCircle` and the other overlaps give the object of
  the body they found, so a collider on a child of a `PurrRigidbody2D`'s object is found as the body's object, where
  Unity gives the child's. A ray's or a cast's `hit.collider` is the collider's own object, as in Unity.
- **`OverlapCircle` and the other single overlaps give the first found**, in the match's order, the same on every
  machine. Unity's gives one in its own order. Where several overlap, use the `All` form and choose.

## Not carried yet

These Unity 2D physics features aren't supported in the match yet:

- A collider turned off where its object has another (put it on a child object).
- Tiles changed by code as the game runs.
- The effectors other than `PlatformEffector2D`, and `PlatformEffector2D` settings other than `rotationalOffset` from
  code.
- `AddComponent<Purr*Joint2D>()`, and moving 2D joint anchors or a slider's angle from code.
- `OnJointBreak2D`, `TargetJoint2D` and `RelativeJoint2D`.
- `Physics2D` queries with a `ContactFilter2D`.
- The messages for a script added by code to a child collider's object.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Where it behaves differently from Godot

- **100 pixels are a meter** to the match's physics, whose slop (half a pixel), resting speeds and top speed are a
  meter's. A Godot 2D game's bodies are tens of pixels, which suits it.
- **A character keeps a pixel** from what it stands on and walks into, where Godot's keeps its **Safe Margin** (0.08).
  A character that starts touching something is moved a pixel up first. Movement uses the character's own baked
  collision mask, including on characters spawned from packed scenes.
- **Moving a lift by writing its position** places it at the next position each tick. Rigid cargo can slip through a
  thin lift if the lift moves farther each tick than the solver can push the cargo out. Try a thicker platform or less
  travel per tick. Continuous collision detection on the cargo can't reconstruct the lift's path between position
  writes. Test the load separately from a character riding the lift.
- **Friction and bounce mix differently**: friction as the square root of the two multiplied (Godot's takes the
  lesser), bounce as the greater (Godot's adds them, up to 1).
- **Damping** slows a body by `v / (1 + c dt)` where Godot's slows it by `v (1 - c dt)`, and the physics takes four
  steps a tick.
- **A body's center of mass is where its shapes are**, as with Godot's Auto.
- **A `TileMapLayer`'s tiles are merged only where a tile's one polygon is its whole square**, in a square TileSet.
  Isometric and hexagonal sets' tiles are each their own. Whole-square one-way tiles are merged along a row only.
- **A 2D node's `hidden` signal** is sent as the entity goes, as the 3D bases' is. Godot also sends it when the node is
  hidden.
- **The runner freezes each `RigidBody2D` it shows** and sets each node's place from its body.
{% endtab %}
{% endtabs %}

## Next

- [2D physics overview](README.md)
- [3D physics differences](../physics/differences.md)
