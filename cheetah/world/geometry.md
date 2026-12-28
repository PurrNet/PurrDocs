---
description: Build meshes in code from boxes, spheres, cylinders and height grids, and use them as ground or for navigation.
---

# Procedural geometry

You can build a mesh in code while the match runs, then use it as ground to stand on or for AI to walk over. It comes out exactly the same on every machine, so it is safe for gameplay.

This island is built when it spawns. It is a sloping height grid with a cylinder on top, used as a collider:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;

public class Island : SimulatedIdentity
{
    public int triangles;
    public Vector3 middle;

    [On<Events.Spawned>]
    void Build()
    {
        var heights = new List<float>();
        for (int z = 0; z <= 8; z++)
            for (int x = 0; x <= 8; x++)
                heights.Add(0.25f * (x + z));

        var mesh = new Geometry.Mesh();
        mesh.AddGrid(Vector3.zero, new Vector2(16f, 16f), new Vector2Int(8, 8), heights);
        mesh.AddCylinder(new Vector3(0f, 2f, 0f), 1.5f, 2f, 8);
        mesh.Weld(0.001f);
        mesh.RecalculateNormals();

        triangles = mesh.TriangleCount();
        middle = mesh.GetBounds().Center();
        GetComponent<PurrMeshCollider>().Set(mesh);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="island.gd" %}
```gdscript
class_name Island
extends SimulatedIdentity

var triangles := 0
var middle := Vector3.ZERO


func _ready() -> void:
	Simulated.on(early_spawned, _build)


func _build() -> void:
	var heights: Array[float] = []
	for z in 9:
		for x in 9:
			heights.append(0.25 * (x + z))

	var mesh := Geometry.MeshData.new()
	mesh.add_grid(Vector3.ZERO, Vector2(16.0, 16.0), Vector2i(8, 8), heights)
	mesh.add_cylinder(Vector3(0.0, 2.0, 0.0), 1.5, 2.0, 8)
	mesh.weld(0.001)
	mesh.recalculate_normals()

	triangles = mesh.triangle_count()
	var bounds: Geometry.Bounds = mesh.get_bounds()
	middle = bounds.center()
	PurrMeshCollider.set_mesh(self, mesh)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Island.cs" %}
```csharp
using System.Collections.Generic;

public partial class Island : SimulatedStaticBody3D
{
    public int Triangles;
    public Vector3 Middle;

    [On<Events.EarlySpawned>]
    void Prepare() => AddComponent(new PurrMeshCollider());

    [On<Events.Spawned>]
    void Build(PurrMeshCollider collider)
    {
        var heights = new List<float>();
        for (int z = 0; z <= 8; z++)
            for (int x = 0; x <= 8; x++)
                heights.Add(0.25f * (x + z));

        var mesh = new Geometry.Mesh();
        mesh.AddGrid(Vector3.Zero, new Vector2(16f, 16f), new Vector2I(8, 8), heights);
        mesh.AddCylinder(new Vector3(0f, 2f, 0f), 1.5f, 2f, 8);
        mesh.Weld(0.001f);
        mesh.RecalculateNormals();

        Triangles = mesh.TriangleCount();
        Middle = mesh.GetBounds().Center();
        collider.Set(mesh);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, Geometry, on, PurrMeshCollider, Simulated, Vec2, Vec3, type f32, type i32 } from "@purrnet/cheetah";

export class Island extends Simulated {
    triangles: i32 = 0;
    middle = Vec3.zero;

    @on(Events.EarlySpawned)
    build() {
        const heights: f32[] = [];
        for (let z = 0; z <= 8; z++)
            for (let x = 0; x <= 8; x++)
                heights.push(0.25 * (x + z));

        const mesh = new Geometry.Mesh();
        mesh.addGrid(Vec3.zero, new Vec2(16, 16), 8, 8, heights);
        mesh.addCylinder(new Vec3(0, 2, 0), 1.5, 2, 8);
        mesh.weld(0.001);
        mesh.recalculateNormals();

        this.triangles = mesh.triangleCount();
        this.middle = mesh.getBounds().center();
        PurrMeshCollider.set(this, mesh);
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Island.h" %}
```cpp
UCLASS()
class AIsland : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Triangles = 0;
	UPROPERTY() FVector Middle = FVector::ZeroVector;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;

	AIsland() { Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body")); }

	ON(Spawned) void Build()
	{
		TArray<float> Heights;
		for (int32 Y = 0; Y <= 8; Y++)
		{
			for (int32 X = 0; X <= 8; X++) Heights.Add(25 * (X + Y));
		}

		FMatchMesh Mesh;
		Mesh.AddGrid(FVector::ZeroVector, FVector2D(1600, 1600), FIntPoint(8, 8), Heights);
		Mesh.AddCylinder(FVector(0, 0, 200), 150, 200, 8);
		Mesh.Weld(0.1f);
		Mesh.RecalculateNormals();

		Triangles = Mesh.TriangleCount();
		Middle = Mesh.GetBounds().GetCenter();
		Body->SetMesh(Mesh);
	}
};
```
{% endcode %}

The mesh is an `FMatchMesh`. Z is up, and lengths are in centimeters.
{% endtab %}
{% endtabs %}

It does this:

1. It fills a list of heights, one per corner of the grid. A grid of 8 by 8 cells has 9 by 9 corners. The list goes a row along x, then the next row along z (along Y in Unreal).
2. It adds the grid and the cylinder to one mesh.
3. It welds the mesh: points closer than 0.001 (0.1 cm in Unreal) are merged.
4. It works out the normals.
5. It gives the mesh to a mesh collider.

For flat ground, give no heights at all.

## Use the mesh as ground

{% tabs %}
{% tab title="Unity" %}
1. Add a `PurrMeshCollider` to an object with no dynamic `PurrRigidbody`.
2. Call `Set(mesh)` on it from simulated code (code that is part of the match). You can also call `Set(vertices, indices)`.

`Clear()` removes the shape.
{% endtab %}
{% tab title="Godot" %}
Call `PurrMeshCollider.set_mesh(node, mesh)`. For your own lists, call `set_triangles(node, vertices, indices)`. `PurrMeshCollider.clear(node)` removes the shape.

Only a `StaticBody3D` collides with a mesh. To spawn pieces of ground:

1. Make a scene with a `SimulatedIdentity` root, a `StaticBody3D` child and a `SimulatedComponent` child.
2. Set the mesh from a `SimulatedSystem` registered with `.before(Stages.PHYSICS)`.
{% endtab %}
{% tab title="Godot C#" %}
1. Give the entity a `PurrMeshCollider`: `Spawn(new Island(), new PurrMeshCollider())`, or a `PurrMeshCollider` child node.
2. Take it as a parameter, and call `Set(mesh)` on it. You can also call `Set(vertices, indices)`.

`Clear()` removes the shape.
{% endtab %}
{% tab title="Three.js" %}
Call `PurrMeshCollider.set(entity, mesh)`. For your own lists, call `set(entity, vertices, indices)`. `PurrMeshCollider.clear(entity)` removes the shape.
{% endtab %}
{% tab title="Unreal" %}
Give the Actor a **Purr Body**, and call `Body->SetMesh(Mesh)` on it from simulated code (code that is part of the match). You can also call `SetMesh(Vertices, Indices)`. The body is Static from then on.

`Body->ClearMesh()` removes the shape.
{% endtab %}
{% endtabs %}

* Set the collider again whenever the mesh changes.
* A mesh collider is for a static body, such as the ground or a wall. Dynamic and kinematic bodies don't collide through a mesh collider of their own.

See [Physics](physics/README.md) for bodies and colliders in general.

## Let AI walk over the mesh

Give the mesh to `Navigation.NavMesh` (`FMatchNavMesh` in Unreal). [Navigation](navigation.md) shows how.

## All the calls

{% tabs %}
{% tab title="Unity" %}
| Member | What it does |
|---|---|
| `AddBox(center, size)`, `AddSphere(center, radius, segments, rings)`, `AddCylinder(center, radius, height, segments)`, `AddGrid(center, size, cells, heights)` | Add a shape (returns `false`, and adds nothing, for a size below zero or too many segments) |
| `Append(other)` | Adds another mesh's triangles |
| `Transform(offset, rotation, scale)` | Moves, turns and scales every vertex |
| `Weld(tolerance)` | Merges vertices closer than `tolerance`, and returns how many were removed |
| `FlipWinding()` | Turns every triangle and normal over |
| `RecalculateNormals()`, `RecalculateTangents()` | Work out the normals, and the tangents from the uvs |
| `TriangleCount()`, `GetBounds()` (`bounds.Center()`, `bounds.Extents()`, and its `min`, `max` and `empty`), `Valid()` | Describe the mesh |
| `Clear()` | Empties every list |
| `vertices`, `normals`, `tangents`, `uvs`, `indices` | Its lists, three indices per triangle |
{% endtab %}
{% tab title="Godot" %}
| Member | What it does |
|---|---|
| `add_box(center, size)`, `add_sphere(center, radius, segments, rings)`, `add_cylinder(center, radius, height, segments)`, `add_grid(center, size, cells, heights)` | Add a shape |
| `append(other)` | Adds another mesh's triangles |
| `transform(offset, rotation, scale)` | Moves, turns and scales every vertex |
| `weld(tolerance)` | Merges vertices closer than `tolerance` |
| `flip_winding()` | Turns every triangle and normal over |
| `recalculate_normals()`, `recalculate_tangents()` | Work out the normals, and the tangents from the uvs |
| `triangle_count()`, `get_bounds()` (`bounds.center()`, `bounds.extents()`, and its `min`, `max` and `empty`), `valid()` | Describe the mesh |
| `clear()` | Empties every list |
| `vertices`, `normals`, `tangents`, `uvs`, `indices` | Its lists, three indices per triangle |
{% endtab %}
{% tab title="Godot C#" %}
| Member | What it does |
|---|---|
| `AddBox(center, size)`, `AddSphere(center, radius, segments, rings)`, `AddCylinder(center, radius, height, segments)`, `AddGrid(center, size, cells, heights)` | Add a shape (returns `false`, and adds nothing, for a size below zero or too many segments) |
| `Append(other)` | Adds another mesh's triangles |
| `Transform(offset, rotation, scale)` | Moves, turns and scales every vertex |
| `Weld(tolerance)` | Merges vertices closer than `tolerance`, and returns how many were removed |
| `FlipWinding()` | Turns every triangle and normal over |
| `RecalculateNormals()`, `RecalculateTangents()` | Work out the normals, and the tangents from the uvs |
| `TriangleCount()`, `GetBounds()` (`bounds.Center()`, `bounds.Extents()`, and its `Min`, `Max` and `Empty`), `Valid()` | Describe the mesh |
| `Clear()` | Empties every list |
| `Vertices`, `Normals`, `Tangents`, `Uvs`, `Indices` | Its lists, three indices per triangle |
{% endtab %}
{% tab title="Three.js" %}
| Member | What it does |
|---|---|
| `addBox(center, size)`, `addSphere(center, radius, segments, rings)`, `addCylinder(center, radius, height, segments)`, `addGrid(center, size, cellsX, cellsZ, heights?)` | Add a shape |
| `append(other)` | Adds another mesh's triangles |
| `transform(offset, rotation, scale)` | Moves, turns and scales every vertex |
| `weld(tolerance)` | Merges vertices closer than `tolerance` |
| `flipWinding()` | Turns every triangle and normal over |
| `recalculateNormals()`, `recalculateTangents()` | Work out the normals, and the tangents from the uvs |
| `triangleCount()`, `getBounds()` (`bounds.center()`, `bounds.extents()`, and its `min`, `max` and `empty`), `valid()` | Describe the mesh |
| `clear()` | Empties every list |
| `vertices`, `normals`, `uvs`, `indices` | Its lists, three indices per triangle |
{% endtab %}
{% tab title="Unreal" %}
| Member | What it does |
|---|---|
| `AddBox(Center, Size)`, `AddSphere(Center, Radius, Segments, Rings)`, `AddCylinder(Center, Radius, Height, Segments)`, `AddGrid(Center, Size, Cells, Heights)` | Add a shape (returns `false`, and adds nothing, for a size below zero or too many segments) |
| `Append(Other)` | Adds another mesh's triangles |
| `Transform(Offset, Rotation, Scale)` | Moves, turns and scales every vertex |
| `Weld(Tolerance)` | Merges vertices closer than `Tolerance`, and returns how many were removed |
| `FlipWinding()` | Turns every triangle and normal over |
| `RecalculateNormals()`, `RecalculateTangents()` | Work out the normals, and the tangents from the UVs |
| `TriangleCount()`, `GetBounds()` (an `FBox`), `IsValid()` | Describe the mesh |
| `Clear()` | Empties every list |
| `Vertices`, `Normals`, `Tangents`, `UVs`, `Indices` | Its lists, three indices per triangle |
| `GetTriangles()` | The indices in the order Unreal draws them, for local code |

In a Blueprint, they are the nodes under **Cheetah > Match > Mesh**.
{% endtab %}
{% endtabs %}

## Details

### Fill the lists yourself

A mesh is a set of lists, and you can read and fill them directly:

* **The positions**, one per vertex.
* **The indices**, three per triangle, pointing into the positions.
* **The normals, uvs and tangents** (where the table above has them), either one per vertex or none at all. The calls that work them out fill them in.

The mesh is valid when each per-vertex list is empty or as long as the positions, every index is in range, and every point is finite. The table's "valid" call checks this.

A tangent's `w` is the sign of its bitangent.

{% tabs %}
{% tab title="Unity / Godot C#" %}
`RecalculateTangents()` works the tangents out from the normals and the uvs, and returns `false` without them.
{% endtab %}
{% endtabs %}

### Why some points don't weld

Welding only joins vertices whose normals, uvs and tangents are equal too. So tiles added one by one, each with uvs from 0 to 1, never weld.

A navigation mesh doesn't need a weld. It joins triangles where their corners meet. See [Make a grid with blocked cells](navigation.md#make-a-grid-with-blocked-cells).

### Which side is the front

A triangle's front is the side from which its corners go counterclockwise.

{% tabs %}
{% tab title="Unity" %}
Unity draws the clockwise side as the front. To draw the mesh, read each triangle's indices backwards, or call `FlipWinding()` on a copy.
{% endtab %}
{% tab title="Godot" %}
Godot draws the clockwise side as the front. To draw the mesh, read each triangle's indices backwards, or call `flip_winding()` on a copy.
{% endtab %}
{% tab title="Godot C#" %}
Godot draws the clockwise side as the front. To draw the mesh, read each triangle's indices backwards, or call `FlipWinding()` on a copy.
{% endtab %}
{% tab title="Unreal" %}
Unreal draws the clockwise side as the front. To draw the mesh, give `GetTriangles()` to what draws it. This is a Procedural Mesh Component, in `Tick`:

```cpp
Mesh->CreateMeshSection(0, Ground.Vertices, Ground.GetTriangles(), Ground.Normals, Ground.UVs, {}, {}, false);   // a Procedural Mesh Component, in Tick
```
{% endtab %}
{% endtabs %}

## Next

* [Navigation](navigation.md): walk AI over the meshes you build.
* [Endless worlds](endless-worlds.md): generate terrain chunk by chunk as players explore.
