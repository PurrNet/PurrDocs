---
description: Check a shot against the 2D world as the shooter saw it, by keeping a short history of the bodies that can be shot.
---

# Hitting what a player saw

Because of the network's delay, a player always aims at where the others were a moment ago. As in
[3D](../physics/hitting-what-a-player-saw.md), you can check a shot against that moment: keep a short history of the
bodies that can be shot, and cast the shot in the world as its owner saw it. Bodies with no history stay solid where
they are, so a shot can't pass through walls.

It takes three steps: set how far back the history goes, mark the bodies that can be shot as rewound, and cast the
shot in the rewound world from the shooter's simulated code.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Gunner : SimulatedIdentity
{
    public bool hitAny;

    [Simulate, With(typeof(Owner))]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics2D.Rewind(out var world)) return;     // too long ago
        var hit = world.Raycast(transform.position, Vector2.right, 50f);
        hitAny = hit;
    }
}
```

- `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
- Tick **Rewind** on each `PurrRigidbody2D` that can be shot, or set `rb.rewind = true` in simulated code.
- Inside an owned object's `[Simulate]` or `[Command]` method, `PurrPhysics2D.Rewind(out var world)` uses the owning
  player's view time, and `PurrPhysics2D.Rewind(time, out var world)` uses one your input carries.
- The rewound `world` asks `Raycast`, `Linecast`, `CircleCast`, `BoxCast`, `CapsuleCast` and their `All` forms, and
  `OverlapPoint`, `OverlapCircle`, `OverlapBox` and their `All` forms, just as `Physics2D` does.
{% endtab %}
{% tab title="Godot" %}
{% code title="gunner.gd" %}
```gdscript
class_name Gunner
extends SimulatedRigidBody2D

var hit_x := 0.0


func _ready() -> void:
	Simulated.on(tick, _fire)


func _fire(_delta: float) -> void:
	var space := Simulated.rewind_2d()
	if space == null:
		return                                  # too long ago, or Max Rewind is 0
	var shot := space.intersect_ray(PhysicsRayQueryParameters2D.create(position, position + Vector2.RIGHT * 5000.0))
	if shot:
		hit_x = shot.position.x
```
{% endcode %}

- Set **Project Settings > Cheetah > Max Rewind** to the number of seconds to keep.
- Tick **Rewind** in the Inspector of each `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D` or
  `SimulatedCharacterBody2D` that can be shot, or set `rewind = true` in its code.
- `Simulated.rewind_2d()` is `null` where the view time is too long ago.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Gunner.cs" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public partial class Gunner : SimulatedRigidBody2D
{
    public bool HitAny;

    [Simulate]
    void Fire()
    {
        var space = Simulated.Rewind2D();
        var shot = space.IntersectRay(PhysicsRayQueryParameters2D.Create(Position, Position + Vector2.Right * 5000f));
        HitAny = shot.Count > 0;
    }
}
```
{% endcode %}

- `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
- Tick **Rewind** in the Inspector of each body that can be shot, or set `Rewind = true` in its code.
- `Simulated.Rewind2D()` gives a space that casts at the owner's view time. Where that is too long ago, it meets
  nothing.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { after, Physics2D, simulate, Simulated, Stages, Vec2 } from "@purrnet/cheetah";

export class Gunner extends Simulated {
    hitAny = false;

    @simulate @after(Stages.Physics) fire(body: Physics2D.Body) {
        const from = body.position;
        const shot = Physics2D.raycast(from, from.add(new Vec2(50, 0)), { ignore: this, rewind: true });
        this.hitAny = shot !== null;
    }
}
```

- `purr({ maxRewind: 0.5 })` in your Vite config keeps half a second of history.
- Give each body that can be shot `rewind: true`.
- Pass `rewind: true` to the query.
{% endtab %}
{% endtabs %}

## Next

- [A game's settings](../../multiplayer/settings.md) for the other match-wide settings.
- [Queries and raycasts](queries.md) for everything a query can ask.
