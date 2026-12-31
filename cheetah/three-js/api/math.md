---
description: "API reference of Cheetah for the web. Math that gives the same result on every machine."
---

# Math, random and geometry

To learn how to use this, read [Random numbers](../../simulated-code/random.md) or [Procedural geometry](../../world/geometry.md).

## f32

`type f32 = number`

A 32-bit float. `number` means this in simulated code.

## i32

`type i32 = number`

A 32-bit whole number, like `hp: i32 = 3`.

## Quat

`class Quat`

A rotation. Immutable, so each operation returns a new one.

| Property | What it is |
|---|---|
| `static identity: Quat` | No rotation. |
| `x: f32` | The x of the quaternion, not an angle. |
| `y: f32` | The y of the quaternion, not an angle. |
| `z: f32` | The z of the quaternion, not an angle. |
| `w: f32` | The w of the quaternion. |

| Method | What it does |
|---|---|
| `static axisAngle(axis: Vec3, angle: f32): Quat` | A rotation of `angle` radians about `axis`. |
| `static euler(x: f32, y: f32, z: f32): Quat` | Rotates about z, then x, then y, in radians (Unity's order). |
| `static lookRotation(forward: Vec3, up: Vec3 = Vec3.up): Quat` | The rotation that faces +z along `forward`, with +y toward `up`. Along `up` itself, it's the shortest turn from +z. |
| `mul(q: Quat): Quat` | Applies `q`'s rotation, then this one. |
| `rotate(v: Vec3): Vec3` | `v` rotated by this. |
| `inverse(): Quat` | The rotation that undoes this one. |
| `forward(): Vec3` | The direction this rotation faces (+z). |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `hash(): i32` | A number from 0 to 2147483647, the same on every machine for the same value: `cell.hash() % 6`. |
{% endversion %}

| Method | What it does |
|---|---|
| `equals(q: Quat): boolean` | Whether the two are exactly the same. |
| `toString(): string` | As text, like `(0, 0, 0, 1)`. |

## Vec2

`class Vec2`

A 2D point or direction. Immutable, so each operation returns a new one.

| Property | What it is |
|---|---|
| `static zero: Vec2` | `(0, 0)`. |
| `static one: Vec2` | `(1, 1)`. |
| `x: f32` | Its x. |
| `y: f32` | Its y. |

| Method | What it does |
|---|---|
| `add(v: Vec2): Vec2` | The two added together. |
| `sub(v: Vec2): Vec2` | This one minus the other: the way from `v` to here. |
| `mul(v: Vec2): Vec2` | Multiplies each component by the other's. |
| `scale(s: f32): Vec2` | Multiplies each component by a number. |
| `div(s: f32): Vec2` | Divides each component by a number. |
| `neg(): Vec2` | The opposite way. |
| `dot(v: Vec2): f32` | The dot product: above 0 when the two point the same way, 0 at a right angle, below 0 when they point apart. |
| `length(): f32` | How long it is. |
| `lengthSq(): f32` | Its length times itself, which is cheaper to work out than `length()`. |
| `distance(v: Vec2): f32` | How far it is from here to `v`. |
| `normalized(): Vec2` | The same direction with length 1, or zero for a vector too short to have one. |
| `lerp(to: Vec2, t: f32): Vec2` | The point between here and `to`: `t` is 0 for here, 1 for `to`, and 0.5 for half way. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `hash(): i32` | A number from 0 to 2147483647, the same on every machine for the same value: `cell.hash() % 6`. |
{% endversion %}

| Method | What it does |
|---|---|
| `equals(v: Vec2): boolean` | Whether the two are exactly the same. |
| `toString(): string` | As text, like `(1, 2)`. |

## Vec3

`class Vec3`

A 3D point or direction. Immutable, so each operation returns a new one.

| Property | What it is |
|---|---|
| `static zero: Vec3` | `(0, 0, 0)`. |
| `static one: Vec3` | `(1, 1, 1)`. |
| `static up: Vec3` | `(0, 1, 0)`. |
| `static down: Vec3` | `(0, -1, 0)`. |
| `static right: Vec3` | `(1, 0, 0)`. |
| `static left: Vec3` | `(-1, 0, 0)`. |
| `static forward: Vec3` | +z, the direction an unrotated object faces. |
| `static back: Vec3` | `(0, 0, -1)`. |
| `x: f32` | Its x. |
| `y: f32` | Its y. |
| `z: f32` | Its z. |

| Method | What it does |
|---|---|
| `add(v: Vec3): Vec3` | The two added together. |
| `sub(v: Vec3): Vec3` | This one minus the other: the way from `v` to here. |
| `mul(v: Vec3): Vec3` | Multiplies each component by the other's. |
| `scale(s: f32): Vec3` | Multiplies each component by a number. |
| `div(s: f32): Vec3` | Divides each component by a number. |
| `neg(): Vec3` | The opposite way. |
| `dot(v: Vec3): f32` | The dot product: above 0 when the two point the same way, 0 at a right angle, below 0 when they point apart. |
| `cross(v: Vec3): Vec3` | The cross product: a vector at a right angle to both. |
| `length(): f32` | How long it is. |
| `lengthSq(): f32` | Its length times itself, which is cheaper to work out than `length()`. |
| `distance(v: Vec3): f32` | How far it is from here to `v`. |
| `normalized(): Vec3` | The same direction with length 1, or zero for a vector too short to have one. |
| `lerp(to: Vec3, t: f32): Vec3` | The point between here and `to`: `t` is 0 for here, 1 for `to`, and 0.5 for half way. |
| `moveTowards(to: Vec3, step: f32): Vec3` | Moves up to `step` toward `to`, without passing it. |

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `hash(): i32` | A number from 0 to 2147483647, the same on every machine for the same value: `cell.hash() % 6`. |
{% endversion %}

| Method | What it does |
|---|---|
| `equals(v: Vec3): boolean` | Whether the two are exactly the same. |
| `toString(): string` | As text, like `(1, 2, 3)`. |

## Vector2

`interface Vector2<T>`

A float2 or int2. Reads as a Vec2. Send anything with x and y.

| Property | What it is |
|---|---|
| `x: T` | Its x. |
| `y: T` | Its y. |

## Vector3

`interface Vector3<T>`

A float3 or int3. Reads as a Vec3. Send anything with x, y and z, like a THREE.Vector3.

| Property | What it is |
|---|---|
| `x: T` | Its x. |
| `y: T` | Its y. |
| `z: T` | Its z. |

## Vector4

`interface Vector4<T>`

A float4 or int4. Send anything with x, y, z and w.

| Property | What it is |
|---|---|
| `x: T` | Its x. |
| `y: T` | Its y. |
| `z: T` | Its z. |
| `w: T` | Its w. |

## Geometry

`namespace Geometry`

Builds meshes in simulated code, the same on every machine.

### Geometry.Bounds

`class Geometry.Bounds`

Axis-aligned bounding box of a Geometry.Mesh.

| Property | What it is |
|---|---|
| `min: Vec3` | Its lowest corner. |
| `max: Vec3` | Its highest corner. |
| `empty: boolean` | Whether there was nothing to put a box around. |

| Method | What it does |
|---|---|
| `center(): Vec3` | The middle of the box, or zero if it's empty. |
| `extents(): Vec3` | Half of the box's size, or zero if it's empty. |

### Geometry.Mesh

`class Geometry.Mesh`

Procedural mesh built deterministically in simulated code.

| Property | What it is |
|---|---|
| `vertices: Vec3[]` | The points of the mesh. |
| `normals: Vec3[]` | The way each vertex faces: one for each vertex, or empty. |
| `uvs: Vec2[]` | Where each vertex is in the texture: one for each vertex, or empty. |
| `indices: i32[]` | The triangles, as three indices into `vertices` each. |

| Method | What it does |
|---|---|
| `clear(): void` | Removes everything from the mesh. |
| `addBox(center: Vec3, size: Vec3): void` | Adds a box around a center, with hard edges. Only in simulated code. |
| `addGrid(cellsX: i32, cellsZ: i32, size: Vec2, heights?: f32[] \| null): void`<br>`addGrid(center: Vec3, size: Vec2, cellsX: i32, cellsZ: i32, heights?: f32[] \| null): void` | Adds flat ground, cut into squares each way. Heights raise its points, one for each corner: row by row along x, then the next z. Only in simulated code. |
| `addSphere(center: Vec3, radius: f32, segments: i32, rings: i32): void` | Adds a sphere, with segments around it (3 or more) and rings from top to bottom (2 or more). Only in simulated code. |
| `addCylinder(center: Vec3, radius: f32, height: f32, segments: i32): void` | Adds an upright cylinder with both ends closed, with 3 to 1,024 segments around it. Only in simulated code. |
| `append(other: Mesh): void` | Adds another mesh's vertices and triangles to this one. Only in simulated code. |
| `weld(tolerance: f32 = 0): void` | Makes vertices that are closer than the tolerance into one, if their normals and UVs are the same too. Only in simulated code. |
| `recalculateNormals(): void` | Works out each vertex's normal from its triangles. Vertices that weren't welded keep a hard edge. Only in simulated code. |
| `recalculateTangents(): void` | Works out each vertex's tangent from its UV and normal. Nothing changes if either is missing. Only in simulated code. |
| `transform(offset: Vec3, rotation: Quat, scale: Vec3): void` | Scales every vertex, then turns it, then moves it. Only in simulated code. |
| `flipWinding(): void` | Turns every triangle and normal over, so the front becomes the back. Only in simulated code. |
| `triangleCount(): i32` | How many triangles the mesh has. |
| `getBounds(): Bounds` | The smallest box around every vertex. Only in simulated code. |
| `valid(): boolean` | Whether the mesh is whole: every index is a vertex's, every point is a real number, and each list has one value for each vertex or is empty. Only in simulated code. |
