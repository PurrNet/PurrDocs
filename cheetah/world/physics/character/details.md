---
description: Look up what a 3D character can read and do, how to respawn one, and which settings have no effect.
---

# More about 3D characters

{% tabs %}
{% tab title="Unreal" %}
This page is about the other engines. For Unreal, see [Purr Character Movement](../../../unreal/physics/character-movement.md).
{% endtab %}
{% tab title="Unity" %}
## What you can read and set

| | |
|---|---|
| **Move it** | `Move`, `SimpleMove` |
| **After a move** | `isGrounded`, `velocity`, `collisionFlags` |
| **Settings** | `height`, `radius`, `center`, `slopeLimit`, `stepOffset`, `skinWidth`, `minMoveDistance` |
| **Turn it off** | `enabled = false`: it doesn't move, and everything passes through it |
| **Let bodies through** | `detectCollisions = false`: its own moves still stop at them |

`Move` works right away, as in Unity. The next line reads the new `transform.position` and `isGrounded`.

## Move another character

A lift, an explosion or a portal can move another object's controller:

```csharp
public class Gust : SimulatedIdentity
{
    public CharacterController rider;

    [Simulate]
    void Blow()
    {
        if (rider != null)
            rider.Move(Vector3.right * 2 * Match.deltaTime);
    }
}
```

`other.GetComponent<CharacterController>()` works too. Test the result for `null`.

## Not available

* `enableOverlapRecovery`. It is always on.
* `new CharacterController()`. Add it in the Inspector.
* `attachedRigidbody`, `bounds` and `ClosestPoint` of a controller, and the message `OnControllerColliderHit`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In C#, use the C# name of each function, such as `IsOnFloor()` for `is_on_floor()`.

## What you can read after a move

| You want | Read |
|---|---|
| What it touches | `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()`, each also with `_only`, `get_floor_normal()`, `get_wall_normal()` |
| What it slid into | `get_slide_collision_count()`, `get_slide_collision(i)`, `get_last_slide_collision()` |
| How it really moved | `get_real_velocity()`, `get_last_motion()` |
| The platform it stands on | `get_platform_velocity()` |

A slide collision has `get_collider()`, `get_normal()`, `get_position()`, `get_travel()`, `get_remainder()` and `get_angle()`.

`move_and_collide(motion)` moves the character once and returns what stopped it, or `null`. `test_move(from, motion)` only tries the move.

## Respawn a character

1. Set its position to the spawn point.
2. Set its velocity to zero.
3. Call `move_and_slide()`.

`move_and_slide()` works out the slide right away, but the physics step moves the character later in the tick. If you set the position after the call, the slide still happens. A falling character can then end up below the spawn point.

## Place characters safely

* **Leave a gap to the floor** as big as the distance it falls in one tick. There is nothing to collide with in the first tick.
* **Check that a spawn point is free** when a player joins. Two characters that overlap don't push each other apart. With a radius of 0.4 meters, leave more than 0.8 meters between their centers.
* **Leave room around a turning bar.** It pushes characters aside, but it can pin one against a wall. A very fast bar can pass through a character in one tick.

## Settings with no effect

* **Constant Speed**, **Block On Wall** and **Slide On Ceiling**.
* **Wall Min Slide Angle**, except in **Floating** mode.
* **Platform Floor Layers** and **Platform Wall Layers**.

`get_gravity()` is always the project's **Default Gravity**. The gravity of an `Area3D` doesn't change it.
{% endtab %}
{% tab title="Three.js" %}
## What you can read and set

| | |
|---|---|
| **Shape** | `radius` (0.5), `height` (2), `offset` |
| **Movement** | `slopeLimit` (45), `stepOffset` (0.3), `skinWidth` (0.08), `minMoveDistance` (0.001) |
| **After a move** | `isGrounded`, `velocity`, `collisionFlags` (1 sides, 2 above, 4 below) |
| **Turn it off** | `enabled = false`: it doesn't move, and everything passes through it |
| **Let bodies through** | `detectCollisions = false`: its own moves still stop at them |

The number in brackets is the default. You can set each one in `defineEntity` and in simulated code.

## Two ways to move

* `controller.move(motion)` moves it by `motion` meters and returns its collision flags.
* `controller.simpleMove(speed)` moves it at `speed` meters per second, adds gravity for you, and returns whether it is on the ground.
{% endtab %}
{% endtabs %}

## Next

* [Characters](../character.md): walk, jump and push crates.
* [Differences from your engine](../differences.md): where a character stops, measured.
