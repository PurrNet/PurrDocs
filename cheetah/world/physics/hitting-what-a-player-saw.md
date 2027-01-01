---
description: Make a 3D shot hit when it was on target on the shooter's screen, even with network delay.
---

# Lag compensation: hit what a player saw

A player sees the others where they were a moment ago, because of the network delay. Check a shot against that moment, and it hits what the shooter aimed at.

## Rewind a shot

{% tabs %}
{% tab title="Unity" %}
1. Tick **Rewind** on each `PurrRigidbody` that can be shot. For a character, use a `PurrCharacterController`, which has the same setting.
2. Set how many seconds to remember, and cast the shot in the past:

```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Shooter : SimulatedIdentity
{
    public Transform muzzle;
    public int hits;

    [Simulate]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics.Rewind(out var world)) return;   // too long ago

        if (world.Raycast(muzzle.position, muzzle.forward, out var hit, 50))
            hits++;
    }
}
```

`world` is the match as this object's owner saw it. It has the raycasts, casts, overlaps and checks of `Physics`, and their `All` forms.
{% endtab %}
{% tab title="Godot" %}
1. Set **Project Settings > Cheetah > Max Rewind** to the seconds to remember, such as 0.5.
2. Tick **Rewind** on each simulated body that can be shot.
3. Cast the shot in the past:

{% code title="marksman.gd" %}
```gdscript
class_name Marksman
extends SimulatedCharacterBody3D

var hits := 0


#@simulate
func _fire(_delta: float) -> void:
	if not Input.is_action_just_pressed("ui_accept"):
		return
	var space := Simulated.rewind_3d()
	if space == null:
		return   # too long ago
	var to := position + Vector3.FORWARD * 50.0
	var ray := PhysicsRayQueryParameters3D.create(position, to)
	ray.exclude = [self]
	var shot := space.intersect_ray(ray)
	if shot:
		hits += 1
```
{% endcode %}

`space` is the match as this object's owner saw it. Use it like `direct_space_state`.
{% endtab %}
{% tab title="Godot C#" %}
1. Tick **Rewind** on each simulated body that can be shot.
2. Set how many seconds to remember, and cast the shot in the past:

{% code title="Marksman.cs" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public partial class Marksman : SimulatedCharacterBody3D
{
    public int Hits;

    [Simulate]
    void Fire()
    {
        if (!Input.IsActionJustPressed("ui_accept")) return;
        var space = Simulated.Rewind3D();
        var to = Position + Vector3.Forward * 50f;
        var ray = PhysicsRayQueryParameters3D.Create(Position, to);
        ray.Exclude = new Godot.Collections.Array<Rid> { GetRid() };
        var shot = space.IntersectRay(ray);
        if (shot.Count > 0) Hits++;
    }
}
```
{% endcode %}

`space` is the match as this object's owner saw it. If that is too long ago, the ray hits nothing.
{% endtab %}
{% tab title="Three.js" %}
1. Set how many seconds to remember in your Vite config: `purr({ maxRewind: 0.5 })`.
2. Give each body that can be shot `rewind: true`.
3. Pass `rewind: true` to the query:

{% code title="marksman.ts" %}
```ts
import {
    Physics3D, simulate, Simulated, Vec3, type i32,
} from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Marksman extends Simulated {
    hits: i32 = 0;

    @simulate fire(body: Physics3D.Body, controls: Controls) {
        if (!controls.fire) return;
        const from = body.position;
        const to = from.add(new Vec3(0, 0, -50));
        const shot = Physics3D.raycast(from, to, {
            ignore: this, rewind: true,
        });
        if (shot !== null) this.hits += 1;
    }
}
```
{% endcode %}

The query sees the match as this entity's owner saw it. `raycastAll`, `cast`, `castAll` and `overlap` take `rewind: true` too.
{% endtab %}
{% tab title="Unreal" %}
1. Set **Project Settings > Plugins > PurrNet Cheetah > Max Rewind** to the seconds to remember, such as 0.5.
2. Tick **Rewind** on the Purr Body of each Actor that can be shot. Give a character with a Purr Character Movement a Purr Body too, with its **Type** set to **Kinematic**.
3. Cast the shot in the past:

{% code title="Shooter.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Shooter.generated.h"

UCLASS()
class AShooter : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hits = 0;

	SIMULATE(WithOwner) void Fire()
	{
		if (!Input::WasKeyJustPressed(EKeys::F)) return;
		FMatchRewind Past;
		if (!Match::Rewind(Past)) return;   // too long ago

		const FVector From = GetActorLocation();
		const FVector To = From + GetActorForwardVector() * 5000;
		FHitResult Hit;
		if (Past.LineTrace(Hit, From, To, this, ECC_Pawn)) Hits++;
	}
};
```
{% endcode %}

`Past` is the match as this Actor's owner saw it. It has every trace and overlap that `Match` has. In a Blueprint, wire the **Past** of a **Match Rewind** node to a **Match Line Trace By Channel**.
{% endtab %}
{% endtabs %}

## Good to know

* **Only bodies with Rewind are moved back.** Everything else stays where it is now, so a shot still can't pass through walls.
* **Keep the time short.** A [cheater](../../multiplayer/cheating.md) can claim to see as far back as you allow.
{% tabs %}
{% tab title="Unity" %}
* **Start the ray in front of the shooter.** A shooter with **Rewind** is moved back too, so a ray from its center can hit its own collider.
* **It also works with a time from your input:** `PurrPhysics.Rewind(time, out var world)`, where `time` is a `ViewTime` parameter of your method.
* **The setting is also in the editor,** as **Max rewind** in **Project Settings > PurrNet Cheetah > Match**.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): everything you can ask.
* [Match settings](../../multiplayer/settings.md): the other settings for the whole match.
