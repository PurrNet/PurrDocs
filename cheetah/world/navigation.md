---
description: Find paths, the nearest walkable point and blocked walks, with the same answer on every machine.
---

# Navigation

Your AI can find its way around a level: the shortest path to a goal, the nearest walkable point, and whether a straight walk is blocked. You give `Navigation.NavMesh` the walkable triangles, and ask it from simulated code (code that is part of the match).

This walker builds a flat floor when it spawns. Then each *tick*, a fixed step of the match's time, it finds the next corner on its way to a goal:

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
{% tab title="Unreal" %}
{% code title="Walker.h" %}
```cpp
UCLASS()
class AWalker : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FMatchNavMesh Nav;
	UPROPERTY() FVector Goal = FVector(800, 800, 0);
	UPROPERTY() FVector NextCorner = FVector::ZeroVector;
	UPROPERTY() bool bBlocked = false;

	ON(EarlySpawned) void BuildNav()
	{
		FMatchMesh Ground;
		Ground.AddGrid(FVector::ZeroVector, FVector2D(2000, 2000), FIntPoint(8, 8));
		Nav = FMatchNavMesh::FromMesh(Ground);                   // built and ready
	}

	SIMULATE() void Walk()
	{
		TArray<FVector> Corners;
		const EPathStatus Status = Nav.FindPath(GetActorLocation(), Goal, Corners);
		NextCorner = GetActorLocation();
		if (Status != EPathStatus::Invalid)
		{
			for (const FVector& Corner : Corners)
			{
				if (FVector::Dist(GetActorLocation(), Corner) <= 1) continue;
				NextCorner = Corner;
				break;
			}
		}

		FVector Stop, OnGround;
		bBlocked = Nav.Raycast(GetActorLocation(), Goal, Stop);
		if (Nav.Nearest(Goal, OnGround) >= 0) Goal = OnGround;
	}
};
```
{% endcode %}

The mesh is an `FMatchNavMesh`, built over an `FMatchMesh`. Z is up, and lengths are in centimeters.
{% endtab %}
{% endtabs %}

It does four things:

1. It makes the ground from code: 20 by 20 meters, in 8 by 8 cells. See [Procedural geometry](geometry.md) for other shapes.
2. It builds a navigation mesh from the ground and keeps it in a field.
3. It asks for a path, and takes the first corner it hasn't reached yet.
4. It checks whether the straight line to the goal is blocked, and moves the goal onto walkable ground.

Every machine gets the same path, so AI that follows it moves the same way everywhere.

## Follow a path

A path is a list of corners.

* The first corner is the start, moved onto the mesh. On open ground, a direct path usually has two corners: the start and the goal.
* Neighbouring corners can sit on the same spot. So skip the corners already within reach. If none are left, stay put.
* A path starts and ends at the walkable points nearest to the two points you give.
* If the goal can't be reached, you get a partial path. Its last corner is reachable, and the goal lies beyond it.

## Make a grid with blocked cells

For a maze or a tile game, put a tile in each open cell and leave the blocked ones out. Paths cross from tile to tile and go around the gaps.

This maze has a wall along x = 2 with a gap at the far end. The path from one side to the other goes through the gap:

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
{% tab title="Unreal" %}
{% code title="MazeNav.h" %}
```cpp
UCLASS()
class AMazeNav : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FMatchNavMesh Nav;
	UPROPERTY() bool bReached = false;
	UPROPERTY() int32 Turns = 0;

	ON(EarlySpawned) void BuildNav()
	{
		FMatchMesh Floor;
		for (int32 Y = 0; Y < 5; Y++)
		{
			for (int32 X = 0; X < 5; X++)
			{
				if (X == 2 && Y != 4) continue;                  // a wall along X = 2, with a gap at the far end
				Floor.AddGrid(FVector(X * 100 + 50, Y * 100 + 50, 0), FVector2D(100, 100), FIntPoint(1, 1));   // a tile of a meter
			}
		}
		Nav = FMatchNavMesh::FromMesh(Floor);
	}

	// From one side of the wall to the other: Complete, around the wall through the gap
	SIMULATE() void Plan()
	{
		TArray<FVector> Corners;
		bReached = Nav.FindPath(FVector(50, 50, 0), FVector(450, 50, 0), Corners) == EPathStatus::Complete;
		Turns = Corners.Num();
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

You don't need to weld the tiles (merge their shared points). A navigation mesh joins triangles wherever their corners meet.

## Make some ground slower

Each triangle has an *area*, a number from `0` to `31`. Each area has a cost of at least `1`. A path prefers cheap ground, such as a road at cost `1` beside mud at cost `4`.

1. Set the navigation mesh's `areas`, one per triangle.
2. Set its `costs`, one per area.
3. Build it again.

## Keep a path out of some areas

Every query also takes a **mask** of the areas it may use, `1 << area` for each one:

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
{% tab title="Unreal" %}
```cpp
const int32 RoadsOnly = 1 << 0;
Nav.FindPath(From, To, Corners, RoadsOnly);
```

The mask comes last.
{% endtab %}
{% endtabs %}

* **If the goal is in an area the mask leaves out**, it is moved to the nearest allowed triangle. The path is `Complete` up to that border.
* **If the goal is on allowed ground that can't be reached**, the path is `Partial`. For example, two rooms of area `0` with a locked doorway of another area between them.

## All the calls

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
{% tab title="Unreal" %}
| Call | Gives |
|---|---|
| `FMatchNavMesh::FromMesh(Mesh)` | A navigation mesh built from an `FMatchMesh`, ready to query |
| `Nav.FindPath(From, To, Corners)` | The path's corners in `Corners`, and an `EPathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid` |
| `Nav.Nearest(Point, OnSurface)` | The index of the nearest walkable triangle (`-1` if there is none), and the nearest walkable point |
| `Nav.Raycast(From, To, Hit)` | `true` when the walk leaves the walkable surface, and `Hit`, where it leaves |
| `Nav.TriangleCount()` | How many triangles it has |

In a Blueprint, they are the nodes under **Cheetah > Match > Navigation**.
{% endtab %}
{% endtabs %}

## Details

* Up is +Y (+Z in Unreal), and the triangles must face up.

{% tabs %}
{% tab title="Unity" %}
* This isn't Unity's NavMesh. You can't use `UnityEngine.AI` in simulated code.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* This isn't Godot's `NavigationRegion3D` or `NavigationAgent3D`.
{% endtab %}
{% tab title="Unreal" %}
* This isn't Unreal's Nav Mesh Bounds Volume, or an AI Controller's **Move To**. Those run on this machine only.
* Only triangles that face up are walked on. So a box is walked on its top.
{% endtab %}
{% endtabs %}

## Next

* [Procedural geometry](geometry.md): build the ground the navigation mesh is made from.
* [Behavior trees](behavior-trees.md): decide where the AI should walk.
