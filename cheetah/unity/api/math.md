---
description: "API reference of Cheetah for Unity. Math that gives the same result on every machine."
---

# Math, random and geometry

To learn how to use this, read [Random numbers](../../simulated-code/random.md) or [Procedural geometry](../../world/geometry.md).

## Math

`static class Math`

Math functions that give the same results on every machine.

| Property | What it is |
|---|---|
| `float PI` | Half a turn in radians, about 3.14159. |
| `float TAU` | A full turn in radians, about 6.28319. |
| `float E` | The base of natural logarithms, about 2.71828. |

| Method | What it does |
|---|---|
| `float Abs(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `int`, `int2`, `int3`, `int4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Sign(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `int`, `int2`, `int3`, `int4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Min(float a, float b)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `int`, `int2`, `int3`, `int4`, `Color` | The smaller of `a` and `b`. If one is NaN, gives the other. |
| `float Max(float a, float b)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `int`, `int2`, `int3`, `int4`, `Color` | The larger of `a` and `b`. If one is NaN, gives the other. |
| `float Clamp(float x, float a, float b)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `int`, `int2`, `int3`, `int4`, `Color` | Limits `x` to between `a` and `b`. NaN gives `a`. |
| `float Floor(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Ceil(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Round(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Rounds to the nearest whole number. Halves round to the even one. |
| `float Trunc(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Frac(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | The fractional part: `x - Floor(x)`. |
| `float Sqrt(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Rsqrt(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | 1 / Sqrt(x). |
| `float Saturate(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Clamps between 0 and 1. NaN gives 0. |
| `float Radians(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Converts degrees to radians. |
| `float Degrees(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Converts radians to degrees. |
| `float Sin(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Cos(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Tan(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Asin(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Acos(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Atan(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Atan2(float y, float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | The angle of the point (x, y) in radians. Pass y first. |
| `float Exp(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Exp2(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Log(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Log2(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Log10(float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Pow(float x, float y)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Step(float edge, float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | 1 where `x >= edge`, 0 elsewhere. |
| `float Lerp(float a, float b, float t)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Blends from `a` to `b` by `t`: `a + (b - a) * t`. |
| `float Unlerp(float a, float b, float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | The `t` for which Lerp(a, b, t) gives `x`. |
| `float SmoothStep(float a, float b, float x)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4`, `Color` | Blends smoothly from 0 to 1 as `x` goes from `a` to `b`. |
| `float ToLinear(float value)`<br>`float3 ToLinear(float3 value)`<br>`Color ToLinear(Color value)` | Converts sRGB to linear light. RGB is clamped to 0 to 1 and NaN gives 0. A color keeps its alpha. |
| `float ToDisplay(float value)`<br>`float3 ToDisplay(float3 value)`<br>`Color ToDisplay(Color value)` | Converts linear light to sRGB. RGB is clamped to 0 to 1 and NaN gives 0. A color keeps its alpha. |
| `float Dot(float2 a, float2 b)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4`, `quaternion` | The dot product: above 0 where both point the same way, 0 at a right angle, below 0 where they point apart. |
| `float Length(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The vector's length. |
| `float LengthSq(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The vector's length squared. It is cheaper than [`Length`](attributes.md#length) when you only compare lengths. |
| `float Distance(float2 a, float2 b)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The distance between two points. |
| `float DistanceSq(float2 a, float2 b)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The distance between two points, squared. It is cheaper than `Distance` when you only compare distances. |
| `float2 Normalize(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The vector scaled to length 1, or zero if it is too short to have a direction. |
| `float2 Reflect(float2 direction, float2 normal)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The direction after bouncing off a surface. `normal` is the way the surface faces, with length 1. |
| `float Csum(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The sum of the vector's components. |
| `float Cmin(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The vector's smallest component. |
| `float Cmax(float2 vector)`<br>Also takes `float3`, `float4`, `double2`, `double3`, `double4` | The vector's largest component. |
| `float3 Cross(float3 a, float3 b)`<br>`double3 Cross(double3 a, double3 b)` | The cross product: a vector at a right angle to both. |
| `int AsInt(float value)`<br>Also takes `float2`, `float3`, `float4` | The same 32 bits read as an int. `Math.AsFloat` reverses it. |
| `float AsFloat(int bits)`<br>Also takes `int2`, `int3`, `int4` | The same 32 bits read as a float. `Math.AsInt` reverses it. |
| `int Hash(int value)`<br>Also takes `int2`, `int3`, `int4` | A random-looking int from 0 to 2147483647. The same value always gives the same number: `Math.Hash(int3(x, y, seed)) % 6`. |
| `int Hash(long value)` | A random-looking int from 0 to 2147483647. The same value always gives the same number. |
| `int Hash(float value)`<br>Also takes `float2`, `float3`, `float4`, `double`, `double2`, `double3`, `double4` | A random-looking int from 0 to 2147483647. The same value always gives the same number. 0 and -0 give different ones. |
| `float Perlin(float2 point, int seed = 0)`<br>`float Perlin(float3 point, int seed = 0)` | Smooth Perlin noise from -1 to 1, with features about one unit across. Scale the point to change their size. Another seed gives different noise. |
| `float Simplex(float2 point, int seed = 0)`<br>`float Simplex(float3 point, int seed = 0)` | Smooth simplex noise from about -1 to 1, with features about one unit across. It shows no grid and is cheaper than Perlin in 3D. Another seed gives different noise. |
| `float2 Cellular(float2 point, int seed = 0)`<br>`float2 Cellular(float3 point, int seed = 0)` | Cellular (Worley) noise: the distance to the nearest point (x) and the second nearest (y), from 0 to about 1.4. `y - x` is 0 on cell borders. Another seed gives different noise. |
| `quaternion Normalize(quaternion rotation)` | The quaternion scaled to length 1, or the identity if it is too short, like one that was never set. |
| `quaternion Mul(quaternion a, quaternion b)`<br>Also takes `float2x2`, `float3x3`, `float4x4`, `double2x2`, `double3x3`, `double4x4` | Combines both: the result applies `b`, then `a`. |
| `float3 Mul(quaternion rotation, float3 vector)` | The vector turned by the rotation. |
| `float3 Rotate(quaternion rotation, float3 vector)` | The vector turned by the rotation. |
| `quaternion Inverse(quaternion rotation)` | The rotation that undoes this one. |
| `quaternion Conjugate(quaternion rotation)` | The rotation that undoes this one, if its length is 1. It is cheaper than `Inverse`. |
| `quaternion Slerp(quaternion a, quaternion b, float t)` | Turns from `a` to `b` by `t`, the shortest way and at an even speed. |
| `quaternion Nlerp(quaternion a, quaternion b, float t)` | Turns from `a` to `b` by `t`, the shortest way. It is cheaper than `Slerp`, but its speed isn't quite even. |
| `float3 Forward(quaternion rotation)` | The way +z points after the rotation. |
| `float3 Up(quaternion rotation)` | The way +y points after the rotation. |
| `float3 Right(quaternion rotation)` | The way +x points after the rotation. |
| `float Angle(quaternion a, quaternion b)` | The angle between two rotations, in radians. |
| `float2 Mul(float2x2 matrix, float2 vector)`<br>Also takes `float3x3`, `float4x4`, `double2x2`, `double3x3`, `double4x4` | The vector multiplied by the matrix. |
| `float2x2 Transpose(float2x2 matrix)`<br>Also takes `float3x3`, `float4x4`, `double2x2`, `double3x3`, `double4x4` | The matrix with its rows and columns swapped. |
| `float2x2 Inverse(float2x2 matrix)`<br>Also takes `float3x3`, `float4x4`, `double2x2`, `double3x3`, `double4x4` | The matrix that undoes this one. A matrix whose determinant is 0 has none. |
| `float Determinant(float2x2 matrix)`<br>Also takes `float3x3`, `float4x4`, `double2x2`, `double3x3`, `double4x4` | How much the matrix scales area or volume. It can't be inverted if this is 0. |
| `float3 Transform(float4x4 matrix, float3 point)`<br>`double3 Transform(double4x4 matrix, double3 point)` | A point through the matrix: scaled, turned and moved. |
| `float3 Rotate(float4x4 matrix, float3 vector)`<br>`double3 Rotate(double4x4 matrix, double3 vector)` | A direction through the matrix: turned and scaled, but not moved. |
| `float EaseIn(float t)` | Eases `t` from 0 to 1, starting slowly. Values outside 0 to 1 are clamped, and NaN gives 0. |
| `float EaseOut(float t)` | Eases `t` from 0 to 1, ending slowly. Good for UI that moves into place. |
| `float EaseInOut(float t)` | Eases `t` from 0 to 1, slow at both ends. Good for moving from one place to another. |
| `float EaseInBack(float t)` | Eases `t` from 0 to 1, moving back a little below 0 before it starts. |
| `float EaseOutBack(float t)` | Eases `t` from 0 to 1, going about 10% past 1 before it settles. |
| `float MoveTowards(float current, float target, float step)`<br>`float2 MoveTowards(float2 current, float2 target, float step)`<br>`float3 MoveTowards(float3 current, float3 target, float step)` | Moves `current` towards `target` by at most `step`, without passing it: `speed = Math.MoveTowards(speed, wanted, 20 * time.dt)`. |
| `float Damp(float current, float target, float rate, float dt)`<br>`float2 Damp(float2 current, float2 target, float rate, float dt)`<br>`float3 Damp(float3 current, float3 target, float rate, float dt)` | Eases `current` towards `target` at the same speed for any frame rate. Higher `rate` is faster: at 10, it covers about two thirds of the way in a tenth of a second. |
| `float DeltaAngle(float from, float to)` | The shortest turn from one angle to another, in radians, from -PI to PI. |
| `float WrapAngle(float angle)` | The same angle, wrapped to between -PI and PI. |
| `float MoveTowardsAngle(float current, float target, float step)` | Turns `current` towards `target` the short way by at most `step` radians: `yaw = Math.MoveTowardsAngle(yaw, wanted, turnSpeed * time.dt)`. Use `Math.WrapAngle` to wrap the result. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `int Hash(Vector2Int value)`<br>`int Hash(Vector3Int value)` | A random-looking int from 0 to 2147483647. The same value always gives the same number: `Math.Hash(cell) % 6`. |
{% endversion %}

## Random

`struct Random`

A random number generator. Keep it in a field or a local. It gives the same numbers on every machine.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Random(int seed)` | Creates a generator. The same seed always gives the same numbers. |

| Property | What it is |
|---|---|
| `long state` | The generator's state. Copy it to save your place and set it to return there. 0 means it has no seed yet. |
| `static float value` | A random number from 0 to 1. |
| `static float3 onUnitSphere` | A random direction, as a vector of length 1. |
| `static quaternion rotation` | A random rotation. |

| Method | What it does |
|---|---|
| `int NextInt()` | A random int from 0 to 2147483647. |
| `int NextInt(int max)` | A random int from 0 up to, but not including, `max`: `NextInt(6)` gives 0 to 5. Gives 0 if `max` is 0 or less. |
| `int NextInt(int min, int max)` | A random int from `min` up to, but not including, `max`: `NextInt(1, 7)` rolls a die. Gives `min` if `max` isn't greater. |
| `float NextFloat()` | A random float from 0 up to, but not including, 1. |
| `float NextFloat(float max)` | A random float from 0 up to, but not including, `max`. Gives 0 if `max` is 0 or less. |
| `float NextFloat(float min, float max)` | A random float from `min` up to, but not including, `max`. Gives `min` if `max` isn't greater. |
| `bool NextBool()` | Randomly true or false. |
| `float2 NextFloat2()` | A random point in the unit square, with components from 0 up to 1. |
| `float2 NextFloat2(float2 min, float2 max)` | A random point in the rectangle from `min` to `max`. |
| `float3 NextFloat3()` | A random point in the unit cube, with components from 0 up to 1. |
| `float3 NextFloat3(float3 min, float3 max)` | A random point in the box from `min` to `max`. |
| `float2 NextFloat2Direction()` | A random 2D direction of length 1. |
| `float3 NextFloat3Direction()` | A random 3D direction of length 1. |
| `quaternion NextQuaternionRotation()` | A random rotation. |
| `static int Range(int min, int max)` | A random whole number from `min` up to, but not including, `max`. |
| `static float Range(float min, float max)` | A random number from `min` to `max`. |

## Geometry

`static class Geometry`

Builds meshes in simulated code, the same on every machine.

### Geometry.Bounds

`struct Geometry.Bounds`

The smallest box around a mesh, with sides along the axes.

| Property | What it is |
|---|---|
| `Vector3 min` | Its lowest corner. |
| `Vector3 max` | Its highest corner. |
| `bool empty` | Whether there was nothing to put a box around. |

| Method | What it does |
|---|---|
| `Vector3 Center()` | The middle of the box, or zero if it's empty. |
| `Vector3 Extents()` | Half of the box's size, or zero if it's empty. |

### Geometry.Mesh

`struct Geometry.Mesh`

A mesh made in code: add shapes to it, then give it to a [`PurrMeshCollider`](physics.md#purrmeshcollider), or to [`Navigation.NavMesh.FromMesh`](navigation.md#navigationnavmesh) for AI to walk on.

| Property | What it is |
|---|---|
| `List<Vector3> vertices` | The points of the mesh. |
| `List<Vector3> normals` | The way each vertex faces: one for each vertex, or empty. |
| `List<Vector4> tangents` | What a normal map needs at each vertex: one for each vertex, or empty. `RecalculateTangents` fills it. |
| `List<Vector2> uvs` | Where each vertex is in the texture: one for each vertex, or empty. |
| `List<int> indices` | The triangles, as three indices into `vertices` each. |

| Method | What it does |
|---|---|
| `int TriangleCount()` | How many triangles the mesh has. |
| `void Clear()` | Removes everything from the mesh. |
| `Geometry.Bounds GetBounds()` | The smallest box around every vertex. |
| `bool Valid()` | Whether the mesh is whole: every index is a vertex's, every point is a real number, and each list has one value for each vertex or is empty. |
| `bool AddBox(Vector3 center, Vector3 size)` | Adds a box around `center`, with hard edges. False, and nothing is added, if a size is below 0. |
| `bool AddGrid(Vector3 center, Vector2 size, Vector2Int cells, List<float> heights = null)` | Adds flat ground around `center`, `cells` squares each way. `heights` raises its points, one for each corner: row by row along x, then the next z. False, and nothing is added, if there is less than 1 or more than 1,024 squares a side, or the wrong number of heights. |
| `bool AddSphere(Vector3 center, float radius, int segments, int rings)` | Adds a sphere, with `segments` around it (3 or more) and `rings` from top to bottom (2 or more). False, and nothing is added, if a number is out of range. |
| `bool AddCylinder(Vector3 center, float radius, float height, int segments)` | Adds an upright cylinder with both ends closed, with `segments` around it, from 3 to 1,024. False, and nothing is added, if a number is out of range. |
| `void Append(Geometry.Mesh other)` | Adds another mesh's vertices and triangles to this one. |
| `int Weld(float tolerance = 0)` | Makes vertices that are closer than `tolerance` into one, if their normals and UVs are the same too. Returns how many it removed. |
| `void RecalculateNormals()` | Works out each vertex's normal from its triangles. Vertices that weren't welded keep a hard edge. |
| `bool RecalculateTangents()` | Works out each vertex's tangent from its UV and normal. False, and nothing changes, if either is missing. |
| `void Transform(Vector3 offset, Quaternion rotation, Vector3 scale)` | Scales every vertex, then turns it, then moves it. |
| `void FlipWinding()` | Turns every triangle and normal over, so the front becomes the back. |

## Grid2

`struct Grid2<T>`

A 2D grid of cells with a fixed or open size: `cells[x, y]`, `cells.size`.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Grid2(int width, int height)` | Creates a grid with this many cells. A size of 0 leaves that axis open. |

| Property | What it is |
|---|---|
| `T this[int x, int y]` | The cell at (x, y). |
| `T this[int2 at]` | The cell at `at`. |
| `int2 size` | The grid's size, with 0 for an open axis. |

| Method | What it does |
|---|---|
| `IEnumerator<int2> GetEnumerator()` | Every cell's position: `foreach (var at in grid)`. |
| `void Clear()` | Sets every cell to zero and keeps the size. |
| `List<byte> ToBytes()` | Saves the grid to bytes. `FromBytes` reads them back. |
| `static Grid2<T> FromBytes(List<byte> bytes)` | Reads a grid from bytes made by `ToBytes`. Fails with [`IOError.InvalidData`](data.md#ioerror). |

## Grid3

`struct Grid3<T>`

A 3D grid of cells: `cells[x, y, z]`, `cells.size`.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Grid3(int width, int height, int depth)` | Creates a grid with this many cells. A size of 0 leaves that axis open. |

| Property | What it is |
|---|---|
| `T this[int x, int y, int z]` | The cell at (x, y, z). |
| `T this[int3 at]` | The cell at `at`. |
| `int3 size` | The grid's size, with 0 for an open axis. |

| Method | What it does |
|---|---|
| `void Clear()` | Sets every cell to zero and keeps the size. |
| `List<byte> ToBytes()` | Saves the grid to bytes. `FromBytes` reads them back. |
| `static Grid3<T> FromBytes(List<byte> bytes)` | Reads a grid from bytes made by `ToBytes`. Fails with [`IOError.InvalidData`](data.md#ioerror). |

## Mesh

`struct Mesh<V>`

A static mesh: its vertices and triangles.

| Property | What it is |
|---|---|
| `List<V> vertices` | The mesh asset's vertices. |
| `List<int> indices` | The mesh asset's triangles, as three indices into `vertices` each. |

| Method | What it does |
|---|---|
| `static Mesh<V> Decode(List<byte> bytes)` | Reads a static mesh from the bytes of a .glb, .obj or .gltf with embedded buffers. Fails with [`IOError.InvalidData`](data.md#ioerror). |

## Pose

`struct Pose`

The transform of every bone. Sample clips into it, blend it, or edit bones.

| Property | What it is |
|---|---|
| `Skeleton skeleton` | The skeleton this pose is for. |
| `ref BoneTransform this[Bone bone]` | A bone's transform relative to its parent: `pose[head].rotation = ...` changes it. |

| Method | What it does |
|---|---|
| `void Sample(Animation animation, float seconds, Playback playback = Clamp)` | Samples `animation` into this pose. A clip from another file is matched by bone names. |
| `void Blend(Pose other, float weight)` | Blends this pose towards `other` by `weight`, from 0 to 1. Both must use the same skeleton. |
| `float4x4 Model(Bone bone)` | A bone's matrix in model space, for attaching things to it. |
| `List<float4x4> Models()` | Every bone's `Model` matrix, by `bone.index`. |
| `bool Retarget(Pose source, RetargetMap mapping)` | Copies the motion of `source` to this pose with a retarget map. Returns false and changes nothing if it can't. |

## Vertex

`struct Vertex`

A corner of a 2D mesh.

| Property | What it is |
|---|---|
| `float2 position` | Where it is. |
| `float2 uv` | Its place in the texture. |
| `Color color` | Its color. Default: `Color.white`. |

## Vertex3

`struct Vertex3`

A corner of a 3D mesh.

| Property | What it is |
|---|---|
| `float3 position` | Where it is. |
| `float2 uv` | Its place in the texture. |
| `Color color` | Its color. Default: `Color.white`. |

## ColorExtensions

`static class ColorExtensions`

Extra methods for Color.

| Method | What it does |
|---|---|
| `Color WithAlpha(this Color color, float alpha)` | The color with a different alpha: `glow.WithAlpha(0.5 * fade)`. |

## ListExtensions

`static class ListExtensions`

Extra methods for List&lt;T>.

| Method | What it does |
|---|---|
| `void Resize<T>(this List<T> list, int count)` | Changes the list's length to `count`. New items are zero. |

## RectExtensions

`static class RectExtensions`

Extra methods for Rect.

| Method | What it does |
|---|---|
| `Rect Inset(this Rect rect, float amount)` | The rect with every edge moved in by `amount`, or out if it is negative: `slot.Inset(1)`. |
| `Rect MoveInside(this Rect rect, Rect bounds)` | The rect moved just enough to fit inside `bounds`, like a tooltip on the screen: `tip.MoveInside(screen)`. If it is too large, its left or top edge is aligned. |

## StringExtensions

`static class StringExtensions`

Extra methods for text.

| Method | What it does |
|---|---|
| `List<byte> ToBytes(this string text)` | The text's bytes, as UTF-8: what `string.FromBytes` reads back. |

## Colors

`static class Colors`

Makes colors from Unity.Mathematics' vectors.

| Method | What it does |
|---|---|
| `Color Of(float3 rgb, float a)` | A color from its red, green and blue, and its alpha. |
