---
description: "API reference of Cheetah for Godot. Math that gives the same result on every machine."
---

# Math, random and geometry

To learn how to use this, read [Random numbers](../../simulated-code/random.md) or [Procedural geometry](../../world/geometry.md).

## Geometry

`class Geometry extends Object`

Meshes built in simulated code.

```gdscript
var mesh := Geometry.MeshData.new()
mesh.add_box(Vector3.ZERO, Vector3(2, 1, 2))
mesh.weld(0.001)
mesh.recalculate_normals()
var bounds := mesh.get_bounds()
```

### Geometry.Bounds

`class Geometry.Bounds extends RefCounted`

The smallest box around a mesh, with sides along the axes.

| Property | What it is |
|---|---|
| `min: Vector3 = Vector3.ZERO` | Its lowest corner. |
| `max: Vector3 = Vector3.ZERO` | Its highest corner. |
| `empty: bool = true` | Whether there was nothing to put a box around. |

| Method | What it does |
|---|---|
| `center() -> Vector3` | The middle of the box, or zero if it's empty. |
| `extents() -> Vector3` | Half of the box's size, or zero if it's empty. |

### Geometry.MeshData

`class Geometry.MeshData extends RefCounted`

A mesh made in code: add shapes to it, then give it to a [`PurrMeshCollider`](physics.md#purrmeshcollider), or to [`Navigation.NavMesh.from_mesh`](navigation.md#navigationnavmesh) for AI to walk on.

| Property | What it is |
|---|---|
| `vertices: Array[Vector3] = []` | The points of the mesh. |
| `normals: Array[Vector3] = []` | The way each vertex faces: one for each vertex, or empty. |
| `tangents: Array[Vector4] = []` | What a normal map needs at each vertex: one for each vertex, or empty. `recalculate_tangents` fills it. |
| `uvs: Array[Vector2] = []` | Where each vertex is in the texture: one for each vertex, or empty. |
| `indices: Array[int] = []` | The triangles, as three indices into `vertices` each. |

| Method | What it does |
|---|---|
| `clear() -> void` | Removes everything from the mesh. |
| `add_box(center: Vector3, size: Vector3) -> void` | Adds a box around a point, with hard edges. |
| `add_grid(center: Vector3, size: Vector2, cells: Vector2i, heights: Array[float] = []) -> void` | Adds flat ground around a point, in squares. `heights` has one height for each corner: row by row along x, then the next z. |
| `add_sphere(center: Vector3, radius: float, segments: int, rings: int) -> void` | Adds a sphere, with `segments` around it (3 or more) and `rings` from top to bottom (2 or more). |
| `add_cylinder(center: Vector3, radius: float, height: float, segments: int) -> void` | Adds an upright cylinder with both ends closed, with `segments` around it (3 or more). |
| `append(other: MeshData) -> void` | Adds another mesh's vertices and triangles to this one. |
| `weld(tolerance: float = 0.0) -> void` | Makes vertices that are closer than `tolerance` into one, if their normals and UVs are the same too. |
| `recalculate_normals() -> void` | Works out each vertex's normal from its triangles. Vertices that weren't welded keep a hard edge. |
| `recalculate_tangents() -> void` | Works out each vertex's tangent from its UV and normal. |
| `transform(offset: Vector3, rotation: Quaternion, scale: Vector3) -> void` | Scales every vertex, then turns it, then moves it. |
| `flip_winding() -> void` | Turns every triangle and normal over, so the front becomes the back. |
| `triangle_count() -> int` | How many triangles the mesh has. |
| `get_bounds() -> Bounds` | The smallest box around every vertex. |
| `valid() -> bool` | Whether the mesh is whole: every index is a vertex's, every point is a real number, and each list has one value for each vertex or is empty. |
