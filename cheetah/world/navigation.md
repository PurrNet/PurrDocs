---
description: Find paths, the nearest walkable point and blocked walks over a navigation mesh, with the same answer on every machine.
---

# Navigation

`Navigation.NavMesh` finds paths over walkable triangles that you give it. It answers three questions: the shortest
path between two points, the nearest walkable point to a spot, and whether a straight walk along the ground is blocked.
It runs in simulated code, and every machine gets the same path, down to the last bit, so AI that follows it moves the
same way everywhere.

Up is +Y, and the triangles face up. You build a navigation mesh from a mesh made in code (see
[Procedural geometry](geometry.md)), keep it in a field, and query it each tick.

{% tabs %}
{% tab title="Unity" %}
It isn't Unity's NavMesh: `UnityEngine.AI` stays outside simulated code.
{% endtab %}
{% tab title="Godot / Godot C#" %}
It isn't Godot's `NavigationRegion3D` or `NavigationAgent3D`.
{% endtab %}
{% endtabs %}

## Walking to a goal

This walker builds a flat 20 by 20 floor of 8 by 8 cells when it spawns, then each tick finds the next corner on its way to the
goal, checks whether the straight line is blocked, and snaps the goal onto walkable ground:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;

public class Walker : SimulatedIdentity
{
    public Navigation.NavMesh nav;
    public Vector3 goal = new Vector3(8f, 0f, 8f);
    public Vector3 nextCorner;
    public bool blocked;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var ground = new Geometry.Mesh();
        ground.AddGrid(Vector3.zero, new Vector2(20f, 20f), new Vector2Int(8, 8));
        nav = Navigation.NavMesh.FromMesh(ground);     // built and ready
    }

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        var status = nav.FindPath(transform.position, goal, corners);
        nextCorner = transform.position;
        if (status != Navigation.PathStatus.Invalid)
        {
            for (int i = 0; i < corners.Count; i++)
            {
                if (Vector3.Distance(transform.position, corners[i]) <= 0.01f) continue;
                nextCorner = corners[i];
                break;
            }
        }

        blocked = nav.Raycast(transform.position, goal, out Vector3 stop);
        if (nav.Nearest(goal, out Vector3 onGround) >= 0)
            goal = onGround;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="walker.gd" %}
```gdscript
class_name Walker
extends SimulatedIdentity

var nav: Navigation.NavMesh
var goal := Vector3(8.0, 0.0, 8.0)
var next_corner := Vector3.ZERO
var blocked := false


func _ready() -> void:
	Simulated.on(early_spawned, _build_nav)
	Simulated.on(tick, _walk)


func _build_nav() -> void:
	var ground := Geometry.MeshData.new()
	ground.add_grid(Vector3.ZERO, Vector2(20.0, 20.0), Vector2i(8, 8))
	nav = Navigation.NavMesh.from_mesh(ground)          # built and ready


func _walk(_delta: float) -> void:
	var corners: Array[Vector3] = []
	var status := nav.find_path(position, goal, corners)
	next_corner = position
	if status != Navigation.PathStatus.INVALID:
		for i in range(corners.size()):
			if position.distance_to(corners[i]) <= 0.01:
				continue
			next_corner = corners[i]
			break

	blocked = nav.raycast(position, goal).hit
	var near := nav.nearest(goal)
	if near.found:
		goal = near.point
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Walker.cs" %}
```csharp
using System.Collections.Generic;

public partial class Walker : SimulatedIdentity
{
    public Navigation.NavMesh Nav;
    public Vector3 Goal = new Vector3(8f, 0f, 8f);
    public Vector3 NextCorner;
    public bool Blocked;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var ground = new Geometry.Mesh();
        ground.AddGrid(Vector3.Zero, new Vector2(20f, 20f), new Vector2I(8, 8));
        Nav = Navigation.NavMesh.FromMesh(ground);     // built and ready
    }

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        var status = Nav.FindPath(Position, Goal, corners);
        NextCorner = Position;
        if (status != Navigation.PathStatus.Invalid)
        {
            for (int i = 0; i < corners.Count; i++)
            {
                if (Position.DistanceTo(corners[i]) <= 0.01f) continue;
                NextCorner = corners[i];
                break;
            }
        }

        Blocked = Nav.Raycast(Position, Goal, out Vector3 stop);
        if (Nav.Nearest(Goal, out Vector3 onGround) >= 0)
            Goal = onGround;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, Geometry, Navigation, on, PathStatus, Simulated, simulate, Vec2, Vec3 } from "@purrnet/cheetah";

export class Walker extends Simulated {
    nav = new Navigation.NavMesh();
    goal = new Vec3(8, 0, 8);
    nextCorner = Vec3.zero;
    blocked = false;

    @on(Events.EarlySpawned)
    buildNav() {
        const ground = new Geometry.Mesh();
        ground.addGrid(Vec3.zero, new Vec2(20, 20), 8, 8);
        this.nav = Navigation.NavMesh.fromMesh(ground);    // built and ready
    }

    @simulate walk() {
        const path = this.nav.findPath(this.position, this.goal);
        this.nextCorner = this.position;
        if (path.status !== PathStatus.Invalid) {
            for (let i = 0; i < path.corners.length; i++) {
                if (this.position.distance(path.corners[i]) <= 0.01) continue;
                this.nextCorner = path.corners[i];
                break;
            }
        }

        this.blocked = this.nav.raycast(this.position, this.goal).hit;
        const near = this.nav.nearest(this.goal);
        if (near.found) this.goal = near.point;
    }
}
```
{% endtab %}
{% endtabs %}

### Following the corners

A path is a list of corners. A few things about them explain why the walker above loops the way it does:

- The first corner is the start, projected onto the mesh. On open ground a direct path usually has just two corners:
  the start and the goal.
- A turn can lie on a tile edge, and neighbouring corners can sit on the same spot.
- So skip corners that are already within reach. If none are left, stay put.
- A path starts and ends at the walkable points nearest to the two points you give.
- On a partial path, the last corner is reachable even though the goal lies beyond it.

## What it answers

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.FromMesh(mesh)` | A navigation mesh built from a `Geometry.Mesh`, ready to query |
| `nav.FindPath(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid` |
| `nav.Nearest(point, out onSurface)` | The index of the nearest walkable triangle (`-1` if there is none), and the nearest walkable point |
| `nav.Raycast(from, to, out hit)` | `true` when the walk leaves the walkable surface, and `hit`, where it leaves |
| `nav.TriangleCount()` | How many triangles it has |
| `nav.Build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% tab title="Godot" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.from_mesh(mesh)` | A navigation mesh built from a `Geometry.MeshData`, ready to query |
| `nav.find_path(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `COMPLETE`; `PARTIAL`, as near as it gets; or `INVALID` |
| `nav.nearest(point)` | `found`, `triangle` (`-1` if there is none), and `point`, the nearest walkable point |
| `nav.raycast(from, to)` | `hit`, true when the walk leaves the walkable surface, and `point`, where it stops |
| `nav.triangle_count()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% tab title="Three.js" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.fromMesh(mesh)` | A navigation mesh built from a `Geometry.Mesh`, ready to query |
| `nav.findPath(from, to)` | `status` (`PathStatus.Complete`; `Partial`, as near as it gets; or `Invalid`) and `corners` |
| `nav.nearest(point)` | `found`, `triangle` (`-1` if there is none), and `point`, the nearest walkable point |
| `nav.raycast(from, to)` | `hit`, true when the walk leaves the walkable surface, and `point`, where it stops |
| `nav.triangleCount()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% endtabs %}

## A grid with blocked cells

For a floor of open cells and walls, as in a maze or a tile game, put a tile in each open cell and leave the blocked
ones out. A navigation mesh needs no welding: it joins triangles wherever their corners meet, so paths cross from tile
to tile and go around the gaps.

This maze has a wall along x = 2 with a gap at the far end. A path from one side of the wall to the other is complete,
going around the wall through the gap:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;

public class MazeNav : SimulatedIdentity
{
    public Navigation.NavMesh nav;
    public bool reached;
    public int turns;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
                if (x != 2 || z == 4)   // a wall along x = 2, with a gap at the far end
                    floor.AddGrid(new Vector3(x + 0.5f, 0f, z + 0.5f), Vector2.one, Vector2Int.one);   // a 1 by 1 tile
        nav = Navigation.NavMesh.FromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    [Simulate]
    void Plan()
    {
        var corners = new List<Vector3>();
        reached = nav.FindPath(new Vector3(0.5f, 0f, 0.5f), new Vector3(4.5f, 0f, 0.5f), corners) == Navigation.PathStatus.Complete;
        turns = corners.Count;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="maze_nav.gd" %}
```gdscript
class_name MazeNav
extends SimulatedIdentity

var nav: Navigation.NavMesh
var reached := false
var turns := 0


func _ready() -> void:
	Simulated.on(early_spawned, _build_nav)
	Simulated.on(tick, _plan)


func _build_nav() -> void:
	var floor := Geometry.MeshData.new()
	for z in 5:
		for x in 5:
			if x != 2 or z == 4:   # a wall along x = 2, with a gap at the far end
				floor.add_grid(Vector3(x + 0.5, 0.0, z + 0.5), Vector2.ONE, Vector2i.ONE)   # a 1 by 1 tile
	nav = Navigation.NavMesh.from_mesh(floor)


# From one side of the wall to the other: COMPLETE, around the wall through the gap
func _plan(_delta: float) -> void:
	var corners: Array[Vector3] = []
	reached = nav.find_path(Vector3(0.5, 0.0, 0.5), Vector3(4.5, 0.0, 0.5), corners) == Navigation.PathStatus.COMPLETE
	turns = corners.size()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="MazeNav.cs" %}
```csharp
using System.Collections.Generic;

public partial class MazeNav : SimulatedIdentity
{
    public Navigation.NavMesh Nav;
    public bool Reached;
    public int Turns;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
                if (x != 2 || z == 4)   // a wall along x = 2, with a gap at the far end
                    floor.AddGrid(new Vector3(x + 0.5f, 0f, z + 0.5f), Vector2.One, Vector2I.One);   // a 1 by 1 tile
        Nav = Navigation.NavMesh.FromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    [Simulate]
    void Plan()
    {
        var corners = new List<Vector3>();
        Reached = Nav.FindPath(new Vector3(0.5f, 0f, 0.5f), new Vector3(4.5f, 0f, 0.5f), corners) == Navigation.PathStatus.Complete;
        Turns = corners.Count;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="maze-nav.ts" %}
```ts
import { Events, Geometry, Navigation, on, PathStatus, Simulated, simulate, Vec2, Vec3, type i32 } from "@purrnet/cheetah";

export class MazeNav extends Simulated {
    nav = new Navigation.NavMesh();
    reached = false;
    turns: i32 = 0;

    @on(Events.EarlySpawned)
    buildNav() {
        const floor = new Geometry.Mesh();
        for (let z = 0; z < 5; z++)
            for (let x = 0; x < 5; x++)
                if (x !== 2 || z === 4)   // a wall along x = 2, with a gap at the far end
                    floor.addGrid(new Vec3(x + 0.5, 0, z + 0.5), new Vec2(1, 1), 1, 1);   // a 1 by 1 tile
        this.nav = Navigation.NavMesh.fromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    @simulate plan() {
        const path = this.nav.findPath(new Vec3(0.5, 0, 0.5), new Vec3(4.5, 0, 0.5));
        this.reached = path.status === PathStatus.Complete;
        this.turns = path.corners.length;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Areas and costs

Not all ground is equal. Each triangle has an area, `0` to `31`, and each area has a cost of at least `1`. A path
prefers cheap ground: a road at cost `1` beside mud at cost `4`. Set the navigation mesh's `areas` (one per triangle)
and `costs` (one per area), then build it again.

Every call in [What it answers](#what-it-answers) also takes a **mask** of the areas it may use, `1 << area` for each
one:

{% tabs %}
{% tab title="Unity" %}
```csharp
int roadsOnly = 1 << 0;
nav.FindPath(from, to, roadsOnly, corners);
```

The mask goes before the corners, or before the `out` point.
{% endtab %}
{% tab title="Godot" %}
```gdscript
var roads_only := 1 << 0
nav.find_path(from, to, corners, roads_only)
```

The mask comes last.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
int roadsOnly = 1 << 0;
Nav.FindPath(from, to, roadsOnly, corners);
```

The mask goes before the corners, or before the `out` point.
{% endtab %}
{% tab title="Three.js" %}
```ts
const roadsOnly = 1 << 0;
this.nav.findPath(from, to, roadsOnly);
```

The mask comes last.
{% endtab %}
{% endtabs %}

How the mask affects the result:

- **A goal inside an area the mask leaves out** is moved to the nearest allowed triangle, and the path is `Complete` up
  to that border.
- **A goal on allowed ground that can't be reached** gives a `Partial` path. For example: two rooms of area `0` with a
  locked doorway of another area between them.

## Next

- [Procedural geometry](geometry.md): build the ground the navigation mesh is made from.
- [Behavior trees](behavior-trees.md): decide where the AI should walk.
