---
description: "API reference of Cheetah for Godot C#. The match's 3D physics: bodies, colliders, joints, cars and queries."
---

# 3D physics

To learn how to use this, read [Physics](../../world/physics/README.md).

## PurrMeshCollider

`class PurrMeshCollider : Node3D`

A collider for a mesh made in simulated code, like ground built from the match's seed.

| Method | What it does |
|---|---|
| `void Set(Geometry.Mesh mesh)` | Collides as this mesh from now on. Simulated code only. |
| `void Set(List<Vector3> vertices, List<int> indices)` | Collides as these triangles from now on: three indices into `vertices` each. Simulated code only. |
| `void Clear()` | Removes the mesh, so nothing collides with it. Simulated code only. |
