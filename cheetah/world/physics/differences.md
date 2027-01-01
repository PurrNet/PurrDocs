---
description: Every known way the match's 3D physics behaves differently from Unity's, Godot's and Unreal's.
---

# Differences from your engine

Look here when a body behaves differently from what you know. Cheetah's 3D physics is Box3D, set up to behave as your engine's does. These are the known differences.

{% tabs %}
{% tab title="Three.js" %}
Three.js has no physics engine, so there is nothing to compare. The other pages in this section describe how the physics works.
{% endtab %}
{% tab title="Unity" %}
## What isn't supported

* One collider's own **Include Layers** and **Exclude Layers**. Use the [layer matrix](layers.md) instead.
* Friction and bounce combine modes, and Static Friction.
* The inertia tensor.
* `OnControllerColliderHit`, a collider's `bounds`, and `MeshCollider.sharedMesh` in simulated code.
* A terrain's trees.
* Adding a `PurrConfigurableJoint` from code, and a joint field filled in the Inspector. See [3D joints](joints/details.md#not-available).
* Touch messages for a script that you add from code to a child collider's object.

## Timing and settings

| What | In Cheetah |
|---|---|
| The physics step | One per tick, at [the match's tick rate](../../multiplayer/settings.md#the-tick-rate), not at the **Fixed Timestep** |
| A method that pushes a body or asks `Physics` | Runs before the step, as `FixedUpdate` does |
| A method that only reads its `PurrRigidbody` | Runs after the step, so it sees where the step moved it |
| **Queries Hit Triggers** | Isn't used. Pass `QueryTriggerInteraction.Ignore` to a query instead |

## Moving bodies

| What | In Unity | In Cheetah |
|---|---|---|
| `AddForce` with `Acceleration` or `VelocityChange` | Changes the velocity in the step | Changes the velocity right away. For a speed limit, clamp the velocity before the push |
| `linearVelocity` of a kinematic body | Does nothing | Moves the body |
| **Freeze Rotation** | Locks the object's own axes | Locks the world's axes. For a barrel that lies on its side, pick the axes by how it lies in the world |
| Friction of two materials (0.3 and 0.6) | The average (0.45) | The square root of both multiplied (0.42) |
| Bounce of two materials (0.8 and 0) | The average (0.4) | The higher of the two (0.8). For Unity's bounce, halve the ball's **Bounciness** |
| Resting on a mesh or a terrain | | 5 millimeters higher |
| A **Convex** crate that falls onto a floor | Rests right below | Rests about 9 millimeters to the side |
| Rolling down a mesh or a terrain | | Within 1 percent of Unity's time |
| `FindObjectsByType<PurrRigidbody>` | In no fixed order | In the same order on every machine |

## Queries

| What | In Unity | In Cheetah |
|---|---|---|
| A query without a distance | Endless | 10 kilometers |
| Where a cast stops | At the touch | Within 5 millimeters of it. Up to 3 centimeters off when it grazes a surface |
| The `All` forms | In no fixed order | Nearest first |
| An overlap of a body with three colliders | Three results | One result |
| A query in the first tick | Finds the scene | Finds nothing |
| A body that your code moved or spawned this tick | | Is found at its new place from the next tick on |

## Characters

| What | In Unity | In Cheetah |
|---|---|---|
| Walls, slopes and steps it can climb | | The same, within 0.1 millimeters |
| At the foot of a slope that is too steep | Stops at the slope | Stops about 4 centimeters earlier, at its **Skin Width** |
| Walking off a ledge 2 meters high | | Lands one tick later |
| Two characters that move in the same tick | The second sees where the first moved | Both see the last step, so their order doesn't matter |
| `Move` in the first tick | Stops at the floor | Touches nothing, so a character can drop by about a centimeter |
| `transform.position = spawn` | Needs `Physics.SyncTransforms()` | Works directly |

## Touches

| What | In Unity | In Cheetah |
|---|---|---|
| A trigger inside another trigger | They touch, if one has a `Rigidbody` | They never touch |
| A trigger without a body, and the level | Don't touch | Touch |
| Entering and leaving a trigger | | Reported one step earlier |
| A fast body that leaves a trigger | | Reported a tick or two later |
| The order of messages in a tick | The child collider's object first | The body's object first |
| `relativeVelocity` against a walking `CharacterController` | Counts its speed before 6000.3 | Counts it as standing still, as Unity 6000.3 and later |
| A tag set in `Awake` | Is there right away | Is there from `Start` on |

## Joints

| What | In Unity | In Cheetah |
|---|---|---|
| **Break Force** and **Break Torque** | Work from the first step | Work from the sixth step, once the joint has settled |
| A `PurrSpringJoint` with a weight on it | | Hangs a few millimeters lower, and pulls about 20 percent harder at the start |
| A spring joint shorter than **Min Distance** | Pushes | Doesn't push |
| **Swing 1** and **Swing 2 Limit** of a character joint | Two limits | One limit for both, 90 degrees at most |
| A hinge's limits | | 178 degrees at most. A `min` above the `max` moves the `max` |
| A motor much stronger than it needs to be | | Can push a hinge a few degrees past its limit |
| The other body is destroyed | The joint stays, held to the world | The joint is destroyed too |
| One of the bodies is turned off and on again | The joint lets go, or holds from the new place | The joint pulls the body back to where it held it |
| `AddComponent` of a joint on an object without a body | Adds a body | Returns `null` |
| **Anchor** of a joint added in code | Can be anywhere on the object | At the object's position |
| `connectedAnchor`, with **Auto Configure** on | Is overwritten | Moves the joint |
| A prefab with a joint to the world, spawned turned | | Is turned back by the joint. Spawn it unturned |

## Cars

| What | In Unity | In Cheetah |
|---|---|---|
| A parked car | | Sleeps, and stays where it is on a slope |
| `hit.force` of a car at rest | About a quarter less than its weight | Its weight |
| The same drive with the same input | | Ends within 3 percent of Unity's |
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Bodies and shapes

| What | In Godot | In Cheetah |
|---|---|---|
| Friction and bounce of two bodies | | Friction is the square root of both multiplied, and bounce the higher of the two. **Rough** and **Absorbent** do nothing |
| A cylinder | Round | Has 32 flat sides |
| A concave shape or a height map | On any body | Only on a static body |
| A turned shape on a body with uneven scale | | Is scaled along the body's axes |

## Queries and layers

| What | In Godot | In Cheetah |
|---|---|---|
| `max_results` of `intersect_shape` | Limits the results | Does nothing. You get every body |
| `shape`, `rid` and `collider_id` of a result | | Not available |
| `collide_shape`, `get_rest_info`, `margin` | | Not available |
| The two fractions of `cast_motion` | The first is a little shorter | Are the same |
| A query's field that you set after the cast | | Counts from the next cast |
| Collision layer 32 | | Doesn't fit in the `int` you read |

## Joints

| What | In Godot | In Cheetah |
|---|---|---|
| A slider | Can turn about its axis | Never turns |
| A `Generic6DOFJoint3D` | Can move and turn | Moves or turns. See [its axes](joints/details.md#set-up-a-generic6dofjoint3d) |
| **Bias**, **Softness** and **Relaxation** of a cone twist | | Do nothing |
| **ERP**, **Restitution** and **Damping** of a 6DOF's limits | | Do nothing |
| **Max Impulse** of a hinge motor | An impulse | The most torque it uses |

## Cars

| What | In Godot | In Cheetah |
|---|---|---|
| A parked car on a slope | Creeps down | Stays where it is |
| An engine force that your code sets | Counts from the next step | Counts in this tick |
| The same drive with the same input | | Ends within 10 centimeters of Godot's after 20 meters |

## Good to know

* **The Remote tree shows each `RigidBody3D` frozen.** The match moves the node, not Godot's physics.
* **A character can get stuck in the floor** if it starts inside it. See [Place characters safely](character/details.md#place-characters-safely).
{% endtab %}
{% tab title="Unreal" %}
| What | In Unreal | In Cheetah |
|---|---|---|
| Friction and bounce **Combine Modes** | Used | Not used |
| **Raise Mass To Power**, sub-stepping | Used | Not used. A body weighs its size times its density, so an impulse from another project may need a new number |
| The collision of an Actor with a Purr Body | Simple or complex | Simple only |
| A mesh with simple and complex collision | A trace can ask for either | The simple one is used, by traces too |
| A lift without a Purr Body | Carries what stands on it | Needs simple collision to carry anything |
| A trigger inside another trigger | They overlap | They never overlap |
| A trace that starts inside a shape | Can report it | Passes it by |
| A body's collision responses | Set per component | Set on the Purr Body, for all components together |
| **Soft limits** of a Physics Constraint | Soft | Hard |
| Physical materials painted on a Landscape | Used | Not used |
| Chaos Vehicles, `ACharacter` | | Not simulated. Use [Purr Car](cars.md) and [Purr Character Movement](character.md) |
{% endtab %}
{% endtabs %}

## Next

* [Physics](README.md): bodies that move the same on every machine.
* [Differences in 2D physics](../physics-2d/differences.md): where the match behaves differently.
