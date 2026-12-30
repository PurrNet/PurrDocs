---
description: Add 2D bodies, choose their shape, and change a collider while the game runs.
---

# Bodies and colliders

A *body* is what physics moves. Its *colliders* give it a shape. This page shows how to add both and change them.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Choose a kind of body

| Kind | What moves it | Use it for |
|---|---|---|
| **Dynamic** | Gravity and pushes | Crates, balls |
| **Kinematic** | Only your code. It pushes dynamic bodies | Lifts, moving platforms |
| **Static** | Nothing | Ground, walls |

A collider can also be a **trigger**: bodies pass through it, and you can tell when they do. Use one for a coin or a
goal.

## Add a body

{% tabs %}
{% tab title="Unity" %}
1. Add a 2D collider to the object, such as a `BoxCollider2D`.
2. Choose **Add Component > PurrNet Cheetah > Purr Rigidbody 2D**.
3. Set its **Body Type**.

`PurrRigidbody2D` has the fields of Unity's `Rigidbody2D` in the Inspector and its members in code. The match's physics
moves it, and Unity's doesn't.

For static scenery, add only the collider. It needs no `PurrRigidbody2D`.
{% endtab %}
{% tab title="Godot" %}
Attach a script that extends one of these, and add `CollisionShape2D` or `CollisionPolygon2D` children:

| Script base | Move it in a simulated tick | `body_entered` and `body_exited` |
|---|---|---|
| `SimulatedRigidBody2D` | Set `linear_velocity` or `angular_velocity`, or push it with `apply_central_impulse()` | Yes |
| `SimulatedAnimatableBody2D` | Set `position` and `rotation` | No |
| `SimulatedCharacterBody2D` | Set `velocity` and call `move_and_slide()` | No. Inspect slide collisions after the move |
| `SimulatedArea2D` | Set `position` to move the detection zone | Yes |

Simulated code is part of the match and runs the same on every machine. A *tick* is a fixed step of the match's time.

For static scenery, use a `StaticBody2D` or a `TileMapLayer` with no script.

**A pinball flipper:** use an animatable body and change its `rotation` each tick. Its moving shape can push the ball. To
give the ball an extra kick, connect `body_entered` on the ball, and apply the impulse there when the other body is a
flipper.

{% hint style="warning" %}
Simulated methods of a `SimulatedRigidBody2D` can't read `mass` or `self.mass` (PGD0018), though a
`SimulatedRigidBody3D`'s can. Physics still uses the Inspector's **Mass**.

To compute a force from an acceleration, declare `@export var pod_mass := 1.5` and use
`apply_central_force(accel * pod_mass)`. Set **Mass** to 1.5 too. The two values are independent, so change both when you
tune the body.
{% endhint %}
{% endtab %}
{% tab title="Godot C#" %}
Attach a script that extends one of these, and add `CollisionShape2D` or `CollisionPolygon2D` children:

| Script base | Use it for |
|---|---|
| `SimulatedRigidBody2D` | A body that responds to impulses |
| `SimulatedAnimatableBody2D` | A body you move by setting its position and rotation |
| `SimulatedCharacterBody2D` | A [character](character.md) |
| `SimulatedArea2D` | A trigger |

Set up the Inspector as usual. For static scenery, use a `StaticBody2D` or a `TileMapLayer` with no script.
{% endtab %}
{% tab title="Three.js" %}
Give an entity a `Physics2D.Body` and one or more colliders with `defineEntity`. The
[2D physics overview](README.md#make-a-body-that-falls-and-collides) has a complete example.

A `Physics2D.Body` has:

| Fields | What they do |
|---|---|
| `type`, `position`, `angle` (radians) | Its kind, and where it is |
| `velocity`, `spin` | How fast it moves and turns |
| `impulse`, `turn` (an angular impulse) | A push in this tick's step. A *tick* is a fixed step of the match's time |
| `gravityScale`, `linearDamping`, `angularDamping` | How gravity and damping act on it |
| `fixedRotation`, `lockPositionX`, `lockPositionY` | Stop it turning or moving along an axis |
| `paused` | Takes it out of the physics |
| `layer`, `mask`, `group` | What it meets ([Layers](layers.md)) |
| `bullet`, `asleep`, `sleepSpeed` | Fast bodies and sleep |
| `rewind` | Keeps its history for [lag compensation](hitting-what-a-player-saw.md) |

### Choose a collider

| Collider | Its shape |
|---|---|
| `BoxCollider` | `size`, `offset` |
| `CircleCollider` | `radius`, `offset` |
| `CapsuleCollider` | `a` and `b`, the middles of its two circles, and `radius` |
| `PolygonCollider` | Convex `points`, and a rounding `radius` |
| `SegmentCollider` | `a`, `b` |
| `ChainCollider` | `points`, `loop` |
| `TilemapCollider` | A grid of square tiles |

Each has `density`, `friction`, `bounce` and `trigger`. A segment, a chain and a tilemap have no density.

### Make a level from tiles

`Physics2D.TilemapCollider` is a level of square tiles.

- Cell `(col, row)` is `solid[row * columns + col]`.
- Its lowest corner is at `offset + (col, row) * tileSize`.
- The build merges the solid cells into as few boxes as it can. A level of a thousand tiles is a handful of shapes.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Convert objects that use Unity's physics

Right-click to turn Unity's `Rigidbody2D`s and 2D joints into the package's:

- **Many objects:** in the Hierarchy, choose **PurrNet Cheetah > Make Bodies Simulated**. It converts the selected
  objects and everything under them.
- **One component:** in the Inspector, right-click the `Rigidbody2D` or joint and choose **Make Simulated
  (PurrRigidbody2D)**, **(PurrHingeJoint2D)** and so on.

Each component becomes the package's component of the same name and keeps its values. The bodies a joint holds are
converted too. Undo brings the old ones back.

[The 3D page](../physics/bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics) lists what the
conversion leaves alone, and shows how to run it from an editor script.

## Turn a collider off, or make it a trigger

Set `enabled` or `isTrigger` in the object's own simulated code, as in Unity. Simulated code is part of the match and
runs the same on every machine.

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

**While a collider is off:**

- Nothing meets it and no query finds it, so the object falls through the floor.
- Its touches end, with their `OnCollisionExit2D`. A body asleep on it wakes.

When it is on again, it meets what its object's current layer meets.

**While a collider is a trigger,** bodies pass through it, and it hears `OnTriggerEnter2D` and `OnTriggerExit2D`. When you
make it solid again, it pushes out what is inside it.

To change another object's collider, call a method of that object's class: `other.GetComponent<Enemy>().Die()`.

## Change a collider's material or offset

Give the object's collider another material, or move it on its body:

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

- A `PhysicsMaterial2D` field holds the **Friction** and **Bounciness** of the material set in the Inspector.
- `new PhysicsMaterial2D { friction = 0, bounciness = 1 }` makes a new one.
- Both changes apply from the next step.
{% endtab %}
{% endtabs %}

## What the build takes from your scene

{% tabs %}
{% tab title="Unity" %}
### Bodies

| In Unity | In the match |
|---|---|
| An object with a `PurrRigidbody2D` | An entity with a body, of its **Body Type**: dynamic, kinematic or static |
| A Unity `Rigidbody2D`, its colliders and everything under it | Nothing: Unity's 2D physics has them ([below](#objects-that-keep-unitys-own-rigidbody2d)) |
| **Simulated** off | A body out of the physics, as Unity's: nothing meets it, no query finds it, nothing moves it. Its code can put it back in (`rb.simulated = true;`) |
| **Gravity Scale** | The same |
| **Linear Damping** and **Angular Damping** (Linear Drag and Angular Drag before Unity 6) | The same damping |
| **Sleeping Mode** | Never Sleep: the body never sleeps. Start Asleep: it starts asleep |
| **Collision Detection** Continuous | A bullet: swept against every body. A Discrete body is swept against scenery all the same ([differences](differences.md)) |
| **Constraints**: Freeze Position X, Y | The body doesn't move along that axis, whatever pushes it |
| **Constraints**: Freeze Rotation | The body doesn't turn |
| **Use Auto Mass** on, and each collider's **Density** | The same densities: the body weighs what Unity weighs it, and turns as its colliders make it |
| **Mass** (Use Auto Mass off) | The same mass, spread over the colliders by their densities as Unity spreads it, so the body turns as in Unity |
| `PurrHingeJoint2D` and the other package 2D joints | The same joint, between the same bodies or the body and the world ([Joints](joints.md)) |

### Colliders

| In Unity | In the match |
|---|---|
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

#### Tilemaps and composites

The match has the shapes of a `TilemapCollider2D` or `CompositeCollider2D` as they are when the game is built. Tiles that code changes during a match don't change them. Make each tile that can break or appear a prefab with a simulated class and a collider, and destroy or spawn it.

{% version range=">0.58.0" %}
They work in a scene and in a prefab.

To move an object with a `CompositeCollider2D`, [convert it](#convert-objects-that-use-unitys-physics). It gets a `PurrRigidbody2D`, and the match moves it as one body. Leave Unity's `Rigidbody2D` beside it: the composite requires one, and the match doesn't use it.
{% endversion %}

{% version range="<=0.58.0" %}
They work in a scene. In a prefab they are left out of the match, with a warning. A `CompositeCollider2D` whose `Rigidbody2D` is Kinematic or Dynamic stays with Unity's physics: set its **Body Type** to Static.
{% endversion %}

### Project settings

| In Unity | In the match |
|---|---|
| **Fixed Timestep** (Project Settings > Time) | Nothing: it only affects Unity's own physics. The match steps at [its tick rate](../../multiplayer/settings.md#the-tick-rate) |
| **Gravity** and **Bounce Threshold** (Project Settings > Physics 2D) | The same, set as the match starts |
| The object's **Layer**, and Physics 2D's **Layer Collision Matrix** | The same: each collider meets what its layer's row meets ([Layers](layers.md)) |

### Other rules

- A collider with no material, on itself or on its `PurrRigidbody2D`, has Unity's default: a friction of 0.4 and no
  bounce.
- A body moves in x and y and turns about z. Its object's z stays where you put it.
- Inactive objects and disabled colliders are left out. A disabled collider on an object whose code turns it on or off
  is kept, and starts off.
- `UnityOnlyPhysics` on an object keeps its colliders, and those under it, in Unity's physics only.

{% hint style="info" %}
**A box catches on tiles?** Each tile of a `TilemapCollider2D` is its own polygon. A sharp `BoxCollider2D` (an **Edge
Radius** of 0) sliding across them can catch on the seams. Add a `CompositeCollider2D` to the tilemap. Or give what
slides a small **Edge Radius**, a `CircleCollider2D` or a `CapsuleCollider2D`.
{% endhint %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
### Bodies

| In Godot | In the match |
|---|---|
| A script that extends `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D`, `SimulatedCharacterBody2D`, `SimulatedArea2D` | A dynamic body, a kinematic one, a character ([Characters](character.md)), a trigger |
| `RigidBody2D`, `AnimatableBody2D`, `StaticBody2D` with no script; a frozen `RigidBody2D` | Dynamic, kinematic, static; static or kinematic by its **Freeze Mode**. One that moves is shown by its node |
| The body's **Mass** | Spread over its solid shapes by their area |
| **Linear** and **Angular Damp**, Combine or Replace | The project's default (0.1 and 1) plus the body's, or the body's alone |
| **Linear** and **Angular Velocity**, **Gravity Scale**, **Lock Rotation**, **Continuous CD**, **Can Sleep** off, **Sleeping** | What it starts at, the same scale, no turn, swept against every body, never sleeps, starts asleep |
| **Collision Layer** and **Collision Mask** | The same, met by Godot's rule, as in [3D](../physics/layers.md) |

### Shapes

| In Godot | In the match |
|---|---|
| `RectangleShape2D`, `CircleShape2D`, `CapsuleShape2D` | A box, a circle, a capsule |
| `ConvexPolygonShape2D`, `CollisionPolygon2D` in Solids mode | A polygon: a concave outline is cut into convex pieces, each over 8 points becoming a fan of polygons |
| `ConcavePolygonShape2D`, `SegmentShape2D`, `CollisionPolygon2D` in Segments mode | A segment each, the last back to the first for a polygon's outline |
| A second shape of a kind | One more part of the body |
| The node's scale and the shape's | Baked into the points: a box's size by each axis, a circle's radius by the larger, a capsule's by x |
| A `PhysicsMaterial`'s **Friction** and **Bounce** (with none, a friction of 1) | The same, on each shape |
| A `TileMapLayer` whose TileSet has a physics layer | A static body of that layer and mask. Tiles whose one polygon is the whole square are merged into as few boxes as rows and columns allow; every other tile's polygons are their own, turned and flipped as the cell is |
| **One Way Collision**, on a shape or a tile's polygon | A one-way shape ([One-way platforms](one-way-platforms.md)) |

### If you get an error

| You used | What to do |
|---|---|
| A `WorldBoundaryShape2D` (PGD0087) | Use a floor as wide as the level |
| A `SeparationRayShape2D` | Use another shape |
| A body's own center of mass (Custom) or inertia (PGD0092) | Leave them out |
| A force or impulse on another class, or with arguments that aren't Godot's (PGD0094) | Push a rigid body, with Godot's arguments |
| `rotation_degrees`, `transform` or `scale` of a body (PGD0015) | Use `position` and `rotation` |
| A character's `linear_velocity` (PGD0015) | Use its `velocity` |
| A joint of another class, a spring with no stiffness, or a spring between bodies none of which moves (PGD0075) | See [Joints](joints.md) |
| A joint whose Node A or B isn't a body (PGD0076) | Set it to a body, or leave one empty |
| A 3D query or shape in a 2D game (PGD0077, PGD0089) | Use the 2D one |
| Both 2D and 3D bodies in one game (PGD0091; PGC0002 in C#) | Use one kind |
{% endtab %}
{% tab title="Three.js" %}
There is no scene to read. The bodies are the ones your code spawns.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Details

### Objects that keep Unity's own `Rigidbody2D`

An object with a Unity `Rigidbody2D`, and everything under it, stays with Unity's 2D physics. The match has no body for
it and none of its colliders. Use one for things only this machine shows, such as debris or a ragdoll after death.

Unity's own 2D joints hold Unity's own bodies, and the match doesn't read them.

The build says nothing about a Unity `Rigidbody2D`, except in these cases:

| You have | The build says |
|---|---|
| A `Rigidbody2D` and a `PurrRigidbody2D` on one object, without a [`CompositeCollider2D`](#tilemaps-and-composites) | A warning: Unity's physics moves the `Rigidbody2D`, so the object's physics stays Unity's own and the `PurrRigidbody2D` is left out of the match. Remove the `Rigidbody2D` for the match to have the body, or the `PurrRigidbody2D` to keep it Unity's |
| A Dynamic `Rigidbody2D` on an object the match places (one with a `PurrEntity` or a simulated class) | A warning: Unity's physics and the match would both move it. Convert it to a `PurrRigidbody2D` (the right-click), or, to keep the `Rigidbody2D` for something only shown, make it Kinematic (its **Body Type**) |
| A simulated class whose code reaches its body, on an object whose body (or one above it) is Unity's own | An error, naming the object and the right-click that converts it |

The right-click is [the conversion](#convert-objects-that-use-unitys-physics).

### Turning a collider off

- `collider.enabled` can be read on any `Collider2D`: the object's own, one in a field, or one a query or a touch gave.
  So can `isTrigger`, `friction` and `bounciness`.
- `GetComponent<Collider2D>()` gives the object's collider whatever its kind, or `null` if it has none. With several, it
  is the first in the Inspector, and that is the one your code changes.
- You can keep it in a field: `Collider2D own; void Awake() { own = GetComponent<Collider2D>(); }`.
- With the runner's [Physics Mirror](plain-code.md#unitys-own-2d-physics) on, Unity's own collider follows the change. A
  plain script's `Physics2D.Raycast` then misses it while it is off.

### Touches when a collider becomes a trigger

A touch carries on through the change, as in Unity:

- **A floor becomes a trigger:** a box resting on it hears nothing at that moment. It falls, and hears
  `OnTriggerExit2D` when it is out of the floor.
- **A trigger becomes solid around a box:** the box hears no `OnCollisionEnter2D`, and is pushed out.

### Materials and offsets

- `collider.friction` and `bounciness` come from the collider's material, or else its body's, or else Unity's default
  (0.4 and 0). An empty `PhysicsMaterial2D` field also has that default.
- Any code can read `collider.sharedMaterial` and its `friction` and `bounciness`.
- An offset is scaled and turned with the object. The body's touches and center of mass follow it, as in Unity. Its mass
  stays.
- A friction or bounciness that is infinite or not a number becomes the default (0.4 and 0). One below 0 becomes 0, and
  one over 100,000 becomes 100,000. Unity logs an error for the first case, and the match logs nothing.
- An offset that is not a number becomes 0. One past a million either way becomes a million.

### Set up a body from an editor script

Add the simulated script and the collider first. They may add a required component for you, so look for the body before
you add one:

```csharp
// go is the GameObject being prepared for the scene or prefab.
var body = go.GetComponent<PurrRigidbody2D>();
if (body == null) body = go.AddComponent<PurrRigidbody2D>();
body.gravityScale = 0f;
```

Do the same for any joint you configure. If setup fails with a null reference after `AddComponent`, look for Unity's
"already added" message before it. Adding the same body twice can return null.

## Limits

These give a warning on the object when the game is built. The rest of the game still builds and plays. In each case,
you can also put `UnityOnlyPhysics` on the object to keep its physics in Unity only.

### Colliders and tilemaps

| You have | What happens, and what to do |
|---|---|
| `CustomCollider2D` | Left out of the match. Use `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D` and `EdgeCollider2D` in its place |
| A `PolygonCollider2D` whose path crosses itself or another | It's cut into convex pieces as far as possible, and some of what it fills may be left out. Make each path one that crosses no path |
| A `PolygonCollider2D` no wider anywhere than a centimeter | Box2D makes nothing of it, so it's left out. Give it a path around some room |
| An `EdgeCollider2D`'s **Use Adjacent Start Point** or **End Point** | Not read: a body sliding off an end can catch on its corner. Turn them off |

### Body limits

| You have | What happens, and what to do |
|---|---|
| **Layer Overrides** (Include and Exclude Layers), on a collider or a `PurrRigidbody2D` | It meets what its layer's row of the Layer Collision Matrix says. Set both to Nothing, and put the object on a layer that meets what it should |
| **Use Full Kinematic Contacts** | The kinematic body meets dynamic bodies only. Turn it off |
| A `PurrRigidbody2D` on an object turned about X or Y | It starts where Unity has it, and as it moves its object shows only its turn about z. Flip its sprite (the `SpriteRenderer`'s Flip) or a child object rather than turn the body's |

{% version range="<=0.58.0" %}
A dynamic `PurrRigidbody2D` with no collider, or with only `EdgeCollider2D`s, has no mass, so it doesn't fall. Give it a box, circle, capsule or polygon collider (a trigger, if nothing should bump into it), or make it Kinematic.
{% endversion %}

### Joints

| You have | What happens, and what to do |
|---|---|
| A joint's **Break Action** set to Ignore or Callback Only | It never breaks. (`Destroy` and `Disable` break as in Unity; `OnJointBreak2D` isn't supported yet) |
| A `PurrHingeJoint2D`'s **Angle Limits** past 178 degrees either way | Held to 178: the match's hinge limits stay within a half turn |
| A joint whose **Connected Rigid Body** is kept by UnityOnlyPhysics, or is inactive, not **Simulated**, the joint's own, or in another scene or prefab | The bodies aren't joined. Put UnityOnlyPhysics on both, or connect it to a body of the match in the same file |
| A `TargetJoint2D` | Nothing pulls the body to its Target. Instead, in a `[Simulate]` method: `rb.AddForce((target - rb.position) * pull - rb.linearVelocity * damping)` |
| A `RelativeJoint2D` | The two bodies aren't held at their offset. Use a `PurrFixedJoint2D`, whose **Frequency** holds their turn softly |

### Effectors and materials

| You have | What happens, and what to do |
|---|---|
| A `PlatformEffector2D`'s **Use One Way Grouping** | Each collider of a body passing through is let through by its own touch, so one can be held while another passes. Turn it off, or give each body that passes through one collider |
| A `PlatformEffector2D`'s **Collider Mask** that leaves out a layer its colliders meet | A body on any layer they meet is let through from below. Set it to Everything, or turn off **Use Collider Mask** |
| A `SurfaceEffector2D`, `AreaEffector2D`, `BuoyancyEffector2D` or `PointEffector2D` | It does nothing to the bodies it touches. Instead, give the object a class that adds `other.gameObject` to a `List<GameObject>` in `OnTriggerEnter2D` (for a surface, `collision.gameObject` in `OnCollisionEnter2D`), removes it in the Exit message, and in a `[Simulate]` method pushes each one's `PurrRigidbody2D` (`var rb = go.GetComponent<PurrRigidbody2D>();` then `rb.AddForce(...)`; a surface sets its `linearVelocity` along it) |
| A Physics Material 2D whose **Friction Combine** isn't Mean, or whose **Bounce Combine** isn't Maximum | The pair mixes as Mean and Maximum. Set them that way to match what the match does |
| A Physics Material 2D that isn't in the project (a package's) | The collider behaves as one with no material |

## If you get an error

**When code changes a collider:**

| You write | Write instead |
|---|---|
| `other.GetComponent<Collider2D>().enabled = false` or `.isTrigger = true`, another object's (PCS0533) | Change it in a method of that object's class, and call that: `other.GetComponent<Enemy>().Die()` |
| `GetComponent<BoxCollider2D>()` and the other kinds (PCS0510) | `GetComponent<Collider2D>()` |
| `TryGetComponent(out Collider2D c)` (PCS0504) | `var c = GetComponent<Collider2D>(); if (c != null) ...` |

**When the game is built,** for an object whose code turns its collider off, makes it a trigger, or changes its material
or offset:

| You have | What to do |
|---|---|
| A collider of another kind beside it | Put the other collider on a child object, which can be switched on its own. Changing one here would change both |
| A `PolygonCollider2D` cut into pieces, or an `EdgeCollider2D` of more than two points | Use a convex polygon of at most 8 points, an edge of two points, or a `BoxCollider2D` |

**When code changes a material or an offset:**

| You write | Write instead |
|---|---|
| `ice.friction = 0;`, a material's friction or bounciness set (PCS0533) | In Unity this changes every collider that has the material. Give the collider one made where it's set: `own.sharedMaterial = new PhysicsMaterial2D { friction = 0, bounciness = ice.bounciness };` |
| `ice = rubber;`, a material field set (PCS0533) | Keep the materials in fields the Inspector sets, and give the collider the one it needs |
| `own.sharedMaterial = null;` (PCS0533) | `new PhysicsMaterial2D()`, Unity's default |
| A `frictionCombine` other than Mean or a `bounceCombine` other than Maximum (PCS0533) | Leave them out: every two colliders mix as Mean and Maximum |
| Another object's collider's material or offset (PCS0533) | Change it in a method of that object's class, and call that |
| `own.offset += v;`, or an offset set inside an expression (PCS0533) | `own.offset = own.offset + v;` on a line of its own |
{% endtab %}
{% endtabs %}

## Next

- [Push and move bodies](moving-bodies.md) to move what you set up.
- [Collisions and triggers](touches.md) to know when bodies touch.
- [Layers](layers.md) to choose which bodies meet.
