---
description: Push 2D bodies, set their speed, or move a platform along a path, the same on every machine.
---

# Push and move bodies

Push a body, set its speed, or move it along a path. Do it in simulated code, so that it happens on every machine.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Push a body

{% tabs %}
{% tab title="Unity" %}
This character runs left and right, and still falls:

```csharp
public class Runner : SimulatedIdentity
{
    public float speed = 4;
    PurrRigidbody2D rb;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void Run()
    {
        float way = Input.GetAxisRaw("Horizontal");
        rb.linearVelocity = new Vector2(way * speed, rb.linearVelocity.y);
    }
}
```

| Write | What it does |
|---|---|
| `rb.linearVelocity = v` | Sets its speed |
| `rb.AddForce(push, ForceMode2D.Impulse)` | Pushes it once, for a jump or a hit |
| `rb.AddForce(push)` | Pushes it a little. Call it every tick, for an engine or wind |
| `rb.AddTorque(push)` | Turns it |
| `rb.angularVelocity = speed` | Sets how fast it turns, in degrees per second |
{% endtab %}
{% tab title="Godot" %}
This ball rolls left and right, and still falls:

{% code title="ball.gd" %}
```gdscript
class_name Ball
extends SimulatedRigidBody2D

@export var push := 800.0


#@simulate
func _roll(_delta: float) -> void:
	var way := Input.get_axis("ui_left", "ui_right")
	apply_central_force(Vector2(way * push, 0.0))
```
{% endcode %}

| Write | What it does |
|---|---|
| `linear_velocity = v` | Sets its speed |
| `apply_central_impulse(push)` | Pushes it once, for a jump or a hit |
| `apply_central_force(push)` | Pushes it a little. Call it every tick, for an engine or wind |
| `apply_impulse(push, at)`, `apply_force(push, at)` | Pushes it at a point, so it also turns |
| `apply_torque_impulse(push)`, `apply_torque(push)` | Turns it |
| `angular_velocity = speed` | Sets how fast it turns |
{% endtab %}
{% tab title="Godot C#" %}
This ball rolls left and right, and still falls:

{% code title="Ball.cs" %}
```csharp
public partial class Ball : SimulatedRigidBody2D
{
    [Export] public float Push = 800f;

    [Simulate]
    void Roll()
    {
        float way = Input.GetAxis("ui_left", "ui_right");
        ApplyCentralForce(new Vector2(way * Push, 0f));
    }
}
```
{% endcode %}

| Write | What it does |
|---|---|
| `LinearVelocity = v` | Sets its speed |
| `ApplyCentralImpulse(push)` | Pushes it once, for a jump or a hit |
| `ApplyCentralForce(push)` | Pushes it a little. Call it every tick, for an engine or wind |
| `ApplyImpulse(push, at)`, `ApplyForce(push, at)` | Pushes it at a point, so it also turns |
| `ApplyTorqueImpulse(push)`, `ApplyTorque(push)` | Turns it |
| `AngularVelocity = speed` | Sets how fast it turns |
{% endtab %}
{% tab title="Three.js" %}
Take the body as a parameter. This character runs left and right, and still falls:

```ts
import { Physics2D, simulate, Simulated, Vec2 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Runner extends Simulated {
    speed = 4;

    @simulate run(body: Physics2D.Body, controls: Controls) {
        const x = controls.move.x * this.speed;
        body.velocity = new Vec2(x, body.velocity.y);
    }
}
```

`Controls` is your [input class](../input/README.md).

| Write | What it does |
|---|---|
| `body.velocity = v` | Sets its speed |
| `body.impulse = push` | Pushes it in this tick |
| `body.turn = push` | Turns it in this tick |
| `body.spin = speed` | Sets how fast it turns, in radians per second |
{% endtab %}
{% endtabs %}

## Move a body yourself

{% tabs %}
{% tab title="Unity" %}
For a lift or a moving platform, set the **Body Type** to Kinematic and call `MovePosition` every tick. This lift goes up and down:

```csharp
public class Lift : SimulatedIdentity
{
    public float height = 3;
    PurrRigidbody2D rb;
    Vector2 start;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [On<Events.Spawned>]
    void Begin() => start = rb.position;

    [Simulate]
    void Move()
    {
        float up = Mathf.PingPong(Match.time, height);
        rb.MovePosition(start + Vector2.up * up);
    }
}
```

What stands on it moves along, and what is in its way is pushed. To turn it, call `rb.MoveRotation(degrees)`.
{% endtab %}
{% tab title="Godot" %}
For a lift or a moving platform, use an animatable body and set its `position` and `rotation` every tick. This lift goes up and down:

{% code title="lift.gd" %}
```gdscript
class_name Lift
extends SimulatedAnimatableBody2D

@export var height := 300.0
var start := Vector2.ZERO


#@on(spawned)
func _begin() -> void:
	start = position


#@simulate
func _move(_delta: float) -> void:
	position = start + Vector2.UP * pingpong(Match.time * 100.0, height)
```
{% endcode %}

What stands on it moves along by friction, and what is in its way is pushed.
{% endtab %}
{% tab title="Godot C#" %}
For a lift or a moving platform, use an animatable body and set its `Position` and `Rotation` every tick. This lift goes up and down:

{% code title="Lift.cs" %}
```csharp
public partial class Lift : SimulatedAnimatableBody2D
{
    [Export] public float Height = 300f;
    Vector2 start;

    [On<Events.Spawned>]
    void Begin() => start = Position;

    [Simulate]
    void Move()
    {
        float up = Mathf.PingPong(Match.Time * 100f, Height);
        Position = start + Vector2.Up * up;
    }
}
```
{% endcode %}

What stands on it moves along by friction, and what is in its way is pushed.
{% endtab %}
{% tab title="Three.js" %}
For a lift or a moving platform, use a body of type `"kinematic"` and set its velocity. This lift goes up and down:

```ts
import { Match, Physics2D, simulate, Simulated, Vec2 } from "@purrnet/cheetah";

export class Lift extends Simulated {
    @simulate move(body: Physics2D.Body) {
        body.velocity = new Vec2(0, Math.sin(Match.time) * 2);
    }
}
```

What stands on it moves along by friction, and what is in its way is pushed.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Push another object

Get its body, and use it like your own. Press E to push everything around you away:

```csharp
public class Blast : SimulatedIdentity
{
    public float radius = 3, power = 8;

    [Simulate]
    void PushAway()
    {
        if (!Input.GetKeyDown(KeyCode.E)) return;

        Vector2 here = transform.position;
        foreach (var hit in Physics2D.OverlapCircleAll(here, radius))
        {
            var body = hit.GetComponentInParent<PurrRigidbody2D>();
            if (body == null) continue;   // the ground has none

            var away = hit.ClosestPoint(here) - here;
            body.AddForce(away.normalized * power, ForceMode2D.Impulse);
        }
    }
}
```

You can also pick a body in the Inspector: `public PurrRigidbody2D target;`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Push another object

Call the same functions on the other body. You can export a field for it, or get it from a [touch](touches.md) or a [query](queries.md).
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **A push shows in the speed one tick later.** Physics steps after your `[Simulate]` methods, as it does after `FixedUpdate`. To read the result in the same tick, mark the method `[Simulate, After(Stages.Physics)]`.
* **Setting `transform.position` teleports the body,** as in Unity. It keeps its speed.
* **To take a body out of the physics,** set `rb.simulated = false`. It keeps its speed for when you turn it on again.
* **To show the speed in an Animator,** read it in a [view](../../simulated-code/views.md).
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Let friction carry what is on a platform.** Don't also move the crate in your code. It can slip when the platform turns back.
* **Does a crate fall through a fast lift?** Make the lift thicker, or move it less per tick.
* **A platform without a script** can move too: export an `AnimatableBody2D` field on a simulated script, and change its `global_position` there.
{% endtab %}
{% tab title="Three.js" %}
* **To take a body out of the physics,** set `body.paused = true`.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [More about moving bodies](moving-bodies/details.md): push at a point, change the mass, and everything on a `PurrRigidbody2D`.
{% endtab %}
{% endtabs %}

* [Collisions and triggers](touches.md): react to what your bodies hit.
* [Joints](joints.md): hold bodies together.
* [Characters](character.md): make a platformer character.
