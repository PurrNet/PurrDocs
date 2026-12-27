---
description: Make 3D bodies that fall, collide and push each other the same way on every machine.
---

# Physics

Make 3D objects that fall, collide and push each other, the same way on every machine. You set them up with your engine's own tools and move them from your gameplay code.

Making a 2D game? Read [2D physics](../physics-2d/README.md) instead.

{% tabs %}
{% tab title="Unreal" %}
Start with [Physics in Unreal](../../unreal/physics.md). It has the components and the code for Unreal.
{% endtab %}
{% endtabs %}

## Make a crate that falls and lands

A **body** is an object the physics knows about. Its **colliders** give it a shape. You need two bodies: a crate that moves and a floor that doesn't.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/1JigD9rcuPI" when="available" %}

1. Make a floor: any object with a collider and no `PurrRigidbody`. It is static scenery, so it needs nothing else.
2. Make a cube above it. It already has a `BoxCollider`.
3. On the cube, choose **Add Component > PurrNet Cheetah > Purr Rigidbody**.

Play the match. The crate falls and lands on the floor.

`PurrRigidbody` takes the place of Unity's `Rigidbody`. It has the same fields in the Inspector and the same members in code. Don't add a Unity `Rigidbody` too: that one belongs to Unity's own physics, not to the match.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. In your main scene, make a floor: a `StaticBody3D` with a `CollisionShape3D` child.
2. Above it, add a `RigidBody3D` with a `CollisionShape3D` child. Give both shapes a box.

Play the match. The crate falls and lands on the floor. Neither node needs a script to be part of the match.
{% endtab %}
{% tab title="Three.js" %}
Describe each object with `defineEntity`, then spawn both when the match starts:

```ts
import { defineEntity, Events, on, Physics3D, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class CrateState extends Simulated {
    wantsToJump = false;

    @simulate jump(body: Physics3D.Body) {
        if (this.wantsToJump) body.impulse = new Vec3(0, 5, 0);
    }
}

export const Floor = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(40, 1, 40) }),
});

export const Crate = defineEntity({
    crate: CrateState,
    body: new Physics3D.Body({ type: "dynamic" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(1, 1, 1), friction: 0.6, bounce: 0.2 }),
    top: new Physics3D.BoxCollider({ size: new Vec3(0.6, 0.6, 0.6), offset: new Vec3(0, 1.2, 0) }),
});

export class Level extends Simulated {
    @on(Events.Started) static build() {
        Floor.spawn({ position: new Vec3(0, -0.5, 0) });
        Crate.spawn({ position: new Vec3(0, 4, 0), crate: { wantsToJump: true } });
    }
}
```

* `Physics3D.Body` makes an entity a body. The floor's is `static`, so it never moves. The crate's is `dynamic`, so it falls.
* `BoxCollider` gives the body its shape. The crate has two: a 1 meter box, and a smaller one on top. Both are parts of the same body.
* `Level` spawns the floor and the crate once, when the match starts.

`@purrnet/three` moves each entity's model from its body every frame.
{% endtab %}
{% tab title="Unreal" %}
1. Give a simulated Actor some collision: a Box, Sphere or Capsule Collision, or a Static Mesh with simple collision.
2. Add a **Purr Body** to it. That is what lets the physics move it.
3. Put it above a floor in your level. Any mesh that blocks is scenery, so the floor needs nothing.
4. Press **Play**. The crate falls and lands.

Leave **Simulate Physics** off on the components of a simulated Actor.
{% endtab %}
{% endtabs %}

## Push it from code

To make the crate jump, give it an *impulse*: one sudden push. Do it in *simulated* code, which is code that runs as part of the match on every machine.

{% tabs %}
{% tab title="Unity" %}
Add this script to the crate and tick **Wants To Jump**:

```csharp
public class Crate : SimulatedIdentity
{
    public bool wantsToJump;

    [Simulate]
    void Jump()
    {
        var rb = GetComponent<PurrRigidbody>();
        if (wantsToJump)
            rb.AddForce(Vector3.up * 5, ForceMode.Impulse);
    }
}
```

* `[Simulate]` runs `Jump` once every *tick*, a fixed step of the match's time.
* `GetComponent<PurrRigidbody>()` is the crate's body.
* `AddForce` with `ForceMode.Impulse` pushes it upward, on every tick while `wantsToJump` is set.
{% endtab %}
{% tab title="Godot" %}
Save this as `crate.gd` and attach it to the `RigidBody3D`:

{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedRigidBody3D

var wants_to_jump := false


func _ready() -> void:
	Simulated.on(tick, _jump)


func _jump(_delta: float) -> void:
	if wants_to_jump:
		apply_central_impulse(Vector3.UP * 5.0)
```
{% endcode %}

* `SimulatedRigidBody3D` replaces `RigidBody3D`. It lets the crate's script run in the match.
* `Simulated.on(tick, _jump)` runs `_jump` once every *tick*, a fixed step of the match's time.
* `apply_central_impulse` pushes the crate upward, on every tick while `wants_to_jump` is true. It starts false, so set it to true to see the crate jump.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Crate.cs` and attach it to the `RigidBody3D`:

{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedRigidBody3D
{
    public bool WantsToJump;

    [Simulate]
    void Jump()
    {
        if (WantsToJump)
            ApplyCentralImpulse(Vector3.Up * 5f);
    }
}
```
{% endcode %}

* `SimulatedRigidBody3D` replaces `RigidBody3D`. It lets the crate's script run in the match.
* `[Simulate]` runs `Jump` once every *tick*, a fixed step of the match's time.
* `ApplyCentralImpulse` pushes the crate upward, on every tick while `WantsToJump` is true. It starts false, so set it to true to see the crate jump.
{% endtab %}
{% tab title="Three.js" %}
The crate above already does this, in `CrateState`:

* `@simulate` runs `jump` once every *tick*, a fixed step of the match's time.
* The `body` parameter is the crate's own body.
* Setting `body.impulse` pushes it upward, on every tick while `wantsToJump` is true.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Crate.h" %}
```cpp
UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() bool bWantsToJump = false;

	ACrate()
	{
		UBoxComponent* Box = CreateDefaultSubobject<UBoxComponent>(TEXT("Box"));
		Box->SetCollisionProfileName(TEXT("BlockAllDynamic"));
		RootComponent = Box;
		Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
	}

	SIMULATE() void Jump()
	{
		if (bWantsToJump)
			Body->AddImpulse(FVector(0, 0, 500), true);   // true: a change of its speed, whatever it weighs
	}
};
```
{% endcode %}

With `true`, the impulse is a change of speed, whatever the body weighs. Units are Unreal's: centimeters and kilograms.
{% endtab %}
{% endtabs %}

Push the body, or set the body's own position or speed. Don't move the object's transform: the physics writes the transform after each step, so your change would be lost.

## Find what you need

The first three pages cover what most games need.

| You want to | Read |
|---|---|
| Choose a kind of body and its shape | [Bodies and colliders](bodies-and-colliders.md) |
| Push a body, set its speed or send it to a place | [Push and move bodies](moving-bodies.md) |
| Know when two things touch | [Collisions and triggers](touches.md) |
| Check what is below, ahead or nearby | [Raycasts and queries](queries.md) |
| Choose what collides with what | [Layers](layers.md) |
| Walk a player or an NPC | [Characters](character.md) |
| Hold bodies together with hinges, springs or ropes | [Joints](joints.md) |
| Drive a car | [Cars](cars.md) |
| Make shooting fair for players with network delay | [Lag compensation](hitting-what-a-player-saw.md) |
| Read a body from a HUD or a camera, or use your engine's own physics | [Physics outside simulated code](plain-code.md) |
| Compare the behavior with your engine's physics | [Differences from your engine](differences.md) |

## Why the match has its own physics

Every machine runs the same match. When a player's input arrives late, Cheetah rolls the match back and replays the ticks since. The result has to be the same on every machine, down to the last bit.

Your engine's built-in physics can't promise that. It runs on its own clock on each machine, and it can't be rewound and replayed tick by tick. So the match has its own 3D physics, built on the Box3D package. It steps as part of each tick, is replayed with the match, and is checked every tick.

A body's place and speed are part of the match, like any simulated field. A snapshot, a rollback and a player who joins later all have them. Your engine still shows the objects, and the match tells it where they are.

{% tabs %}
{% tab title="Unity" %}
### What stays Unity's

* **Your colliders stay as you made them:** `BoxCollider`, `SphereCollider`, `CapsuleCollider`, `MeshCollider`, `TerrainCollider` and `CharacterController`. The build bakes them into the match's physics.
* **Bodies and joints are the package's:** `PurrRigidbody`, `PurrHingeJoint` and the others. Each has the fields and members of Unity's component of the same name.
* **The code is familiar.** In simulated code you call `Physics.Raycast` and hear `OnCollisionEnter` and `OnTriggerEnter`. The messages need [a mark](touches.md).
* **Unity's own physics runs as your project has it.** An object with a Unity `Rigidbody` belongs to Unity, and the match has nothing of it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Godot's own physics never moves a simulated body. The runner freezes rigid bodies and updates the nodes' transforms from the match.
{% endtab %}
{% tab title="Unreal" %}
Unreal's Chaos can give different results on two machines, so the match doesn't use it. It steps Box3D over the same collision.
{% endtab %}
{% endtabs %}

## Next

* [Bodies and colliders](bodies-and-colliders.md): choose the kind of body and its shape.
* [Push and move bodies](moving-bodies.md): forces, speeds and moving platforms.
* [Collisions and triggers](touches.md): react when things touch.
