---
description: Check a shot against the 3D world as the shooter saw it, by keeping a short history of the bodies that can be shot.
---

# Hitting what a player saw

Because of the network's delay, a player always aims at where the others were a moment ago. If the shot were checked
against where they are now, a player who aimed perfectly would still miss. To be fair to the shooter, check the shot
against that earlier moment.

Cheetah does this by keeping a short history of the bodies that can be shot, and casting the shot in the world as the
shooter's owner saw it. Bodies with no history, such as walls and the floor, stay solid where they are, so a shot can't
pass through them.

It takes three steps:

1. Set how far back the history goes, in seconds.
2. Mark the bodies that can be shot as rewound.
3. In the shooter's simulated code, ask for the world at its owner's view time and cast the shot there. You get
   nothing back if that moment is further back than the history keeps.

{% tabs %}
{% tab title="Unity" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Shooter : SimulatedIdentity
{
    public bool hitAny;

    [Simulate, With(typeof(Owner))]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics.Rewind(out var world)) return;     // too long ago
        hitAny = world.Raycast(transform.position, transform.forward, out var hit, 50f);
    }
}
```

- `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
- Tick **Rewind** on each `PurrRigidbody` or `PurrCharacterController` that can be shot, or set `rb.rewind = true` in
  simulated code.
- `PurrPhysics.Rewind(out var world)` uses the owning player's view time. `PurrPhysics.Rewind(time, out var world)`
  uses one your input carries (a `ViewTime` parameter of the method).
- The rewound `world` asks `Raycast`, `RaycastAll`, `Linecast`, `SphereCast`, `BoxCast`, `CapsuleCast` and their `All`
  forms, `OverlapSphere`, `OverlapBox`, `OverlapCapsule`, `CheckSphere`, `CheckBox` and `CheckCapsule`, just as
  `Physics` does.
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

- Set **Project Settings > Cheetah > Max Rewind** to the number of seconds to keep (0, the default, keeps none).
- Tick **Rewind** in the Inspector of each `SimulatedRigidBody3D`, `SimulatedAnimatableBody3D` or
  `SimulatedCharacterBody3D` that can be shot, or set `rewind = true` in its code.
- `Simulated.rewind_3d()` is `null` where the view time is too long ago. The space it gives casts `intersect_ray`,
  `intersect_shape` and `cast_motion` just as the world's does.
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
        var shot = space.IntersectRay(PhysicsRayQueryParameters3D.Create(Position, Position + Vector3.Forward * 50f));
        HitAny = shot.Count > 0;
    }
}
```
{% endcode %}

- `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
- Tick **Rewind** in the Inspector of each body that can be shot, or set `Rewind = true` in its code.
- `Simulated.Rewind3D()` gives a space that casts `IntersectRay`, `IntersectShape` and `CastMotion` at the owner's
  view time. Where that is too long ago, they meet nothing.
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

- `purr({ maxRewind: 0.5 })` in your Vite config keeps half a second of history.
- Give each body that can be shot `rewind: true`.
- Pass `rewind: true` to `raycast`, `raycastAll`, `cast`, `castAll` or `overlap`.
{% endtab %}
{% endtabs %}

## Next

- [A game's settings](../../multiplayer/settings.md) for the other match-wide settings.
- [Queries and raycasts](queries.md) for everything a query can ask.
