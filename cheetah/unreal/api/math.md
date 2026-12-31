---
description: "API reference of Cheetah for Unreal. Math that gives the same result on every machine."
---

# Math, random and geometry

To learn how to use this, read [Random numbers](../../simulated-code/random.md) or [Procedural geometry](../../world/geometry.md).

## FMatchMesh

`struct FMatchMesh`

A mesh made in simulated code, the same to the bit on every machine: Ground.AddGrid(FVector::ZeroVector, FVector2D(1600, 1600), FIntPoint(8, 8), Heights). Body->SetMesh(Ground) makes it what the match stands on, and FMatchNavMesh::FromMesh(Ground) what its AI walks over. Keep it in a UPROPERTY, and Tick draws it from its Vertices, its GetTriangles(), Normals and UVs.

| Property | What it is |
|---|---|
| `TArray<FVector> Vertices` | The points its triangles are made of. |
| `TArray<int32> Indices` | Its triangles, three a triangle, as the match has them: each faces the way of the cross product of its first side and its second. GetTriangles() is Unreal's order. |
| `TArray<FVector> Normals` | One a vertex, or none. |
| `TArray<FVector4> Tangents` | One a vertex, or none: along U, and in W, 1 or -1, which way V goes. |
| `TArray<FVector2D> UVs` | One a vertex, or none. |

| Method | What it does |
|---|---|
| `bool IsValid() const` | Whether every index is a vertex's, every point a number, and every list is one a vertex or empty. |
| `FBox GetBounds() const` | The smallest box around it. Its IsValid is 0 for a mesh with no vertex. |
| `TArray<int32> GetTriangles() const` | Its Indices in the order Unreal draws them, for a Procedural Mesh Component's Triangles. This machine's code only. |
| `bool AddBox(const FVector& Center, const FVector& Size)` | False, and nothing is added, for a size below 0. So are the shapes below, and past 1,024 of what they're cut into. |
| `bool AddGrid(const FVector& Center, const FVector2D& Size, const FIntPoint& Cells, const TArray<float>& Heights = TArray<float>())` | Flat ground cut into Cells each way, or a hill where Heights has one for each corner, (X + 1) \* (Y + 1) of them, a row along X, then the next along Y. |
| `bool AddCylinder(const FVector& Center, float Radius, float Height, int32 Segments)` | Upright, along Z. |
| `void Transform(const FVector& Offset, const FQuat& Rotation, const FVector& Scale = FVector(1))` | Every vertex scaled, then turned, then moved. |
| `int32 Weld(float Tolerance)` | Vertices nearer than Tolerance, with the same normal and UV, made one. Gives how many went. |
| `void FlipWinding()` | Each triangle and normal turned over. |
| `bool RecalculateTangents()` | From its UVs and Normals: false, and nothing changed, without both. |
