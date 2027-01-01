---
description: Make a 2D shot hit when it was on target on the shooter's screen, even with network delay.
---

# Lag compensation: hit what a player saw

A player sees the others where they were a moment ago, because of the network delay. Check a shot against that moment, and it hits what the shooter aimed at.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Rewind a shot

{% tabs %}
{% tab title="Unity" %}
1. Tick **Rewind** on each `PurrRigidbody2D` that can be shot.
2. Set how many seconds to remember, and cast the shot in the past:

```csharp
[assembly: Settings(maxRewind = 0.5f)]

public class Gunner : SimulatedIdentity
{
    public int hits;

    [Simulate]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.F)) return;
        if (!PurrPhysics2D.Rewind(out var world)) return;   // too long ago

        if (world.Raycast(transform.position, Vector2.right, 50))
            hits++;
    }
}
```

`world` is the match as this object's owner saw it. It has `Raycast`, `Linecast`, `CircleCast`, `BoxCast`, `CapsuleCast`, `OverlapPoint`, `OverlapCircle`, `OverlapBox` and their `All` forms.
{% endtab %}
{% tab title="Godot" %}
1. Set **Project Settings > Cheetah > Max Rewind** to the seconds to remember, such as 0.5.
2. Tick **Rewind** on each simulated body that can be shot.
3. Cast the shot in the past:

{% code title="gunner.gd" %}
```gdscript
class_name Gunner
extends SimulatedCharacterBody2D

var hits := 0


#@simulate
func _fire(_delta: float) -> void:
	if not Input.is_action_just_pressed("ui_accept"):
		return
	var space := Simulated.rewind_2d()
	if space == null:
		return   # too long ago
	var to := position + Vector2.RIGHT * 5000.0
	var ray := PhysicsRayQueryParameters2D.create(position, to)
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

{% code title="Gunner.cs" %}
```csharp
[assembly: Settings(maxRewind = 0.5f)]

public partial class Gunner : SimulatedCharacterBody2D
{
    public int Hits;

    [Simulate]
    void Fire()
    {
        if (!Input.IsActionJustPressed("ui_accept")) return;
        var space = Simulated.Rewind2D();
        var to = Position + Vector2.Right * 5000f;
        var ray = PhysicsRayQueryParameters2D.Create(Position, to);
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

```ts
import {
    Physics2D, simulate, Simulated, Vec2, type i32,
} from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Gunner extends Simulated {
    hits: i32 = 0;

    @simulate fire(body: Physics2D.Body, controls: Controls) {
        if (!controls.fire) return;
        const from = body.position;
        const to = from.add(new Vec2(50, 0));
        const shot = Physics2D.raycast(from, to, { ignore: this, rewind: true });
        if (shot !== null) this.hits += 1;
    }
}
```

The query sees the match as this entity's owner saw it.
{% endtab %}
{% endtabs %}

## Good to know

* **Only bodies with Rewind are moved back.** Everything else stays where it is now, so a shot still can't pass through walls.

{% tabs %}
{% tab title="Unity" %}
* **It also works in a `[Command]`,** or with a time from your input: `PurrPhysics2D.Rewind(time, out var world)`.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): everything you can ask.
* [Lag compensation in 3D](../physics/hitting-what-a-player-saw.md): make a shot hit what the shooter aimed at.
