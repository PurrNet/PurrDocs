---
description: Copy a value of every bullet or unit into one array, and draw them together.
---

# Draw thousands of objects

When a game has [thousands of bullets](../many-objects.md#simulate-thousands-of-bullets), an object for each is slow. Copy their positions into one array every frame, and draw them together.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/WeHGlfnyqTU" when="available" %}
{% endtab %}
{% endtabs %}

## Copy the positions

{% tabs %}
{% tab title="Unity" %}
This ordinary script turns each bullet into a matrix. It draws them in groups that fit Unity's default instancing settings:

```csharp
public class BulletDrawer : MonoBehaviour
{
    public Mesh mesh;
    public Material material;
    Matrix4x4[] at = new Matrix4x4[512];

    void LateUpdate()
    {
        var bullets = Match.FindAll<Bullet>();
        if (at.Length < bullets.Count)
            System.Array.Resize(ref at, bullets.Count * 2);
        int count = bullets.CopyTo(
            at, b => Matrix4x4.Translate(b.position));

        var look = new RenderParams(material);
        for (int i = 0; i < count; i += 511)
            Graphics.RenderMeshInstanced(
                look, mesh, 0, at, Mathf.Min(511, count - i), i);
    }
}
```

`CopyTo` also takes one field (`b => b.position`), or no function at all for the whole struct. It fills arrays and spans, such as `nativeArray.AsSpan()`.
{% endtab %}
{% tab title="Godot" %}
Copy one field of every bullet into a packed array, and give it to a `MultiMesh`. This `Bullet` keeps its position in a variable named `at`:

{% code title="bullet_drawer.gd" %}
```gdscript
extends MultiMeshInstance3D

var positions := PackedVector3Array()


func _process(_delta: float) -> void:
	var count: int = Purr.find_all("Bullet").copy_to(positions, "at")
	if multimesh.instance_count < count:
		multimesh.instance_count = count * 2
	multimesh.visible_instance_count = count
	for i in count:
		multimesh.set_instance_transform(
			i, Transform3D(Basis.IDENTITY, positions[i]))
```
{% endcode %}

`find_all` takes the name of your class, and `copy_to` the name of its variable.
{% endtab %}
{% tab title="Godot C#" %}
Copy the positions into an array, and give them to a `MultiMesh`:

{% code title="BulletDrawer.cs" %}
```csharp
public partial class BulletDrawer : MultiMeshInstance3D
{
    Vector3[] positions = new Vector3[512];

    public override void _Process(double delta)
    {
        var bullets = Match.FindAll<Bullet>();
        if (positions.Length < bullets.Count)
            System.Array.Resize(ref positions, bullets.Count * 2);
        int count = bullets.CopyTo(positions, b => b.Position);

        if (Multimesh.InstanceCount < count)
            Multimesh.InstanceCount = count * 2;
        Multimesh.VisibleInstanceCount = count;
        for (int i = 0; i < count; i++)
            Multimesh.SetInstanceTransform(
                i, new Transform3D(Basis.Identity, positions[i]));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
With Three.js and Babylon.js, `sim.instances` does all of it. See [Draw thousands that look the same](../views/one-view-for-many.md#draw-thousands-that-look-the-same).

For your own renderer, copy one field of every bullet into a buffer. This `Bullet` keeps its position in a field named `at`:

{% code title="bullet-drawer.ts" %}
```ts
import type { Simulation } from "@purrnet/cheetah";
import { Bullet } from "./bullet.js";

let positions = new Float32Array(0);

export function copyBullets(sim: Simulation) {
    const bullets = sim.findAll(Bullet);
    if (positions.length < bullets.count * 3)
        positions = new Float32Array(bullets.count * 6);
    return bullets.copyTo(positions, "at");
}
```
{% endcode %}

It returns how many bullets there are. Each has three numbers in a row: x, y and z.
{% endtab %}
{% tab title="Unreal" %}
Copy one property of every Actor of a class, and give the values to an Instanced Static Mesh or a Niagara system:

```cpp
// In an ordinary Actor, with TArray<FVector3f> Positions as a field
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
const int32 Count = Match->CopyTo("ABullet", "At", Positions);
```

Write the class by its C++ name and the `UPROPERTY` by its own.

In a Blueprint, use the **Copy Match Field** node. Choose the **Class** and the **Field** in its Details. The field can also be the Actor's location, rotation or transform.
{% endtab %}
{% endtabs %}

The values are smoothed, as in any [view](../views.md).

## Copy several values

`Read` gives you every bullet in one callback, so you can fill any layout:

{% tabs %}
{% tab title="Unity" %}
```csharp
bullets.Read(rows =>
{
    int i = 0;
    foreach (ref readonly var b in rows)
        at[i++] = Matrix4x4.TRS(
            b.position, Quaternion.LookRotation(b.velocity), Vector3.one);
});
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
bullets.read(func(bytes: PackedByteArray, stride: int) -> void:
	for i in count:
		# The first variable of Bullet is at byte 0
		var x := bytes.decode_float(i * stride))
```

`stride` is the number of bytes from one bullet to the next.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
bullets.Read(rows =>
{
    int i = 0;
    foreach (ref readonly var b in rows)
        at[i++] = new Transform3D(
            Basis.LookingAt(b.Velocity), b.Position);
});
```
{% endtab %}
{% tab title="Three.js" %}
```ts
bullets.read(rows => {
    const at = rows.field("at");
    for (let i = 0; i < rows.count; i++)
        heights[i] = at(i, 1); // 0 is x, 1 is y, 2 is z
});
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
Match->Read<FVector3f>("ABullet", "At", [&](const auto& Rows)
{
	for (int32 I = 0; I < Rows.Num(); ++I) WriteInstance(I, Rows[I]);
});
```

In Unreal, it reads one property at a time.
{% endtab %}
{% endtabs %}

## Good to know

* **Ask again every frame.** A bullet can move to another place in the array when others spawn or disappear.
* **Use the values inside the callback.** They aren't valid after `Read` returns.

## Next

* [Many objects](../many-objects.md): spawn and move the bullets.
* [Show many objects with one view](../views/one-view-for-many.md): a minimap or name tags.
