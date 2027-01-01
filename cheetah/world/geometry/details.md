---
description: Every call to build and change a mesh in simulated code, and how to fill or draw its lists.
---

# Mesh calls

A mesh is a set of lists that you fill with these calls, or by hand. Use it as [ground](../geometry.md), or for [agents](../navigation/ground-in-code.md) to walk on.

## All calls

{% tabs %}
{% tab title="Unity" %}
| Call | What it does |
|---|---|
| `AddBox(center, size)` | Adds a box |
| `AddSphere(center, radius, segments, rings)` | Adds a sphere |
| `AddCylinder(center, radius, height, segments)` | Adds a cylinder |
| `AddGrid(center, size, cells, heights)` | Adds a grid, flat or with heights |
| `Append(other)` | Adds another mesh |
| `Transform(offset, rotation, scale)` | Moves, turns and scales everything |
| `Weld(tolerance)` | Joins points that are closer than this |
| `RecalculateNormals()`, `RecalculateTangents()` | Works out the normals or the tangents |
| `FlipWinding()` | Turns the mesh inside out |
| `TriangleCount()` | Gives the number of triangles |
| `GetBounds()` | Gives the box around it, with `Center()`, `Extents()`, `min`, `max` |
| `Valid()` | Checks that the lists fit together |
| `Clear()` | Empties the mesh |
| `vertices`, `indices`, `normals`, `uvs`, `tangents` | The lists |

For the collider, use `Set(mesh)` or `Set(vertices, indices)` on the `PurrMeshCollider`. To remove its shape, use `Clear()` on it.
{% endtab %}
{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `add_box(center, size)` | Adds a box |
| `add_sphere(center, radius, segments, rings)` | Adds a sphere |
| `add_cylinder(center, radius, height, segments)` | Adds a cylinder |
| `add_grid(center, size, cells, heights)` | Adds a grid, flat or with heights |
| `append(other)` | Adds another mesh |
| `transform(offset, rotation, scale)` | Moves, turns and scales everything |
| `weld(tolerance)` | Joins points that are closer than this |
| `recalculate_normals()`, `recalculate_tangents()` | Works out the normals or the tangents |
| `flip_winding()` | Turns the mesh inside out |
| `triangle_count()` | Gives the number of triangles |
| `get_bounds()` | Gives the box around it, with `center()`, `extents()`, `min`, `max` |
| `valid()` | Checks that the lists fit together |
| `clear()` | Empties the mesh |
| `vertices`, `indices`, `normals`, `uvs`, `tangents` | The lists |

For the collider, use `PurrMeshCollider.set_mesh(node, mesh)` or `set_triangles(node, vertices, indices)`. To remove its shape, use `PurrMeshCollider.clear(node)`.
{% endtab %}
{% tab title="Godot C#" %}
| Call | What it does |
|---|---|
| `AddBox(center, size)` | Adds a box |
| `AddSphere(center, radius, segments, rings)` | Adds a sphere |
| `AddCylinder(center, radius, height, segments)` | Adds a cylinder |
| `AddGrid(center, size, cells, heights)` | Adds a grid, flat or with heights |
| `Append(other)` | Adds another mesh |
| `Transform(offset, rotation, scale)` | Moves, turns and scales everything |
| `Weld(tolerance)` | Joins points that are closer than this |
| `RecalculateNormals()`, `RecalculateTangents()` | Works out the normals or the tangents |
| `FlipWinding()` | Turns the mesh inside out |
| `TriangleCount()` | Gives the number of triangles |
| `GetBounds()` | Gives the box around it, with `Center()`, `Extents()`, `Min`, `Max` |
| `Valid()` | Checks that the lists fit together |
| `Clear()` | Empties the mesh |
| `Vertices`, `Indices`, `Normals`, `Uvs`, `Tangents` | The lists |

For the collider, use `Set(mesh)` or `Set(vertices, indices)` on the `PurrMeshCollider`. To remove its shape, use `Clear()` on it.
{% endtab %}
{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `addBox(center, size)` | Adds a box |
| `addSphere(center, radius, segments, rings)` | Adds a sphere |
| `addCylinder(center, radius, height, segments)` | Adds a cylinder |
| `addGrid(center, size, cellsX, cellsZ, heights?)` | Adds a grid, flat or with heights |
| `append(other)` | Adds another mesh |
| `transform(offset, rotation, scale)` | Moves, turns and scales everything |
| `weld(tolerance)` | Joins points that are closer than this |
| `recalculateNormals()`, `recalculateTangents()` | Works out the normals or the tangents |
| `flipWinding()` | Turns the mesh inside out |
| `triangleCount()` | Gives the number of triangles |
| `getBounds()` | Gives the box around it, with `center()`, `extents()`, `min`, `max` |
| `valid()` | Checks that the lists fit together |
| `clear()` | Empties the mesh |
| `vertices`, `indices`, `normals`, `uvs` | The lists |

For the collider, use `PurrMeshCollider.set(entity, mesh)` or `set(entity, vertices, indices)`. To remove its shape, use `PurrMeshCollider.clear(entity)`.
{% endtab %}
{% tab title="Unreal" %}
| Call | What it does |
|---|---|
| `AddBox(Center, Size)` | Adds a box |
| `AddSphere(Center, Radius, Segments, Rings)` | Adds a sphere |
| `AddCylinder(Center, Radius, Height, Segments)` | Adds a cylinder |
| `AddGrid(Center, Size, Cells, Heights)` | Adds a grid, flat or with heights |
| `Append(Other)` | Adds another mesh |
| `Transform(Offset, Rotation, Scale)` | Moves, turns and scales everything |
| `Weld(Tolerance)` | Joins points that are closer than this |
| `RecalculateNormals()`, `RecalculateTangents()` | Works out the normals or the tangents |
| `FlipWinding()` | Turns the mesh inside out |
| `TriangleCount()` | Gives the number of triangles |
| `GetBounds()` | Gives an `FBox` |
| `IsValid()` | Checks that the lists fit together |
| `Clear()` | Empties the mesh |
| `Vertices`, `Indices`, `Normals`, `UVs`, `Tangents` | The lists |

For the collider, use `Body->SetMesh(Mesh)` or `SetMesh(Vertices, Indices)`. To remove its shape, use `Body->ClearMesh()`.
{% endtab %}
{% endtabs %}

## Fill the lists yourself

* **The vertices** are the points.
* **The indices** are three per triangle. A triangle's front is the side from which its corners go counterclockwise.
* **Normals, uvs and tangents** are one per point, or none at all.

## Good to know

* **Lengths** are in your engine's units, so in centimeters in Unreal.
* **Joining points needs equal normals and uvs too.** Tiles that you add one by one, each with its own uvs, don't join. A navigation mesh connects them anyway.
* **Tangents need normals and uvs.** Work out the normals first.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* **To draw the lists,** turn the mesh inside out on a copy first. Your engine draws the other side of a triangle as its front.
{% endtab %}
{% tab title="Unreal" %}
* **To draw the mesh,** give `GetTriangles()` to a Procedural Mesh Component. It has the indices in Unreal's order.
{% endtab %}
{% endtabs %}

## Next

* [Walkable ground made in code](../navigation/ground-in-code.md): a raft, a maze or a level you generate.
* [Endless worlds](../endless-worlds.md): make terrain piece by piece as players explore.
