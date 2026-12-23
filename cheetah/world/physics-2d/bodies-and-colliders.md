---
description: Which 2D bodies and collider shapes the match has, what the build takes from your scene, and changing a collider from code.
---

# Bodies and colliders

As in [3D](../physics/bodies-and-colliders.md), a body is **dynamic** (gravity and pushes move it), **kinematic**
(only your code moves it, and it pushes dynamic bodies) or **static** (scenery). Its colliders give it its shape, and a
collider can be a **trigger** that bodies pass through. 2D's shapes are boxes, circles, capsules, polygons and edges,
and 2D bodies move in x and y and turn about z.

This page covers how you add 2D bodies in your engine and exactly what the build takes from your scene. The jumper on
the [2D physics overview](README.md#a-jumper) is a complete example.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

## Adding a body

{% tabs %}
{% tab title="Unity" %}
### The match's body: `PurrRigidbody2D`

Add **Add Component > PurrNet Cheetah > Purr Rigidbody 2D** beside Unity's 2D colliders. It has the fields of Unity's
`Rigidbody2D` in the Inspector and its members in code. The object has no body in Unity's own 2D physics: nothing of
Unity's moves it, and the match's physics does.

The package's joints are named the same way, with Purr before Unity's name, and each has the fields of Unity's:
`PurrHingeJoint2D`, `PurrFixedJoint2D`, `PurrDistanceJoint2D`, `PurrSpringJoint2D`, `PurrSliderJoint2D`,
`PurrWheelJoint2D` and `PurrFrictionJoint2D` ([Joints](joints.md)).

### Setting up from an editor script

In an editor script, add the simulated script and the collider first. A required component may already have appeared
on the object, so reuse it before setting its fields, and do the same for any joint you configure:

```csharp
// go is the GameObject being prepared for the scene or prefab.
var body = go.GetComponent<PurrRigidbody2D>();
if (body == null) body = go.AddComponent<PurrRigidbody2D>();
body.gravityScale = 0f;
```

If setup fails with a null reference after `AddComponent`, look for Unity's preceding "already added" message. A
second attempt to add the same body can return null.

### Converting objects made with Unity's own physics

A right-click converts Unity's own bodies and joints:

- **On the object in the Hierarchy, PurrNet Cheetah > Make Bodies Simulated** converts the selected objects and
  everything under them.
- **On the `Rigidbody2D` or the joint itself in the Inspector, Make Simulated (PurrRigidbody2D)**, (PurrHingeJoint2D)
  and so on converts that object alone.

Each Unity `Rigidbody2D` and 2D joint becomes the package's component of the same name with its values, and so do the
bodies a joint holds. Undo brings them back. What the conversion leaves alone, and the editor script form, are the same
as [in 3D](../physics/bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics).

### Unity's own `Rigidbody2D` stays Unity's

An object with a Unity `Rigidbody2D`, and everything under it, stays with Unity's 2D physics: the match has no body
for it and none of its colliders. Use it for what only this machine shows (debris, a ragdoll after death). Unity's own
2D joints hold Unity's own bodies and aren't read.

The build stays quiet about a Unity `Rigidbody2D`, except where it surely isn't meant:

| You have | The build says |
|---|---|
| A `Rigidbody2D` and a `PurrRigidbody2D` on one object | A warning: Unity's physics moves the `Rigidbody2D`, so the object's physics stays Unity's own and the `PurrRigidbody2D` is left out of the match. Remove the `Rigidbody2D` for the match to have the body, or the `PurrRigidbody2D` to keep it Unity's |
| A Dynamic `Rigidbody2D` on an object the match places (one with a `PurrEntity` or a simulated class) | A warning: Unity's physics and the match would both move it. Convert it to a `PurrRigidbody2D` (the right-click above), or, to keep the `Rigidbody2D` for something only shown, make it Kinematic (its **Body Type**) |
| A simulated class whose code reaches its body, on an object whose body (or one above it) is Unity's own | An error, naming the object and the right-click above |

`UnityOnlyPhysics` keeps an object's colliders, and those under it, Unity's own even where it has no such body.
{% endtab %}
{% tab title="Godot" %}
Choose the script base by how the object moves and which signals it needs:

| Script base | Move it in a simulated tick | `body_entered` and `body_exited` |
|---|---|---|
| `SimulatedRigidBody2D` | Set `linear_velocity` or `angular_velocity`, or push it with `apply_central_impulse()` | Yes |
| `SimulatedAnimatableBody2D` | Set `position` and `rotation` | No |
| `SimulatedCharacterBody2D` | Set `velocity` and call `move_and_slide()` | No. Inspect slide collisions after the move |
| `SimulatedArea2D` | Set `position` to move the detection zone | Yes |

For a pinball flipper, change the animatable body's `rotation` each tick: its moving shape can push the ball. To give
the ball an extra kick, connect `body_entered` on the rigid ball and apply the impulse there when the other body is a
flipper.

{% hint style="warning" %}
A `SimulatedRigidBody2D` uses the Inspector's **Mass** in physics, but unlike a `SimulatedRigidBody3D`, its simulated
methods can't read `mass` or `self.mass` (PGD0018). To compute a force from an acceleration, declare
`@export var pod_mass := 1.5` and use `apply_central_force(accel * pod_mass)`. Set **Mass** to 1.5 too. The two values
are independent, so update both when you tune the body.
{% endhint %}
{% endtab %}
{% tab title="Godot C#" %}
Extend `SimulatedRigidBody2D` for a body that responds to impulses, `SimulatedAnimatableBody2D` for one you move by
setting its position and rotation, `SimulatedCharacterBody2D` for a character ([Characters](character.md)), or
`SimulatedArea2D` for a trigger. Add `CollisionShape2D` or `CollisionPolygon2D` children and set up the Inspector as
usual.
{% endtab %}
{% tab title="Three.js" %}
A `Physics2D.Body` has:

- `type`, `position`, `angle` (radians), `velocity` and `spin`;
- `impulse` and `turn` (an angular impulse), given in this tick's step;
- `gravityScale`, `linearDamping`, `angularDamping`, `fixedRotation`, `lockPositionX` and `lockPositionY`;
- `bullet`, `asleep`, `sleepSpeed`, `paused` (out of the physics) and `rewind`;
- `layer`, `mask` and `group` ([Layers](layers.md)).

Its colliders are `BoxCollider` (`size`, `offset`), `CircleCollider` (`radius`, `offset`), `CapsuleCollider` (the
middles of its two circles, `a` and `b`, and `radius`), `PolygonCollider` (convex `points`, a rounding `radius`),
`SegmentCollider` (`a`, `b`), `ChainCollider` (`points`, `loop`) and `TilemapCollider`. Each has `density`, `friction`,
`bounce` and `trigger`; a segment, a chain and a tilemap have no density.

### Tilemaps

`Physics2D.TilemapCollider` is a level of square tiles. Cell `(col, row)` is `solid[row * columns + col]`, with its
lowest corner at `offset + (col, row) * tileSize`. The build merges the solid cells into as few boxes as it can, so a
level of a thousand tiles is a handful of shapes.
{% endtab %}
{% endtabs %}

## What the build takes from your scene

{% tabs %}
{% tab title="Unity" %}
| In Unity | In the match |
|---|---|
| An object with a `PurrRigidbody2D` | An entity with a body, of its **Body Type**: dynamic, kinematic or static |
| A Unity `Rigidbody2D`, its colliders and everything under it | Nothing: Unity's 2D physics has them (above) |
| **Simulated** off | A body out of the physics, as Unity's: nothing meets it, no query finds it, nothing moves it. Its code can put it back in (`rb.simulated = true;`) |
| **Gravity Scale** | The same |
| **Linear Damping** and **Angular Damping** (Linear Drag and Angular Drag before Unity 6) | The same damping |
| **Sleeping Mode** | Never Sleep: the body never sleeps. Start Asleep: it starts asleep |
| **Collision Detection** Continuous | A bullet: swept against every body. A Discrete body is swept against scenery all the same ([differences](differences.md)) |
| **Constraints**: Freeze Position X, Y | The body doesn't move along that axis, whatever pushes it |
| **Constraints**: Freeze Rotation | The body doesn't turn |
| **Use Auto Mass** on, and each collider's **Density** | The same densities: the body weighs what Unity weighs it, and turns as its colliders make it |
| **Mass** (Use Auto Mass off) | The same mass, spread over the colliders by their densities as Unity spreads it, so the body turns as in Unity |
| `BoxCollider2D` | A box, with its **Offset** and **Size**, sized by the object's scale. Turned against its body, or with an **Edge Radius**, it is a four-cornered polygon, rounded by the radius |
| `CircleCollider2D` | A circle, its **Radius** scaled by the larger of the object's x and y scale |
| `CapsuleCollider2D` (Vertical or Horizontal) | A capsule, its **Size** scaled by the object's scale. One no longer than it is wide is a circle, as in Unity |
| `PolygonCollider2D` | Its paths, with its **Offset** and the object's scale and turn, cut into convex pieces of up to eight corners, as Unity cuts them: a path inside another is a hole, a path inside a hole an island. Each piece is one more part of the body |
| `EdgeCollider2D` | A segment from each point to the next, solid from both sides, as Unity's. With an **Edge Radius**, a capsule of that radius on each. It weighs nothing, as in Unity |
| A **Physics Material 2D**, the collider's, or else its `PurrRigidbody2D`'s | Its **Friction** and **Bounciness**. Two colliders mix as Unity's defaults have them: friction as **Mean** (the square root of the two multiplied), bounciness as **Maximum** (the larger) |
| Several colliders of one kind on an object | Each one: the first in the Inspector is the object's, and each one after it is one more part of the body |
| **Is Trigger** | A sensor: bodies pass through it. Beside a solid collider it weighs nothing, as in Unity |
| A collider on a child of a `PurrRigidbody2D`'s object, at any depth | A part of that body, placed and turned as the child and the objects in between put it |
| A collider with no `PurrRigidbody2D` on or above it | Scenery: a static body. Where your code moves its object (`transform.position += ...`, `transform.rotation = ...`), the body goes where the Transform is at each step, as Unity moves the collider: what rests on it is woken, pushed up or left to fall after it, and isn't carried along, as in Unity. A static `PurrRigidbody2D` goes where its Transform goes too, and where your code sets its `position` or `rotation`, its Transform goes there |
| A `TilemapCollider2D` or `CompositeCollider2D` of a scene | Its shapes, exported by the editor as it builds the game |
| **Fixed Timestep** (Project Settings > Time) | Nothing: it only affects Unity's own physics. The match steps at [its tick rate](../../multiplayer/settings.md#the-tick-rate) |
| **Gravity** and **Bounce Threshold** (Project Settings > Physics 2D) | The same, set as the match starts |
| The object's **Layer**, and Physics 2D's **Layer Collision Matrix** | The same: each collider meets what its layer's row meets ([Layers](layers.md)) |
| `PurrHingeJoint2D`, `PurrDistanceJoint2D`, `PurrSpringJoint2D`, `PurrFixedJoint2D`, `PurrSliderJoint2D`, `PurrWheelJoint2D`, `PurrFrictionJoint2D` | The same joint, between the same bodies or the body and the world ([Joints](joints.md)) |

A few more rules:

- A collider with no material, of its own or its `PurrRigidbody2D`'s, has Unity's default: a friction of 0.4 and no
  bounce.
- A body moves in x and y and turns about z. Its object's z stays where you put it.
- An inactive object and a disabled collider are left out, and a body that isn't **Simulated** is out of the physics
  until its code puts it back in.
- An object with `UnityOnlyPhysics` or a Unity `Rigidbody2D`, and everything under it, stays Unity's.

### Not carried yet

These are reported as a warning on the object when the game is built, and the rest of the game still builds and
plays. In each case, putting `UnityOnlyPhysics` on the object keeps its physics Unity's own instead.

| You have | What happens, and what to do |
|---|---|
| `CustomCollider2D` | Left out of the match. Use `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D` and `EdgeCollider2D` in its place |
| A `TilemapCollider2D` or `CompositeCollider2D` in a prefab | Left out of the match: the editor only exports the shapes of a scene's own. Put the object in the scene itself |
| A `CompositeCollider2D` whose `Rigidbody2D` is Kinematic or Dynamic | The object stays with Unity's physics. Set its Body Type to Static for a level the match has |
| A joint's **Break Action** set to Ignore or Callback Only | It never breaks. (`Destroy` and `Disable` break as in Unity; `OnJointBreak2D` isn't carried yet) |
| A `PurrHingeJoint2D`'s **Angle Limits** past 178 degrees either way | Held to 178: the match's hinge limits stay within a half turn |
| A joint whose **Connected Rigid Body** is kept by UnityOnlyPhysics, or is inactive, not **Simulated**, the joint's own, or in another scene or prefab | The bodies aren't joined. Put UnityOnlyPhysics on both, or connect it to a body of the match in the same file |
| A `TargetJoint2D` | Nothing pulls the body to its Target. Instead, in a `[Simulate]` method: `rb.AddForce((target - rb.position) * pull - rb.linearVelocity * damping)` |
| A `RelativeJoint2D` | The two bodies aren't held at their offset. Use a `PurrFixedJoint2D`, whose **Frequency** holds their turn softly |
| A `PlatformEffector2D`'s **Use One Way Grouping** | Each collider of a body passing through is let through by its own touch, so one can be held while another passes. Turn it off, or give each body that passes through one collider |
| A `PlatformEffector2D`'s **Collider Mask** that leaves out a layer its colliders meet | A body on any layer they meet is let through from below. Set it to Everything, or turn off **Use Collider Mask** |
| A `SurfaceEffector2D`, `AreaEffector2D`, `BuoyancyEffector2D` or `PointEffector2D` | It does nothing to the bodies it touches. Instead, give the object a class that adds `other.gameObject` to a `List<GameObject>` in `OnTriggerEnter2D` (for a surface, `collision.gameObject` in `OnCollisionEnter2D`), removes it in the Exit message, and in a `[Simulate]` method pushes each one's `PurrRigidbody2D` (`var rb = go.GetComponent<PurrRigidbody2D>();` then `rb.AddForce(...)`; a surface sets its `linearVelocity` along it) |
| A Physics Material 2D whose **Friction Combine** isn't Mean, or whose **Bounce Combine** isn't Maximum | The pair mixes as Mean and Maximum. Set them that way to match what the match does |
| A Physics Material 2D that isn't in the project (a package's) | The collider behaves as one with no material |
| A `PolygonCollider2D` whose path crosses itself or another | It's cut into convex pieces as far as possible, and some of what it fills may be left out. Make each path one that crosses no path |
| A `PolygonCollider2D` no wider anywhere than a centimeter | Box2D makes nothing of it, so it's left out. Give it a path around some room |
| An `EdgeCollider2D`'s **Use Adjacent Start Point** or **End Point** | Not read: a body sliding off an end can catch on its corner. Turn them off |
| **Layer Overrides** (Include and Exclude Layers), on a collider or a `PurrRigidbody2D` | It meets what its layer's row of the Layer Collision Matrix says. Set both to Nothing, and put the object on a layer that meets what it should |
| **Use Full Kinematic Contacts** | The kinematic body meets dynamic bodies only. Turn it off |
| A dynamic `PurrRigidbody2D` with no collider the match has | Box2D gives it no mass: it doesn't fall, and nothing bumps into it. Give it a box, circle, capsule or polygon collider (a trigger, if nothing should bump into it), or make it Kinematic |
| A dynamic `PurrRigidbody2D` whose colliders are all `EdgeCollider2D`s | Edges weigh nothing, so Box2D gives it no mass and it doesn't fall, where Unity's falls by its **Mass**. Give it a box, circle, capsule or polygon collider too, or make it Kinematic |
| A `PurrRigidbody2D` on an object turned about X or Y | It starts where Unity has it, and as it moves its object shows only its turn about z. Flip its sprite (the `SpriteRenderer`'s Flip) or a child object rather than turn the body's |

{% hint style="info" %}
Each tile of a `TilemapCollider2D` with no `CompositeCollider2D` is its own polygon, so a sharp `BoxCollider2D` (an
**Edge Radius** of 0) sliding flat across the tiles can catch on the seams between them. Add a `CompositeCollider2D` to
the tilemap, or give what slides a small **Edge Radius**, a `CircleCollider2D` or a `CapsuleCollider2D`.
{% endhint %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
| In Godot | In the match |
|---|---|
| A script that extends `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D`, `SimulatedCharacterBody2D`, `SimulatedArea2D` | A dynamic body, a kinematic one, a character ([Characters](character.md)), a trigger |
| `RigidBody2D`, `AnimatableBody2D`, `StaticBody2D` with no script; a frozen `RigidBody2D` | Dynamic, kinematic, static; static or kinematic by its **Freeze Mode**. One that moves is shown by its node |
| `RectangleShape2D`, `CircleShape2D`, `CapsuleShape2D` | A box, a circle, a capsule |
| `ConvexPolygonShape2D`, `CollisionPolygon2D` in Solids mode | A polygon: a concave outline is cut into convex pieces, each over 8 points becoming a fan of polygons |
| `ConcavePolygonShape2D`, `SegmentShape2D`, `CollisionPolygon2D` in Segments mode | A segment each, the last back to the first for a polygon's outline |
| A second shape of a kind | One more part of the body |
| The node's scale and the shape's | Baked into the points: a box's size by each axis, a circle's radius by the larger, a capsule's by x |
| The body's **Mass** | Spread over its solid shapes by their area |
| **Linear** and **Angular Damp**, Combine or Replace | The project's default (0.1 and 1) plus the body's, or the body's alone |
| **Linear** and **Angular Velocity**, **Gravity Scale**, **Lock Rotation**, **Continuous CD**, **Can Sleep** off, **Sleeping** | What it starts at, the same scale, no turn, swept against every body, never sleeps, starts asleep |
| A `PhysicsMaterial`'s **Friction** and **Bounce** (with none, a friction of 1) | The same, on each shape |
| A `TileMapLayer` whose TileSet has a physics layer | A static body of that layer and mask. Tiles whose one polygon is the whole square are merged into as few boxes as rows and columns allow; every other tile's polygons are their own, turned and flipped as the cell is |
| **One Way Collision**, on a shape or a tile's polygon | A one-way shape ([One-way platforms](one-way-platforms.md)) |
| **Collision Layer** and **Collision Mask** | The same, met by Godot's rule, as in [3D](../physics/layers.md) |

**Refused, each with what to do:**

- A `WorldBoundaryShape2D` (PGD0087: a floor as wide as the level does the same job), or a `SeparationRayShape2D`.
- A body's own center of mass (Custom) or inertia (PGD0092).
- A force or impulse on another class, or with arguments that aren't Godot's (PGD0094).
- `rotation_degrees`, `transform` or `scale` of a body, and a character's `linear_velocity` (PGD0015).
- A joint of another class, a spring with no stiffness, or a spring between bodies none of which moves (PGD0075).
- A joint whose Node A or B isn't a body (PGD0076).
- A 3D query or shape in a 2D game (PGD0077, PGD0089).
- A game with both 2D and 3D bodies (PGD0091; PGC0002 in C#).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Turning a collider off, or making it a trigger

An object's own code turns its collider off and on as in Unity, and reads whether it is on:

```csharp
public class Enemy2D : SimulatedIdentity
{
    public void Die()
    {
        GetComponent<Collider2D>().enabled = false;
    }

    public void Open()
    {
        GetComponent<Collider2D>().isTrigger = true;
    }
}
```

While it is off, nothing meets it and no query finds it: it falls through the floor, its touches end (with their
`OnCollisionExit2D`), and a body asleep on it wakes. When it is on again, it meets what its layer meets, the layer it
has then.

- `collider.enabled` reads whether it is on, of any `Collider2D`: its own, a field's, one a query or a touch gave.
- `GetComponent<Collider2D>()` is the object's collider whatever its kind, and `null` where it has none. A field that
  keeps it (`Collider2D own; void Awake() { own = GetComponent<Collider2D>(); }`) is it, as a `PurrRigidbody2D` field
  is.
- A collider that is off in the scene, on an object whose code turns it, starts off.
- The collider turned is the object's first in the Inspector, the one `GetComponent<Collider2D>()` gives. With the
  runner's Physics Mirror on, Unity's own collider on the object follows it, so a plain script's `Physics2D.Raycast`
  misses it while it is off.

An object makes its collider a trigger, or solid, the same way (`Open`, above), and any code can read whether a collider
is a trigger, and its friction and bounciness. A trigger is passed through and hears `OnTriggerEnter2D` and
`OnTriggerExit2D`. Made solid, it pushes out what is inside it.

A touch carries on through the change, as Unity's does. A box resting on a floor that becomes a trigger hears nothing
then, falls, and hears `OnTriggerExit2D` when it is out of it. A trigger made solid around a box hears no
`OnCollisionEnter2D`, and pushes the box out.

`collider.friction` and `bounciness` are the collider's material's, or else its body's, or else Unity's default (0.4
and 0).

| You write | Instead |
|---|---|
| `other.GetComponent<Collider2D>().enabled = false` or `.isTrigger = true`, another object's (PCS0533) | Change it in a method of that object's class, and call that: `other.GetComponent<Enemy>().Die()` |
| `GetComponent<BoxCollider2D>()` and the other kinds (PCS0510) | `GetComponent<Collider2D>()` |
| `TryGetComponent(out Collider2D c)` (PCS0504) | `var c = GetComponent<Collider2D>(); if (c != null) ...` |
| An object whose code turns its collider off or makes it a trigger, with a collider of another kind beside it (an error when the game is built) | Put the other collider on a child object, which has a switch of its own: changing one would change both |
| ...whose collider is a `PolygonCollider2D` cut into pieces, or an `EdgeCollider2D` of more than two points (an error when the game is built) | A convex polygon of at most 8 points, an edge of two, or a `BoxCollider2D` |

## A collider's material and offset

An object's code can also give its collider another material, and move it on its body:

```csharp
public class Skater : SimulatedIdentity
{
    public PhysicsMaterial2D ice, rubber;

    public void Land(bool onIce)
    {
        var own = GetComponent<Collider2D>();
        own.sharedMaterial = onIce ? ice : new PhysicsMaterial2D { friction = 1 };
        own.offset = new Vector2(0, -0.25f);
    }
}
```

- A `PhysicsMaterial2D` field holds the **Friction** and **Bounciness** of the material the Inspector gives it, or
  Unity's default (0.4 and 0) where it gives none. `new PhysicsMaterial2D { friction = 0, bounciness = 1 }` makes one.
- A collider given a material meets others with it from the next step, mixed as above, and any code reads
  `collider.sharedMaterial` and its `friction` and `bounciness`.
- An offset moves the collider on its body from the next step, through its object's scale and turn. What it touches
  and the body's center of mass follow, as in Unity, and its mass stays.
- As in Unity, a material made with a friction or a bounciness that is not a number, or is infinite, keeps the new
  material's own (0.4 and 0); one below 0 is 0, and one over 100,000 is 100,000. Unity logs an error for the first
  case, and the match logs nothing.
- An offset that is not a number is 0, and one past a million either way is a million.

| You write | Instead |
|---|---|
| `ice.friction = 0;`, a material's friction or bounciness set (PCS0533) | In Unity this changes every collider that has the material. Give the collider one made where it's set: `own.sharedMaterial = new PhysicsMaterial2D { friction = 0, bounciness = ice.bounciness };` |
| `ice = rubber;`, a material field set (PCS0533) | Keep the materials in fields the Inspector sets, and give the collider the one it needs |
| `own.sharedMaterial = null;` (PCS0533) | `new PhysicsMaterial2D()`, Unity's default |
| A `frictionCombine` other than Mean or a `bounceCombine` other than Maximum (PCS0533) | Leave them out: every two colliders mix as Mean and Maximum |
| Another object's collider's material or offset (PCS0533) | Change it in a method of that object's class, and call that |
| `own.offset += v;`, or an offset set inside an expression (PCS0533) | `own.offset = own.offset + v;` on a line of its own |

The object's collider is the one whose material and offset change, with the same two build errors as for turning it
off, above.
{% endtab %}
{% endtabs %}

## Next

- [Pushing and moving bodies](moving-bodies.md) to move what you set up.
- [One-way platforms](one-way-platforms.md) for platforms you jump up through.
- [Layers](layers.md) to choose which bodies meet.
