---
description: Look up where the match's 3D physics behaves differently from Unity's, Godot's or Unreal's, and what isn't supported yet.
---

# Differences from your engine

The match's physics works like your engine's, so the code you know works the way you expect. It is a different physics engine underneath (Box3D), so some details differ. Use this page to look up whether something you see is a bug or a known difference. The numbers were measured.

{% tabs %}
{% tab title="Three.js" %}
Three.js has no physics engine of its own, so there is nothing to compare. The other pages in this section describe how the match's physics behaves.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## The differences you are most likely to notice

| What you see | Why | What to do |
|---|---|---|
| A bouncy ball bounces higher | The [larger bounciness](#bodies-and-forces) is used, not the average | Halve its Bounciness, or change the floor's material |
| A kinematic body with a velocity moves | Unity ignores the velocity | Move it with `MovePosition` |
| A barrel with a frozen rotation axis can't roll on its side | [Freeze Rotation](#bodies-and-forces) locks the world's axes, not the object's own | Choose the axes by the way it lies in the world |
| A raycast in the first tick finds nothing | The scene's colliders enter the match at its [first step](#timing) | Ask from the second tick on |
| An overlap finds a body once, not once per collider | [Overlaps](#queries) give bodies, not colliders | Expect one result per body |
| Raycasts meet triggers, though **Queries Hit Triggers** is off | The project setting isn't read | Pass `QueryTriggerInteraction.Ignore` |
| Two triggers never meet | [Triggers](#touches-and-triggers) only meet solid colliders | Make one of them solid |

A *tick* is a fixed step of the match's time. The *step* is the physics step inside each tick.

## Timing

| | In the match | In Unity |
|---|---|---|
| **Physics rate** | One step per tick, at [the match's tick rate](../../multiplayer/settings.md#the-tick-rate). `[Simulate]` runs once a tick | One step per Fixed Timestep. `FixedUpdate` runs once a step |
| **Code that pushes a body or asks `Physics`** | Runs before the step. A push is in this tick's step, and a query sees the world as the last step left it | The same, in `FixedUpdate` |
| **Code that only reads its `PurrRigidbody`** | Runs after the step, and reads what this tick's step made | |
| **A query in the first tick** | Meets nothing. The scene's colliders enter the physics at the first step, after that tick's queries | The first `FixedUpdate` meets them. They are there from the scene's load |

* **A body your code moved this tick** (`rb.position = ...`) is met at its old place until the next step.
* **A body spawned this tick** is met from the next tick on.

**A tag set in `Awake`:**

* The method that sets it doesn't see it yet. `tag = "Dead"; if (CompareTag("Dead"))` is false until the tick ends. In Unity it is true at once.
* Every `Start` of the objects made together does see it.
* If one `Awake` makes another object, a tag that object's `Awake` sets comes after those `Start`s.
* A tag from the scene or the prefab is there from the start.

## Bodies and forces

* **`ForceMode.Acceleration` and `VelocityChange` change the speed at once.** `rb.linearVelocity` shows the new speed in the same tick. Unity shows it after the step. `Force` and `Impulse` are given at the step, as in Unity.
  * To limit the speed as Unity does, limit it before the push. Write `if (rb.linearVelocity.magnitude > max) rb.linearVelocity = rb.linearVelocity.normalized * max;`, then `rb.AddForce(dir, ForceMode.VelocityChange);`. Unity's own code does it in the other order.
* **A kinematic body moves by its velocity.** Unity ignores `rb.linearVelocity = v` on one. To make a platform, use [`MovePosition`](moving-bodies.md#make-a-moving-platform), as in Unity. Making a body kinematic stops it, as in Unity.
* **Freeze Rotation locks the world's axes.** Unity's locks the object's own. For a body that isn't turned they are the same.
* **Static Friction isn't read.** The Dynamic Friction is used both at rest and when sliding.
* **`FindObjectsByType<PurrRigidbody>(...)` has a fixed order.** It is the same on every machine and in every run. Unity's goes by instance IDs.

**Two materials always mix one way**, whatever their **Friction Combine** and **Bounce Combine** say:

| | In the match | Unity's default (Average) |
|---|---|---|
| **Friction** | The square root of the product. 0.3 against 0.6 is 0.42 | 0.45 |
| **Bounce** | The larger one. A ball of 0.8 on a default floor bounces by 0.8 | 0.4 |

* For Unity's bounce off the default material, halve the ball's Bounciness. Or give the floor a material with the same Bounciness.
* The build reports a material that combines by **Minimum** or **Multiply** if the result would be far off against the default material. Far off means more than 0.1 of friction, or a bounce Unity wouldn't have. The report gives the value that matches Unity's result.

## Resting and terrain

**A body rests about 5 millimeters higher on a mesh or a terrain** (Box3D's contact margin):

| Test | In the match | In Unity |
|---|---|---|
| The center of a 1 m ball, resting on a mesh or flat terrain | 0.5048 m up | 0.5000 m up |
| The center of a **Convex** crate, half a meter high | 0.2547 m up, 9 mm aside from where it was dropped | 0.2500 m up, right below |
| A ball rolling 2.5 m down a mesh ramp | 6.945 s | 6.900 s |
| A ball rolling 5 m down a 14 degree terrain slope | 4.348 s | 4.300 s |

* **Terrain heights are rounded down** to 16 bits. They are lower than Unity's by at most one part in 65,535 of the terrain's height: 0.12 mm on a terrain 8 m high.
* **A terrain cell that isn't flat may be split the other way.** The match's two triangles share the diagonal from the corner at (x + 1, z) to (x, z + 1). PhysX's hasn't been compared. If it runs the other way, a ball meets slightly different ground on a cell whose four corners aren't on one plane.

## Queries

| | In the match | In Unity |
|---|---|---|
| **Triggers** | Met, unless the query says `QueryTriggerInteraction.Ignore`. The project's **Queries Hit Triggers** isn't read. The build warns if it is off and your simulated code asks | The same with the default setting |
| **A query with no distance** | Reaches 10,000 meters | Endless (`Mathf.Infinity`) |
| **Where a cast stops** | Within 5 millimeters of the touch. A sphere or a capsule goes that far in, and a box stops that far short | At the touch |
| **The `All` forms** | Each collider's first hit, nearest first | No promised order |
| **An overlap** | Each body once, as the object of its `PurrRigidbody`, or of its collider for scenery | Each collider. A body of three colliders is three results |

These are the same as in Unity:

* **A cast that starts overlapping a collider** meets it in the `All` form, at distance 0. The normal is against the direction and the point is zero. The single form passes it by.
* **A ray** never meets what it starts inside.
* **A query meets the layers it asks for,** whatever the matrix says. A ray can meet a layer that meets no other layer.

## Characters

These compare the walker on [Characters](character.md) with PhysX's controller, with the same keys held:

| Test | Result |
|---|---|
| Stopping at a wall | The same, within 0.1 mm |
| Up a slope of 30 degrees | The same, within 0.1 mm |
| Up a step of 0.25, with a Step Offset of 0.3 | The same, within 0.1 mm |
| At the foot of a 60 degree slope, with a Slope Limit of 45 | Stops 3.6 cm shorter: 2.664 against 2.700 from the same start. The capsule keeps its Skin Width from the slope, as from a wall |
| Off a ledge 2 meters high, at 6 m/s | Lands one tick later, 15 cm further on |

* **`Move` meets the world as the last step left it.** Characters moved in the same tick meet each other where the last step put them. So the order doesn't matter, and every machine gets the same result on one thread or many. In Unity, a later character meets an earlier one where it is now.
* **A `Move` in the match's first tick meets nothing,** because nothing has been stepped yet. A character standing in the scene drops by its first tick's fall, 1.25 cm for this walker. It stands on the ground again from the next tick.
* **`transform.position = spawn;` moves the character.** The next `Move` starts there. In Unity, you must sync the transforms first: call `Physics.SyncTransforms()`, turn the controller off while you set it, or turn on **Auto Sync Transforms**.

## Touches and triggers

* **A fast body stays in a trigger a tick or two after it left.** This happens when a body moves more than a quarter of its smallest size in a tick. An example is a 1 m crate falling faster than 12.5 m/s, at 50 ticks a second. The match checks such a body's whole path so it can't pass through a thin wall, and what the path touched counts as inside. A slower body leaves when Unity's does.
* **A trigger's Enter and Exit come one step sooner than PhysX's.** The match reports each as the step that caused it ends. PhysX reports it a step later. The body is inside for as many steps either way. A falling crate is heard in ticks 31 and 53 here, and in PhysX's steps 32 and 54.
* **Two triggers never meet.** Unity sends messages between two triggers when one has a `Rigidbody`.
* **A trigger with no `PurrRigidbody` meets scenery that overlaps it.** Unity needs a `Rigidbody` on one of the two.
* **The `PurrRigidbody`'s object hears a trigger before its child's object does,** in the same tick. Unity calls the collider's object first. The match doesn't, because it would slow every game down, even one with no such script.
* **A script on a child collider's object must be in the scene or the prefab.** One added by `AddComponent` while the game runs hears nothing. Neither does one on a collider that your code makes a trigger.

A collision message comes after the step that found the touch, as in Unity:

* **The contacts** are where that step left the two bodies. A contact's point is midway between the two surfaces.
* **`impulse`** is the push that step gave.
* **`relativeVelocity`** is the other body's velocity minus this one's, as the tick began. For an object that lands on the floor, it points up, as in PhysX.

## Joints

### Breaking

* **Break limits are tested from the sixth physics step.** New joints settle over their first steps. For example, a hinge that holds 9.81 newton meters reads 13.2 at its second step. A joint that would break at once breaks a tenth of a second into the game, five steps after Unity's.
* **A joint whose bodies are asleep isn't tested** until they wake, as in Unity.
* **A `PurrSpringJoint` pulls harder as it starts.** A kilogram hung from a spring of 100 newtons per meter, at its Max Distance, peaks at 15.25 newtons. Unity's peaks at 12.5, a step earlier. A Break Force between the two breaks the match's spring and not Unity's.

### Limits and motors

* **A hinge's limits are held to 178 degrees either way, and kept in order.** A `min` set above the `max` moves the `max` with it. Limits are kept in radians, so one may read back slightly rounded.
* **A strong motor pushes a hinge past its limit** by a few degrees. A door with 1000 newton meters and a limit of 30 goes to 37. Give a motor only the force it needs.
* **Very large values are capped, and the joint stays.** A hinge motor's speed or force past 10^12, `Mathf.Infinity` included, is 10^12. An infinite spring is as stiff as a spring gets. A value that isn't a number changes nothing. This holds from the scene or from code.
* **A `PurrCharacterJoint` swings the same in every direction, up to 90 degrees.** `swing1Limit` and `swing2Limit` are one cone: the last one you set. Both read back the same. A limit past 90 is held to 90, from the scene or from code.

### Springs

* **A spring rests a little further out.** A kilogram on a `PurrSpringJoint` of 50 newtons per meter rests 0.224 meters below its anchor. Unity's rests at 0.221, which is its weight's stretch and the Tolerance. The match's also comes back slowly after it overshoots.
* **A `PurrSpringJoint` never pushes.** Below Min Distance minus its Tolerance, PhysX pushes the two apart. The match doesn't, from the scene or from code.
* **Stiffness is worked out from the bodies' masses.** Unity's stiffness is in newtons per meter, or newton meters per radian. The match's is a frequency.
  * The build converts one to the other. It uses the two bodies' masses, and how they turn about a hinge, as the scene has them. A `PurrSpringJoint` uses only the masses, as if it pulled through the bodies' centers. A hinge's spring of acceleration needs no masses.
  * The spring is as stiff as Unity's for the bodies as they are made. If your [code reaches the spring](joints.md#springs), it is worked out again before each step.
  * A joint made in the same tick as its body springs from the body's second step. The match weighs a body in its first.
  * The stiffest spring is a frequency of 10<sup>12</sup> hertz.

### Anchors and connected bodies

* **A prefab with a joint to the world, spawned turned,** turns its body back as the game starts. The joint's anchor is turned the prefab's way, but its frame isn't. Spawn it unturned, or join it to a body.
* **A joint whose body is turned off** leaves the match with it. When the body is on again, the joint comes back as it was, and pulls its object to where it held it. In Unity:
  * if the Connected Body was turned off, the joint holds nothing afterward
  * if the joint's own object was turned off, it is joined where the object is when it's back
* **A joint whose Connected Body is destroyed** goes too, and `GetComponent` no longer finds it. In Unity, it stays, joined to the world.
* **A joint your code adds** has its **Anchor** at the object's own place, unless a line after `AddComponent` sets one. Unity may put it elsewhere, so set `anchor` where it matters.
* **`AddComponent` of a joint gives `null` on an object with no `PurrRigidbody`.** Unity's adds a `Rigidbody` with it.
* **`connectedAnchor` moves the joint** even while Auto Configure Connected Anchor is on. Unity works it out again at its next step. If the scene's joint has Auto Configure off, code reads it as on.
* **The `axis` of a `PurrFixedJoint` or a `PurrSpringJoint`** always reads (1, 0, 0). Neither turns about one.

## Not supported yet

**Bodies and colliders**

* The inertia tensor, and `SweepTest`.
* Another object's `MovePosition`.
* A Physics Material's Static Friction and combine modes.
* One collider's own **Include Layers** and **Exclude Layers**.
* A collider's `bounds`, another object's `isTrigger`, and a collider kept in a local.
* A `MeshCollider`'s `sharedMesh` in simulated code.
* A terrain's trees.

**Characters**

* `OnControllerColliderHit`.
* Another object's `CharacterController` moved or set.

**Joints**

* `AddComponent<PurrConfigurableJoint>()`.
* A joint the Inspector names in a field.

**Messages and Unity's own physics**

* The messages for a script that code adds to a child collider's object.
* Unity's own physics doesn't follow when the match turns a collider off.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The names below are GDScript's.

## Place characters safely

* **Start a character clear of the floor,** by at least the distance it falls in one tick. A *tick* is a fixed step of the match's time. The first tick has no bodies to cast against.
* **A character that starts inside the floor may get stuck.** With floor snap on, a grounded capsule that moves level or down can recover from a walkable floor. It checks up to one radius above its starting position, at most 25 cm. If it stays stuck, moving sideways can push it backwards. Place it in clear space, and reset its velocity in a tick without a move.
* **Check the spawn point again when a player joins.** Another character may have moved there, and floor snap doesn't separate two that overlap.
  * For two upright capsules at the same height with a radius of 0.4 m, leave more than 0.8 m between their centers.
  * Choose a free spot, or wait if all are taken.
  * Test that each one lands and can move, even when both peers agree on the position.
* **Leave riders room to move aside.** A level box on an `AnimatableBody3D` can push an upright capsule as it turns around the vertical axis or moves sideways. The box keeps its own motion.
  * A wall can block the push, so keep the path clear of places where a character can be pinched.
  * A fast bar can pass through a character in one tick. Test at the fastest speed the bar can reach.

## Bodies and shapes

* **Godot's own physics doesn't move a simulated body.** The runner freezes each `RigidBody3D` it shows and sets its place from the match, with the scale the scene gives it.
* **A cylinder is a hull of 32 points,** so its sides are flat between them.
* **Only a static body can have a concave shape or a height map.**
* **A body scaled unevenly with a turned shape** is scaled along the body's axes, not the shape's.

## Queries and layers

| | In the match |
|---|---|
| `intersect_shape`'s `max_results` | Isn't applied. You get every body met |
| `shape`, `rid` and `collider_id` of its result | Not supported |
| `collide_shape`, `get_rest_info`, a query's `margin` | Not supported |
| `cast_motion`'s two fractions | Are the same: where the shape first touches. Godot's safe fraction is a little shorter |
| A query's fields | Are read when it is cast. One you set after a cast counts for the next |
| A layer you read | Is a 32-bit `int`, so layer 32 doesn't fit |
| Code changes a body's layer | The body's second shapes keep the scene's layer |
| A character's casts | Use the mask from its scene, not one your code set since |

## Joints

* **A slider doesn't turn about its axis.**
* **A `Generic6DOFJoint3D` can't both move and turn** on its free axes.
* **These settings aren't read:** a cone-twist's Bias, Softness and Relaxation, and the ERP, restitution and damping of a 6DOF's limits. The match's joints have their own softness.
* **A hinge motor's Max Impulse** is the most torque it gives.
{% endtab %}
{% tab title="Unreal" %}
## The differences you may notice

* **Chaos doesn't move a simulated body.** Its materials' combine modes, Raise Mass to Power and sub-stepping aren't there.
* **A body weighs its size times its density.** An impulse copied from another project may need another number, the Purr Body's **Mass**, or `bVelChange`.
* **An Actor with a Purr Body needs simple collision.** It doesn't collide by a mesh's triangles. A simulated Actor with no Purr Body does, but it doesn't carry what stands on it.
* **A mesh with both simple and complex collision** is met by the simple one, by traces too.
* **Two triggers don't sense each other.**
* **A trace that starts inside a shape** passes it by.
* **You change a body's collision responses on its Purr Body**, for all its components at once.
* **Soft limits** of a Physics Constraint are hard ones.
* **Physical materials painted on a Landscape** aren't used.
{% endtab %}
{% endtabs %}

## Next

* [Physics](README.md): the overview.
* [2D physics differences](../physics-2d/differences.md): if your game is 2D.
