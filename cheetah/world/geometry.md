---
description: Build meshes in simulated code from boxes, spheres, cylinders and height grids, and use them as ground colliders or navigation meshes.
---

# Procedural geometry

`Geometry.Mesh` builds a mesh in simulated code. You add boxes, spheres, cylinders and height grids together, weld
points that are close, and have the normals and tangents worked out. It uses the match's own math, so a mesh made from
the match's values has exactly the same bits on every machine.

That makes it safe to use for gameplay. Hand the mesh to a mesh collider to make it the ground, or to
`Navigation.NavMesh` so AI can walk over it (see [Navigation](navigation.md)).

Here an island is built when it spawns: a sloping 16 by 16 height grid with a cylinder on top, used as the island's
collider:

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

public partial class Island : SimulatedIdentity
{
    public int Triangles;
    public Vector3 Middle;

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
{% endtabs %}

A grid of 8 by 8 cells has 9 by 9 corners. Its heights are one per corner, a row along x, then the next row along z.
For flat ground, give no heights at all.

## What a mesh has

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
{% endtabs %}

### The lists

A mesh is just its lists, and you can read and fill them yourself as well as through the calls above:

- **the positions**, one per vertex;
- **the indices**, three per triangle, pointing into the positions;
- **the normals, uvs and tangents** (where the table above has them), either one per vertex or none at all. The calls
  that work them out fill them in.

A tangent's `w` is the sign of its bitangent. `Valid()` says whether the lists agree: each per-vertex list is either
empty or as long as the positions, every index is in range, and every point is finite.

{% tabs %}
{% tab title="Unity / Godot C#" %}
`RecalculateTangents()` works the tangents out from the normals and the uvs, and returns `false` without them.
{% endtab %}
{% endtabs %}

### Welding

Welding only joins vertices whose normals, uvs and tangents are equal as well as their positions. So tiles added one by
one, each with uvs from 0 to 1, never weld. A navigation mesh doesn't need a weld anyway: it joins triangles where their
corners meet (see [A grid with blocked cells](navigation.md#a-grid-with-blocked-cells)).

### Which side is the front

A triangle's front is the side from which its corners go counterclockwise.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
Your engine draws the clockwise side as the front. To draw the mesh on this machine, read each triangle's indices
backwards, or call `FlipWinding()` on a copy.
{% endtab %}
{% endtabs %}

## The mesh as a collider

A mesh collider is the shape of a static body, such as the ground or a wall. Dynamic and kinematic bodies don't collide
through a mesh collider of their own. Set the collider again whenever the mesh changes, or clear it.

{% tabs %}
{% tab title="Unity" %}
Add a `PurrMeshCollider` to an object with no dynamic `PurrRigidbody`, and call `Set(mesh)` on it (or
`Set(vertices, indices)`) from simulated code. `Clear()` removes the shape.
{% endtab %}
{% tab title="Godot" %}
- `PurrMeshCollider.set_mesh(node, mesh)` sets it (`set_triangles(node, vertices, indices)` from your own lists), and
  `PurrMeshCollider.clear(node)` removes it.
- Only a `StaticBody3D` collides with a mesh. To spawn pieces of ground, make a scene with a `SimulatedIdentity` root,
  a `StaticBody3D` child and a `SimulatedComponent` child, and set the mesh from a `SimulatedSystem` registered with
  `.before(Stages.PHYSICS)`.
{% endtab %}
{% tab title="Godot C#" %}
Give the entity a `PurrMeshCollider` (`Spawn(new Island(), new PurrMeshCollider())`, or a `PurrMeshCollider` child
node), take it as a parameter, and call `Set(mesh)` on it (or `Set(vertices, indices)`). `Clear()` removes the shape.
{% endtab %}
{% tab title="Three.js" %}
`PurrMeshCollider.set(entity, mesh)` sets it (`set(entity, vertices, indices)` from your own lists), and
`PurrMeshCollider.clear(entity)` removes it.
{% endtab %}
{% endtabs %}

Bodies and colliders in general are covered in [Physics](physics/README.md).

## Next

- [Navigation](navigation.md): walk AI over the meshes you build.
- [Endless worlds](endless-worlds.md): generate terrain chunk by chunk as players explore.
