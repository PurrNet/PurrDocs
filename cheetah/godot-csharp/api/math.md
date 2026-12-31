---
description: "API reference of Cheetah for Godot C#. Math that gives the same result on every machine."
---

# Math, random and geometry

To learn how to use this, read [Random numbers](../../simulated-code/random.md) or [Procedural geometry](../../world/geometry.md).

## Math

`static class Math`

Math functions that give the same results on every machine.

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `float TAU` | A full turn in radians, about 6.28319. |
| `float E` | The base of natural logarithms, about 2.71828. |
{% endversion %}

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `Vector2 Abs(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Vector2I`, `Vector3I`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Sign(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `int`, `Vector2I`, `Vector3I`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Min(Vector2 a, Vector2 b)`<br>Also takes `Vector3`, `Vector4`, `double`, `Vector2I`, `Vector3I`, `Color` | The smaller of `a` and `b`. If one is NaN, gives the other. |
| `Vector2 Max(Vector2 a, Vector2 b)`<br>Also takes `Vector3`, `Vector4`, `double`, `Vector2I`, `Vector3I`, `Color` | The larger of `a` and `b`. If one is NaN, gives the other. |
| `Vector2 Clamp(Vector2 x, Vector2 a, Vector2 b)`<br>Also takes `Vector3`, `Vector4`, `double`, `Vector2I`, `Vector3I`, `Color` | Limits `x` to between `a` and `b`. NaN gives `a`. |
| `Vector2 Floor(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Ceil(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Round(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Rounds to the nearest whole number. Halves round to the even one. |
| `float Trunc(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Frac(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | The fractional part: `x - Floor(x)`. |
| `Vector2 Sqrt(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Rsqrt(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | 1 / Sqrt(x). |
| `float Saturate(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Clamps between 0 and 1. NaN gives 0. |
| `float Radians(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Converts degrees to radians. |
| `float Degrees(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Converts radians to degrees. |
| `Vector2 Sin(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Cos(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Tan(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Asin(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Acos(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Atan(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Atan2(Vector2 y, Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | The angle of the point (x, y) in radians. Pass y first. |
| `Vector2 Exp(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Exp2(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Log(Vector2 x)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Log2(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Log10(float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `Vector2 Pow(Vector2 x, Vector2 y)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Works on numbers, and on each component of vectors and colors. |
| `float Step(float edge, float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | 1 where `x >= edge`, 0 elsewhere. |
| `Vector2 Lerp(Vector2 a, Vector2 b, Vector2 t)`<br>Also takes `Vector3`, `Vector4`, `double`, `Color` | Blends from `a` to `b` by `t`: `a + (b - a) * t`. |
| `float Unlerp(float a, float b, float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | The `t` for which Lerp(a, b, t) gives `x`. |
| `float SmoothStep(float a, float b, float x)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double`, `Color` | Blends smoothly from 0 to 1 as `x` goes from `a` to `b`. |
| `float ToLinear(float value)`<br>`Vector3 ToLinear(Vector3 value)`<br>`Color ToLinear(Color value)` | Converts sRGB to linear light. RGB is clamped to 0 to 1 and NaN gives 0. A color keeps its alpha. |
| `float ToDisplay(float value)`<br>`Vector3 ToDisplay(Vector3 value)`<br>`Color ToDisplay(Color value)` | Converts linear light to sRGB. RGB is clamped to 0 to 1 and NaN gives 0. A color keeps its alpha. |
| `float Distance(Vector2 a, Vector2 b)`<br>`float Distance(Vector3 a, Vector3 b)`<br>`float Distance(Vector4 a, Vector4 b)` | The distance between two points. |
| `float DistanceSq(Vector2 a, Vector2 b)`<br>`float DistanceSq(Vector3 a, Vector3 b)`<br>`float DistanceSq(Vector4 a, Vector4 b)` | The distance between two points, squared. It is cheaper than `Distance` when you only compare distances. |
| `Vector2 Reflect(Vector2 direction, Vector2 normal)`<br>`Vector3 Reflect(Vector3 direction, Vector3 normal)`<br>`Vector4 Reflect(Vector4 direction, Vector4 normal)` | The direction after bouncing off a surface. `normal` is the way the surface faces, with length 1. |
| `float Csum(Vector2 vector)`<br>`float Csum(Vector3 vector)`<br>`float Csum(Vector4 vector)` | The sum of the vector's components. |
| `float Cmin(Vector2 vector)`<br>`float Cmin(Vector3 vector)`<br>`float Cmin(Vector4 vector)` | The vector's smallest component. |
| `float Cmax(Vector2 vector)`<br>`float Cmax(Vector3 vector)`<br>`float Cmax(Vector4 vector)` | The vector's largest component. |
| `float Dot(Vector4 a, Vector4 b)`<br>`float Dot(Quaternion a, Quaternion b)` | The dot product: above 0 where both point the same way, 0 at a right angle, below 0 where they point apart. |
| `float Length(Vector4 vector)` | The vector's length. |
| `float LengthSq(Vector4 vector)` | The vector's length squared. It is cheaper than [`Length`](attributes.md#length) when you only compare lengths. |
| `Vector4 Normalize(Vector4 vector)` | The vector scaled to length 1, or zero if it is too short to have a direction. |
| `float AsFloat(int bits)`<br>`Vector2 AsFloat(Vector2I bits)`<br>`Vector3 AsFloat(Vector3I bits)` | The same 32 bits read as a float. `Math.AsInt` reverses it. |
| `int Hash(int value)`<br>`int Hash(Vector2I value)`<br>`int Hash(Vector3I value)` | A random-looking int from 0 to 2147483647. The same value always gives the same number: `Math.Hash(int3(x, y, seed)) % 6`. |
| `Vector2I AsInt(Vector2 value)`<br>`Vector3I AsInt(Vector3 value)` | The same 32 bits read as an int. `Math.AsFloat` reverses it. |
| `int Hash(long value)` | A random-looking int from 0 to 2147483647. The same value always gives the same number. |
| `int Hash(float value)`<br>Also takes `Vector2`, `Vector3`, `Vector4`, `double` | A random-looking int from 0 to 2147483647. The same value always gives the same number. 0 and -0 give different ones. |
| `float Simplex(Vector2 point, int seed = 0)`<br>`float Simplex(Vector3 point, int seed = 0)` | Smooth simplex noise from about -1 to 1, with features about one unit across. It shows no grid and is cheaper than Perlin in 3D. Another seed gives different noise. |
| `Vector2 Cellular(Vector2 point, int seed = 0)`<br>`Vector2 Cellular(Vector3 point, int seed = 0)` | Cellular (Worley) noise: the distance to the nearest point (x) and the second nearest (y), from 0 to about 1.4. `y - x` is 0 on cell borders. Another seed gives different noise. |
| `float Perlin(Vector3 point, int seed = 0)`<br>`float Perlin(Vector2 point, int seed = 0)` | Smooth Perlin noise from -1 to 1, with features about one unit across. Scale the point to change their size. Another seed gives different noise. |
| `Quaternion Mul(Quaternion a, Quaternion b)`<br>`Basis Mul(Basis a, Basis b)` | Combines both: the result applies `b`, then `a`. |
| `Vector3 Mul(Quaternion rotation, Vector3 vector)` | The vector turned by the rotation. |
| `Vector3 Rotate(Quaternion rotation, Vector3 vector)` | The vector turned by the rotation. |
| `Quaternion Inverse(Quaternion rotation)` | The rotation that undoes this one. |
| `Quaternion Conjugate(Quaternion rotation)` | The rotation that undoes this one, if its length is 1. It is cheaper than `Inverse`. |
| `Quaternion Slerp(Quaternion a, Quaternion b, float t)` | Turns from `a` to `b` by `t`, the shortest way and at an even speed. |
| `Quaternion Nlerp(Quaternion a, Quaternion b, float t)` | Turns from `a` to `b` by `t`, the shortest way. It is cheaper than `Slerp`, but its speed isn't quite even. |
| `Vector3 Up(Quaternion rotation)` | The way +y points after the rotation. |
| `Vector3 Right(Quaternion rotation)` | The way +x points after the rotation. |
| `float Angle(Quaternion a, Quaternion b)` | The angle between two rotations, in radians. |
| `Vector3 Mul(Basis matrix, Vector3 vector)` | The vector multiplied by the matrix. |
| `Basis Transpose(Basis matrix)` | The matrix with its rows and columns swapped. |
| `Basis Inverse(Basis matrix)` | The matrix that undoes this one. A matrix whose determinant is 0 has none. |
| `float Determinant(Basis matrix)` | How much the matrix scales area or volume. It can't be inverted if this is 0. |
| `float EaseIn(float t)` | Eases `t` from 0 to 1, starting slowly. Values outside 0 to 1 are clamped, and NaN gives 0. |
| `float EaseOut(float t)` | Eases `t` from 0 to 1, ending slowly. Good for UI that moves into place. |
| `float EaseInOut(float t)` | Eases `t` from 0 to 1, slow at both ends. Good for moving from one place to another. |
| `float EaseInBack(float t)` | Eases `t` from 0 to 1, moving back a little below 0 before it starts. |
| `float EaseOutBack(float t)` | Eases `t` from 0 to 1, going about 10% past 1 before it settles. |
| `float MoveTowards(float current, float target, float step)`<br>`Vector2 MoveTowards(Vector2 current, Vector2 target, float step)`<br>`Vector3 MoveTowards(Vector3 current, Vector3 target, float step)` | Moves `current` towards `target` by at most `step`, without passing it: `speed = Math.MoveTowards(speed, wanted, 20 * time.dt)`. |
| `float Damp(float current, float target, float rate, float dt)`<br>`Vector2 Damp(Vector2 current, Vector2 target, float rate, float dt)`<br>`Vector3 Damp(Vector3 current, Vector3 target, float rate, float dt)` | Eases `current` towards `target` at the same speed for any frame rate. Higher `rate` is faster: at 10, it covers about two thirds of the way in a tenth of a second. |
| `float DeltaAngle(float from, float to)` | The shortest turn from one angle to another, in radians, from -PI to PI. |
| `float WrapAngle(float angle)` | The same angle, wrapped to between -PI and PI. |
| `float MoveTowardsAngle(float current, float target, float step)` | Turns `current` towards `target` the short way by at most `step` radians: `yaw = Math.MoveTowardsAngle(yaw, wanted, turnSpeed * time.dt)`. Use `Math.WrapAngle` to wrap the result. |
{% endversion %}

| Method | What it does |
|---|---|
| `float Sin(float x)` | The sine of an angle in radians. |
| `float Cos(float x)` | The cosine of an angle in radians. |
| `float Tan(float x)` | The tangent of an angle in radians. |
| `float Asin(float x)` | The angle in radians whose sine is `x`. |
| `float Acos(float x)` | The angle in radians whose cosine is `x`. |
| `float Atan(float x)` | The angle in radians whose tangent is `x`. |
| `float Atan2(float y, float x)` | The angle of the point (x, y) in radians. Pass y first. |
| `float Sqrt(float x)` | The square root. |
| `float Pow(float a, float b)` | `a` raised to the power `b`. |
| `float Exp(float x)` | `e` raised to the power `x`. |
| `float Log(float x)` | The natural logarithm. |
| `float Abs(float x)`<br>`int Abs(int x)` | The number without its sign. |
| `float Sign(float x)` | 1 above 0, -1 below 0, and 0 for 0. |
| `float Floor(float x)` | Rounds down to a whole number. |
| `float Ceil(float x)` | Rounds up to a whole number. |
| `float Round(float x)` | Rounds to the nearest whole number. Halves round to the even one. |
| `float Min(float a, float b)`<br>`int Min(int a, int b)` | The smaller of the two. |
| `float Max(float a, float b)`<br>`int Max(int a, int b)` | The larger of the two. |
| `float Clamp(float x, float a, float b)`<br>`int Clamp(int x, int a, int b)` | Limits `x` to between `a` and `b`. |
| `float Lerp(float a, float b, float t)`<br>`Vector2 Lerp(Vector2 a, Vector2 b, float t)`<br>`Vector3 Lerp(Vector3 a, Vector3 b, float t)` | Blends from `a` to `b` by `t`: `a + (b - a) * t`. |
| `float Length(Vector2 v)`<br>`float Length(Vector3 v)` | The vector's length. |
| `float LengthSq(Vector2 v)`<br>`float LengthSq(Vector3 v)` | The vector's length squared. It is cheaper than [`Length`](attributes.md#length) when you only compare lengths. |
| `Vector2 Normalize(Vector2 v)`<br>`Vector3 Normalize(Vector3 v)` | The vector scaled to length 1, or zero if it has no length. |
| `Quaternion Normalize(Quaternion q)` | The quaternion scaled to length 1, or the identity if it has no length. |
| `float Dot(Vector2 a, Vector2 b)`<br>`float Dot(Vector3 a, Vector3 b)` | The dot product: above 0 where both point the same way, 0 at a right angle, below 0 where they point apart. |
| `Vector3 Cross(Vector3 a, Vector3 b)` | The cross product: a vector at a right angle to both. |
| `int AsInt(float x)` | The same 32 bits read as an int. |

{% version range="<0.47.0" %}
| Method | What it does |
|---|---|
| `float Perlin(Vector2 p)` | Smooth Perlin noise from -1 to 1, with features about one unit across. Scale the point to change their size. Another seed gives different noise. |
{% endversion %}

| Constant | What it means |
|---|---|
| `float PI = 3.1415927` | Half a turn in radians, about 3.14159. |

## Random

`static class Random`

The match's random numbers, the same on every machine.

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `float Value` | A random number from 0 to 1. |
| `Vector3 OnUnitSphere` | A random direction, as a vector of length 1. |
| `Vector2 InsideUnitCircle` | A random point in a circle of radius 1. |
| `Vector3 InsideUnitSphere` | A random point in a sphere of radius 1. |
| `Quaternion Rotation` | A random rotation. |
{% endversion %}

| Method | What it does |
|---|---|
| `float NextFloat()` | A random number from 0 to 1. |
| `int NextInt()` | A random whole number from 0 up. |
| `int Range(int min, int max)` | A random whole number from `min` up to, but not including, `max`. |
| `float Range(float min, float max)` | A random number from `min` to `max`. |

## Geometry

`static class Geometry`

Builds meshes in simulated code, the same on every machine.

### Geometry.Bounds

`struct Geometry.Bounds`

The smallest box around a mesh, with sides along the axes.

| Property | What it is |
|---|---|
| `Vector3 Min` | Its lowest corner. |
| `Vector3 Max` | Its highest corner. |
| `bool Empty` | Whether there was nothing to put a box around. |

| Method | What it does |
|---|---|
| `Vector3 Center()` | The middle of the box, or zero if it's empty. |
| `Vector3 Extents()` | Half of the box's size, or zero if it's empty. |

### Geometry.Mesh

`struct Geometry.Mesh`

A mesh made in code: add shapes to it, then give it to a [`PurrMeshCollider`](physics.md#purrmeshcollider), or to [`Navigation.NavMesh.FromMesh`](navigation.md#navigationnavmesh) for AI to walk on.

| Property | What it is |
|---|---|
| `List<Vector3> Vertices` | The points of the mesh. |
| `List<Vector3> Normals` | The way each vertex faces: one for each vertex, or empty. |
| `List<Vector4> Tangents` | What a normal map needs at each vertex: one for each vertex, or empty. `RecalculateTangents` fills it. |
| `List<Vector2> Uvs` | Where each vertex is in the texture: one for each vertex, or empty. |
| `List<int> Indices` | The triangles, as three indices into `Vertices` each. |

| Method | What it does |
|---|---|
| `int TriangleCount()` | How many triangles the mesh has. |
| `void Clear()` | Removes everything from the mesh. |
| `Geometry.Bounds GetBounds()` | The smallest box around every vertex. |
| `bool Valid()` | Whether the mesh is whole: every index is a vertex's, every point is a real number, and each list has one value for each vertex or is empty. |
| `bool AddBox(Vector3 center, Vector3 size)` | Adds a box around `center`, with hard edges. False, and nothing is added, if a size is below 0. |
| `bool AddGrid(Vector3 center, Vector2 size, Vector2I cells, List<float> heights = null)` | Adds flat ground around `center`, `cells` squares each way. `heights` raises its points, one for each corner: row by row along x, then the next z. False, and nothing is added, if there is less than 1 or more than 1,024 squares a side, or the wrong number of heights. |
| `bool AddSphere(Vector3 center, float radius, int segments, int rings)` | Adds a sphere, with `segments` around it (3 or more) and `rings` from top to bottom (2 or more). False, and nothing is added, if a number is out of range. |
| `bool AddCylinder(Vector3 center, float radius, float height, int segments)` | Adds an upright cylinder with both ends closed, with `segments` around it, from 3 to 1,024. False, and nothing is added, if a number is out of range. |
| `void Append(Geometry.Mesh other)` | Adds another mesh's vertices and triangles to this one. |
| `int Weld(float tolerance = 0)` | Makes vertices that are closer than `tolerance` into one, if their normals and UVs are the same too. Returns how many it removed. |
| `void RecalculateNormals()` | Works out each vertex's normal from its triangles. Vertices that weren't welded keep a hard edge. |
| `bool RecalculateTangents()` | Works out each vertex's tangent from its UV and normal. False, and nothing changes, if either is missing. |
| `void Transform(Vector3 offset, Quaternion rotation, Vector3 scale)` | Scales every vertex, then turns it, then moves it. |
| `void FlipWinding()` | Turns every triangle and normal over, so the front becomes the back. |
