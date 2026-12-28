---
description: Make a 2D shot hit when it was on target on the shooter's screen, even with network delay.
---

# Lag compensation: hit what a player saw

Make a shot count when it was on target on the shooter's screen. Because of network delay, a player always sees the others
where they were a moment ago. You can check the shot against that moment.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Rewind a shot

It takes three steps:

1. Set how many seconds of history to keep.
2. Turn on **Rewind** for each body that can be shot.
3. Cast the shot in the rewound world, from the shooter's simulated code. Simulated code is part of the match and runs the
   same on every machine.

{% tabs %}
{% tab title="Unity" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Gunner : SimulatedIdentity
{
    public bool hitAny;

    [Simulate]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics2D.Rewind(out var world)) return;     // too long ago
        var hit = world.Raycast(transform.position, Vector2.right, 50f);
        hitAny = hit;
    }
}
```

1. `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
2. Tick **Rewind** on each `PurrRigidbody2D` that can be shot. You can also set `rb.rewind = true` in simulated code.
3. `PurrPhysics2D.Rewind(out var world)` gives the world as the shooter saw it. It returns false if that is too long ago.

The shooter is the *owner* of this object, the player whose input moves it.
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
	var ray := PhysicsRayQueryParameters2D.create(position, position + Vector2.RIGHT * 5000.0)
	ray.exclude = [self]
	var shot := space.intersect_ray(ray)
	if shot:
		hit_x = shot.position.x
```
{% endcode %}

1. Set **Project Settings > Cheetah > Max Rewind** to the number of seconds to keep.
2. Tick **Rewind** in the Inspector of each body that can be shot. You can also set `rewind = true` in its code. It works
   on `SimulatedRigidBody2D`, `SimulatedAnimatableBody2D` and `SimulatedCharacterBody2D`.
3. `Simulated.rewind_2d()` gives the world as the shooter saw it. It is `null` if that is too long ago, or if **Max
   Rewind** is 0.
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
        // What it can hit is on layer 1, and this body isn't
        var ray = PhysicsRayQueryParameters2D.Create(Position, Position + Vector2.Right * 5000f, 1);
        var shot = space.IntersectRay(ray);
        HitAny = shot.Count > 0;
    }
}
```
{% endcode %}

1. `[assembly: Settings(maxRewind = 0.5f)]` keeps half a second of history.
2. Tick **Rewind** in the Inspector of each body that can be shot. You can also set `Rewind = true` in its code.
3. `Simulated.Rewind2D()` gives the world as the shooter saw it. If that is too long ago, the ray hits nothing.

The shooter is the *owner* of this node, the player whose input moves it.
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

1. Set `purr({ maxRewind: 0.5 })` in your Vite config to keep half a second of history.
2. Give each body that can be shot `rewind: true`.
3. Pass `rewind: true` to the query, as above.
{% endtab %}
{% endtabs %}

## Details

- Bodies without **Rewind** stay solid where they are now. A shot still can't pass through walls.

{% tabs %}
{% tab title="Unity" %}
- Call `PurrPhysics2D.Rewind(out var world)` in a `[Simulate]` or `[Command]` method of an owned object. It uses the
  owner's view time.
- To use a time your input carries, call `PurrPhysics2D.Rewind(time, out var world)`.
- The rewound `world` has these queries, which work as on `Physics2D`:
  - `Raycast`, `Linecast`, `CircleCast`, `BoxCast`, `CapsuleCast` and their `All` forms;
  - `OverlapPoint`, `OverlapCircle`, `OverlapBox` and their `All` forms.
{% endtab %}
{% endtabs %}

## Next

- [Raycasts and queries](queries.md) for everything a query can ask.
- [A game's settings](../../multiplayer/settings.md) for the other settings of the whole match.
- [Lag compensation in 3D](../physics/hitting-what-a-player-saw.md).
