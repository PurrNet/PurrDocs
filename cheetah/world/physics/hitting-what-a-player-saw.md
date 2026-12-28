---
description: Check a shot against the 3D world as the shooter saw it, so a player who aimed well hits.
---

# Lag compensation: hit what a player saw

Check a shot against the world as the shooter saw it. A player who aims well then hits, even with network delay.

Because of that delay, players always see the others where they were a moment ago. If you check the shot against where they are now, a perfect shot can miss. So Cheetah keeps a short history of the bodies that can be shot, and you check the shot against that earlier moment.

## Rewind a shot

1. Set how many seconds of history to keep.
2. Turn on **rewind** for each body that can be shot.
3. In the shooter's simulated code, ask for the world as its owner saw it, and cast the shot there. The *owner* is the player whose input moves the object.

{% tabs %}
{% tab title="Unity" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Shooter : SimulatedIdentity
{
    public bool hitAny;

    [Simulate]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics.Rewind(out var world)) return;     // too long ago
        hitAny = world.Raycast(transform.position, transform.forward, out var hit, 50f);
    }
}
```

* **History:** `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second.
* **Bodies:** tick **Rewind** on each `PurrRigidbody` or `PurrCharacterController` that can be shot. You can also set `rb.rewind = true` in simulated code.
* **Shot:** `PurrPhysics.Rewind(out var world)` gives the world at the owner's view time. It returns false if that moment is too long ago.
{% endtab %}
{% tab title="Godot" %}
{% code title="marksman.gd" %}
```gdscript
class_name Marksman
extends SimulatedRigidBody3D

var hit_y := 0.0


func _ready() -> void:
	Simulated.on(tick, _fire)


func _fire(_delta: float) -> void:
	var space := Simulated.rewind_3d()
	if space == null:
		return                                  # too long ago, or Max Rewind is 0
	var shot := space.intersect_ray(PhysicsRayQueryParameters3D.create(position, position + Vector3.FORWARD * 50.0))
	if shot:
		hit_y = shot.position.y
```
{% endcode %}

* **History:** set **Project Settings > Cheetah > Max Rewind** to the number of seconds to keep. The default, 0, keeps none.
* **Bodies:** tick **Rewind** in the Inspector of each `SimulatedRigidBody3D`, `SimulatedAnimatableBody3D` or `SimulatedCharacterBody3D` that can be shot. You can also set `rewind = true` in its code.
* **Shot:** `Simulated.rewind_3d()` gives the world at the owner's view time. It is `null` if that moment is too long ago.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Marksman.cs" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public partial class Marksman : SimulatedRigidBody3D
{
    public bool HitAny;

    [Simulate]
    void Fire()
    {
        var space = Simulated.Rewind3D();
        var ray = PhysicsRayQueryParameters3D.Create(Position, Position + Vector3.Forward * 50f);
        var shot = space.IntersectRay(ray);
        HitAny = shot.Count > 0;
    }
}
```
{% endcode %}

* **History:** `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second.
* **Bodies:** tick **Rewind** in the Inspector of each body that can be shot. You can also set `Rewind = true` in its code.
* **Shot:** `Simulated.Rewind3D()` gives the world at the owner's view time. If that moment is too long ago, the casts hit nothing.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { after, Physics3D, simulate, Simulated, Stages, Vec3 } from "@purrnet/cheetah";

export class Marksman extends Simulated {
    hitAny = false;

    @simulate @after(Stages.Physics) fire(body: Physics3D.Body) {
        const from = body.position;
        const shot = Physics3D.raycast(from, from.add(new Vec3(0, 0, -50)), { ignore: this, rewind: true });
        this.hitAny = shot !== null;
    }
}
```

* **History:** `purr({ maxRewind: 0.5 })` in your Vite config keeps half a second.
* **Bodies:** give each body that can be shot `rewind: true`.
* **Shot:** pass `rewind: true` to the query. It looks at the world at the owner's view time.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Shooter.h" %}
```cpp
// Project Settings > Plugins > PurrNet Cheetah > Max Rewind: 0.5
UCLASS()
class AShooter : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() bool bHitAny = false;

	SIMULATE(WithOwner) void Fire()
	{
		if (!Input::WasKeyJustPressed(EKeys::F)) return;
		FMatchRewind Past;
		if (!Match::Rewind(Past)) return;     // too long ago
		FHitResult Hit;
		const FVector From = GetActorLocation();
		bHitAny = Past.LineTrace(Hit, From, From + GetActorForwardVector() * 5000, this, ECC_Pawn);
	}
};
```
{% endcode %}

* **History:** **Project Settings > Plugins > PurrNet Cheetah > Max Rewind** is how many seconds to keep. 0 keeps none.
* **Bodies:** tick **Rewind** on the Purr Body of what can be shot. For a character with a Purr Character Movement, add a Purr Body with its **Type** set to **Kinematic**.
* **Shot:** `Match::Rewind(Past)` is false if that moment is too long ago.
{% endtab %}
{% endtabs %}

## Details

* **Walls still block shots.** Bodies with no history, such as walls and the floor, stay solid where they are now.
* **The history has a limit.** If the shooter's view is further back than the history keeps, you get nothing back.

{% tabs %}
{% tab title="Unity" %}
* **Use a view time from the input.** `PurrPhysics.Rewind(time, out var world)` uses a time your input carries: a `ViewTime` parameter of the method.
* **The rewound `world` has the same queries as `Physics`:**
  * `Raycast`, `RaycastAll` and `Linecast`
  * `SphereCast`, `BoxCast`, `CapsuleCast` and their `All` forms
  * `OverlapSphere`, `OverlapBox` and `OverlapCapsule`
  * `CheckSphere`, `CheckBox` and `CheckCapsule`
{% endtab %}
{% tab title="Godot" %}
* **The rewound space has the same queries as the world's:** `intersect_ray`, `intersect_shape` and `cast_motion`.
{% endtab %}
{% tab title="Godot C#" %}
* **The rewound space has the same queries as the world's:** `IntersectRay`, `IntersectShape` and `CastMotion`.
{% endtab %}
{% tab title="Three.js" %}
* **These queries take `rewind: true`:** `raycast`, `raycastAll`, `cast`, `castAll` and `overlap`.
{% endtab %}
{% tab title="Unreal" %}
* **`Past` has every trace and overlap that `Match` has.**
* **In a Blueprint**, use **Match Rewind**, and wire its **Past** to a **Match Line Trace By Channel**.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): everything a query can ask.
* [A game's settings](../../multiplayer/settings.md): the other settings for the whole match.
