---
description: Give agents ground that you make in code, such as a raft, a maze or a generated level.
---

# Walkable ground made in code

A raft, a lift or a generated level can bring its own ground. Agents walk on it, and it moves with its object.

## Give an object its own ground

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Raft : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        floor.AddGrid(Vector3.zero, new Vector2(10, 4), Vector2Int.one);
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="raft.gd" %}
```gdscript
class_name Raft
extends SimulatedIdentity


#@on(spawned)
func _build() -> void:
	var floor := Geometry.MeshData.new()
	floor.add_grid(Vector3.ZERO, Vector2(10.0, 4.0), Vector2i.ONE)
	Navigation.set_ground(self, Navigation.NavMesh.from_mesh(floor))
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Raft.cs" %}
```csharp
public partial class Raft : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        floor.AddGrid(Vector3.Zero, new Vector2(10, 4), Vector2I.One);
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="raft.ts" %}
```ts
import {
    Events, Geometry, Navigation, on, Simulated, Vec2, Vec3,
} from "@purrnet/cheetah";

export class Raft extends Simulated {
    @on(Events.Spawned) build() {
        const floor = new Geometry.Mesh();
        floor.addGrid(Vec3.zero, new Vec2(10, 4), 1, 1);
        Navigation.setGround(this, Navigation.NavMesh.fromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Raft.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Raft.generated.h"

UCLASS()
class ARaft : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ON(Spawned) void Build()
	{
		FMatchMesh Floor;
		Floor.AddGrid(FVector::ZeroVector, FVector2D(1000, 400),
			FIntPoint(1, 1));
		FMatchNavigation::SetGround(this, FMatchNavMesh::FromMesh(Floor));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

The ground is centered on the raft, wherever the raft is. To change it, set another mesh. To remove it, set an empty one. [Procedural geometry](../geometry.md) shows other shapes.

## Make a maze with walls

Add a tile for each open cell, and leave the walls out. Paths cross from tile to tile and avoid the gaps:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Maze : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
            {
                if (x == 2 && z < 4) continue; // a wall
                var center = new Vector3(x + 0.5f, 0, z + 0.5f);
                floor.AddGrid(center, Vector2.one, Vector2Int.one);
            }
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="maze.gd" %}
```gdscript
class_name Maze
extends SimulatedIdentity


#@on(spawned)
func _build() -> void:
	var floor := Geometry.MeshData.new()
	for z in 5:
		for x in 5:
			if x == 2 and z < 4:   # a wall
				continue
			var center := Vector3(x + 0.5, 0.0, z + 0.5)
			floor.add_grid(center, Vector2.ONE, Vector2i.ONE)
	Navigation.set_ground(self, Navigation.NavMesh.from_mesh(floor))
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Maze.cs" %}
```csharp
public partial class Maze : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
            {
                if (x == 2 && z < 4) continue; // a wall
                var center = new Vector3(x + 0.5f, 0, z + 0.5f);
                floor.AddGrid(center, Vector2.One, Vector2I.One);
            }
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="maze.ts" %}
```ts
import {
    Events, Geometry, Navigation, on, Simulated, Vec2, Vec3,
} from "@purrnet/cheetah";

export class Maze extends Simulated {
    @on(Events.Spawned) build() {
        const floor = new Geometry.Mesh();
        for (let z = 0; z < 5; z++)
            for (let x = 0; x < 5; x++) {
                if (x === 2 && z < 4) continue; // a wall
                const center = new Vec3(x + 0.5, 0, z + 0.5);
                floor.addGrid(center, new Vec2(1, 1), 1, 1);
            }
        Navigation.setGround(this, Navigation.NavMesh.fromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Maze.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Maze.generated.h"

UCLASS()
class AMaze : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ON(Spawned) void Build()
	{
		FMatchMesh Floor;
		for (int32 Y = 0; Y < 5; Y++)
		{
			for (int32 X = 0; X < 5; X++)
			{
				if (X == 2 && Y < 4) continue; // a wall
				const FVector Center(X * 100 + 50, Y * 100 + 50, 0);
				Floor.AddGrid(Center, FVector2D(100, 100), FIntPoint(1, 1));
			}
		}
		FMatchNavigation::SetGround(this, FMatchNavMesh::FromMesh(Floor));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

The tiles are joined where their corners meet.

## Make some ground slower

Each triangle has an *area*, a number from 0 to 31, and each area has a cost of at least 1. A path prefers cheap ground, such as a road at cost 1 beside mud at cost 4.

1. Set `areas` on the navigation mesh, one for each triangle.
2. Set `costs`, one for each area.
3. Build the mesh again.

To use only some areas for a path, add a mask: `1 << 0` is area 0.

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
int roadsOnly = 1 << 0;
nav.FindPath(from, to, roadsOnly, corners);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var roads_only := 1 << 0
nav.find_path(from, to, corners, roads_only)
```
{% endtab %}
{% tab title="Three.js" %}
```ts
const roadsOnly = 1 << 0;
nav.findPath(from, to, roadsOnly);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
const int32 RoadsOnly = 1 << 0;
Nav.FindPath(From, To, Corners, RoadsOnly);
```
{% endtab %}
{% endtabs %}

If the goal is in an area that the mask leaves out, the path ends at the nearest point it allows.

## Ask one mesh only

`Navigation` looks at all the ground in the match. To ask one mesh and nothing else, keep it in a field of your class:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | What you get |
|---|---|
| `Navigation.NavMesh.FromMesh(mesh)` | A navigation mesh made from a `Geometry.Mesh` |
| `nav.FindPath(from, to, corners)` | The path in `corners`, and if it is `Complete`, `Partial` or `Invalid` |
| `nav.Nearest(point, out onSurface)` | The number of the nearest triangle, or -1, and the nearest point on it |
| `nav.Raycast(from, to, out hit)` | `true` if a straight walk leaves the ground, and where |
| `nav.TriangleCount()` | How many triangles it has |
| `nav.Build()` | Builds it again after you change its lists. `false` if a triangle isn't valid |
{% endtab %}
{% tab title="Godot" %}
| Call | What you get |
|---|---|
| `Navigation.NavMesh.from_mesh(mesh)` | A navigation mesh made from a `Geometry.MeshData` |
| `nav.find_path(from, to, corners)` | The path in `corners`, and if it is `COMPLETE`, `PARTIAL` or `INVALID` |
| `nav.nearest(point)` | `found`, the number of the nearest `triangle`, and the nearest `point` on it |
| `nav.raycast(from, to)` | `hit` is true if a straight walk leaves the ground, and `point` is where |
| `nav.triangle_count()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists. `false` if a triangle isn't valid |
{% endtab %}
{% tab title="Three.js" %}
| Call | What you get |
|---|---|
| `Navigation.NavMesh.fromMesh(mesh)` | A navigation mesh made from a `Geometry.Mesh` |
| `nav.findPath(from, to)` | The path in `corners`, and its `status` |
| `nav.nearest(point)` | `found`, the number of the nearest `triangle`, and the nearest `point` on it |
| `nav.raycast(from, to)` | `hit` is true if a straight walk leaves the ground, and `point` is where |
| `nav.triangleCount()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists. `false` if a triangle isn't valid |
{% endtab %}
{% tab title="Unreal" %}
| Call | What you get |
|---|---|
| `FMatchNavMesh::FromMesh(Mesh)` | A navigation mesh made from an `FMatchMesh` |
| `Nav.FindPath(From, To, Corners)` | The path in `Corners`, and if it is `Complete`, `Partial` or `Invalid` |
| `Nav.Nearest(Point, OnSurface)` | The number of the nearest triangle, or -1, and the nearest point on it |
| `Nav.Raycast(From, To, Hit)` | `true` if a straight walk leaves the ground, and where |
| `Nav.TriangleCount()` | How many triangles it has |

In a Blueprint, they are the nodes under **Cheetah > Match > Navigation**.
{% endtab %}
{% endtabs %}

Only triangles that face up are walkable, so a box is walkable on its top.

## Next

* [Navigation](../navigation.md): send an agent over the ground.
* [Procedural geometry](../geometry.md): build the mesh.
