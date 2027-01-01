---
description: Build ground from boxes, spheres, cylinders and height grids in code, the same on every machine.
---

# Procedural geometry

Build a mesh in simulated code, and use it as ground to stand on. It comes out the same on every machine.

## Make ground from heights

{% tabs %}
{% tab title="Unity" %}
Add this script and a `PurrMeshCollider` to an object without a `PurrRigidbody`. It makes a slope with a pillar on it:

```csharp
public class Island : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var heights = new List<float>();
        for (int z = 0; z <= 8; z++)
            for (int x = 0; x <= 8; x++)
                heights.Add(0.25f * (x + z));

        var size = new Vector2(16, 16);
        var cells = new Vector2Int(8, 8);

        var mesh = new Geometry.Mesh();
        mesh.AddGrid(Vector3.zero, size, cells, heights);
        mesh.AddCylinder(new Vector3(0, 2, 0), 1.5f, 2, 8);

        GetComponent<PurrMeshCollider>().Set(mesh);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Attach this script to a `StaticBody3D`. It makes a slope with a pillar on it:

{% code title="island.gd" %}
```gdscript
class_name Island
extends SimulatedIdentity


#@on(early_spawned)
func _build() -> void:
	var heights: Array[float] = []
	for z in 9:
		for x in 9:
			heights.append(0.25 * (x + z))

	var size := Vector2(16.0, 16.0)
	var cells := Vector2i(8, 8)

	var mesh := Geometry.MeshData.new()
	mesh.add_grid(Vector3.ZERO, size, cells, heights)
	mesh.add_cylinder(Vector3(0.0, 2.0, 0.0), 1.5, 2.0, 8)

	PurrMeshCollider.set_mesh(self, mesh)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to a `StaticBody3D`. It makes a slope with a pillar on it:

{% code title="Island.cs" %}
```csharp
public partial class Island : SimulatedStaticBody3D
{
    [On<Events.EarlySpawned>]
    void Prepare() => AddComponent(new PurrMeshCollider());

    [On<Events.Spawned>]
    void Build(PurrMeshCollider collider)
    {
        var heights = new List<float>();
        for (int z = 0; z <= 8; z++)
            for (int x = 0; x <= 8; x++)
                heights.Add(0.25f * (x + z));

        var size = new Vector2(16, 16);
        var cells = new Vector2I(8, 8);

        var mesh = new Geometry.Mesh();
        mesh.AddGrid(Vector3.Zero, size, cells, heights);
        mesh.AddCylinder(new Vector3(0, 2, 0), 1.5f, 2, 8);

        collider.Set(mesh);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
This entity makes a slope with a pillar on it. The mesh needs a static body beside it:

{% code title="island.ts" %}
```ts
import {
    defineEntity, Events, Geometry, on, Physics3D, PurrMeshCollider,
    Simulated, Vec2, Vec3, type f32,
} from "@purrnet/cheetah";

export class IslandState extends Simulated {
    @on(Events.EarlySpawned) build() {
        const heights: f32[] = [];
        for (let z = 0; z <= 8; z++)
            for (let x = 0; x <= 8; x++)
                heights.push(0.25 * (x + z));

        const mesh = new Geometry.Mesh();
        mesh.addGrid(Vec3.zero, new Vec2(16, 16), 8, 8, heights);
        mesh.addCylinder(new Vec3(0, 2, 0), 1.5, 2, 8);

        PurrMeshCollider.set(this, mesh);
    }
}

export const Island = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    state: IslandState,
});
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Give the Actor a **Purr Body**. This one makes a slope with a pillar on it:

{% code title="Island.h" %}
```cpp
UCLASS()
class AIsland : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere)
	TObjectPtr<UPurrBodyComponent> Body;

	AIsland()
	{
		Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
	}

	ON(Spawned) void Build()
	{
		TArray<float> Heights;
		for (int32 Y = 0; Y <= 8; Y++)
		{
			for (int32 X = 0; X <= 8; X++) Heights.Add(25 * (X + Y));
		}

		const FVector2D Size(1600, 1600);
		const FIntPoint Cells(8, 8);

		FMatchMesh Mesh;
		Mesh.AddGrid(FVector::ZeroVector, Size, Cells, Heights);
		Mesh.AddCylinder(FVector(0, 0, 200), 150, 200, 8);

		Body->SetMesh(Mesh);
	}
};
```
{% endcode %}

In a Blueprint, use the nodes under **Cheetah > Match > Mesh**.
{% endtab %}
{% endtabs %}

The heights are one per corner, so a grid of 8 by 8 cells needs 9 by 9 of them, row by row. For flat ground, leave them out.

## Good to know

* **The collider is invisible.** Draw the ground yourself, for example from the same heights. [Long work on another thread](../simulated-code/workers.md) shows a terrain mesh.
* **Set the mesh again when it changes.** The collider keeps a copy.
* **It is for ground and walls.** A body that moves can stand on it, but can't have a mesh like this as its own shape.
* **For agents,** give the same mesh to the [navigation](navigation/ground-in-code.md).

{% tabs %}
{% tab title="Godot" %}
* **On a plain `Node3D`,** everything falls through the mesh. The Output panel tells you.
{% endtab %}
{% tab title="Three.js" %}
* **Without a body,** everything falls through the mesh. The console tells you.
{% endtab %}
{% endtabs %}

## Next

* [Mesh calls](geometry/details.md): every shape, and how to fill the lists yourself.
* [Endless worlds](endless-worlds.md): make terrain piece by piece as players explore.
