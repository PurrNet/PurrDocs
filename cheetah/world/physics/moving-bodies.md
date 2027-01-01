---
description: Push 3D bodies, set their speed, or move a platform along a path, the same on every machine.
---

# Push and move bodies

Move a body by its physics, in simulated code. The body then moves the same way on every machine.

## Push a body

{% tabs %}
{% tab title="Unity" %}
This ball rolls while its owner holds the arrow keys:

```csharp
public class Ball : SimulatedIdentity
{
    public float push = 10;
    PurrRigidbody rb;

    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void Roll()
    {
        float x = Input.GetAxisRaw("Horizontal");
        float z = Input.GetAxisRaw("Vertical");
        rb.AddForce(new Vector3(x, 0, z) * push);
    }
}
```

| Write | What it does |
|---|---|
| `rb.linearVelocity = v` | Sets its speed |
| `rb.AddForce(push, ForceMode.Impulse)` | Pushes it once, for a jump or a hit |
| `rb.AddForce(push)` | Pushes it a little. Call it every tick, for an engine or wind |
| `rb.AddForceAtPosition(push, at)` | Pushes it at a point, so it also turns |
| `rb.AddTorque(push)` | Turns it |
| `rb.angularVelocity = speed` | Sets how fast it turns |
{% endtab %}
{% tab title="Godot" %}
This ball rolls while its owner holds the arrow keys:

{% code title="ball.gd" %}
```gdscript
class_name Ball
extends SimulatedRigidBody3D

@export var push := 10.0


#@simulate
func _roll(_delta: float) -> void:
	var way := Input.get_vector(
			"ui_left", "ui_right", "ui_up", "ui_down")
	apply_central_force(Vector3(way.x, 0.0, way.y) * push)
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
This ball rolls while its owner holds the arrow keys:

{% code title="Ball.cs" %}
```csharp
public partial class Ball : SimulatedRigidBody3D
{
    [Export] public float Push = 10f;

    [Simulate]
    void Roll()
    {
        var way = Input.GetVector(
            "ui_left", "ui_right", "ui_up", "ui_down");
        ApplyCentralForce(new Vector3(way.X, 0f, way.Y) * Push);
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
Take the body as a parameter. This ball rolls while its owner holds the movement keys:

```ts
import { Physics3D, simulate, Simulated, Vec3 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Ball extends Simulated {
    push = 10;

    @simulate roll(body: Physics3D.Body, controls: Controls) {
        const way = new Vec3(controls.move.x, 0, -controls.move.y);
        body.force = way.scale(this.push);
    }
}
```

`Controls` is your [input class](../input/README.md).

| Write | What it does |
|---|---|
| `body.velocity = v` | Sets its speed |
| `body.impulse = push` | Pushes it once, for a jump or a hit |
| `body.force = push` | Pushes it a little. Set it every tick, for an engine or wind |
| `body.angularImpulse = push`, `body.torque = push` | Turns it |
| `body.angularVelocity = speed` | Sets how fast it turns |
{% endtab %}
{% tab title="Unreal" %}
Call the Actor's Purr Body. This ball rolls while its owner holds the arrow keys:

{% code title="Ball.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Ball.generated.h"

UCLASS()
class ABall : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// Created in the constructor, with a sphere as the root
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY(EditAnywhere) float Push = 1000;

	SIMULATE(WithOwner) void Roll()
	{
		FVector Way = FVector::ZeroVector;
		Way.X = Input::IsKeyDown(EKeys::Up) - Input::IsKeyDown(EKeys::Down);
		Way.Y = Input::IsKeyDown(EKeys::Right) - Input::IsKeyDown(EKeys::Left);
		Body->AddForce(Way * Push, true);
	}
};
```
{% endcode %}

| Write | What it does |
|---|---|
| `SetPhysicsLinearVelocity(V)` | Sets its speed, in centimeters a second |
| `AddImpulse(Push, true)` | Pushes it once, for a jump or a hit |
| `AddForce(Push, true)` | Pushes it a little. Call it every tick, for an engine or wind |
| `AddImpulseAtLocation(Push, At)` | Pushes it at a point, so it also turns |
| `AddTorqueInRadians(Push, true)` | Turns it |
| `SetPhysicsAngularVelocityInDegrees(Speed)` | Sets how fast it turns |

With `true`, a push changes the speed by the same amount whatever the body weighs. In a Blueprint, these are nodes of the Purr Body.
{% endtab %}
{% endtabs %}

## Move a body yourself

{% tabs %}
{% tab title="Unity" %}
For a lift or a moving platform, tick **Is Kinematic** and call `MovePosition` every tick. This lift goes up and down:

```csharp
public class Lift : SimulatedIdentity
{
    public float height = 3;
    PurrRigidbody rb;
    Vector3 start;

    void Awake() => rb = GetComponent<PurrRigidbody>();

    [On<Events.Spawned>]
    void Begin() => start = rb.position;

    [Simulate]
    void Move()
    {
        float up = Mathf.PingPong(Match.time, height);
        rb.MovePosition(start + Vector3.up * up);
    }
}
```

Bodies on it move along, and bodies in its way are pushed. To turn it, call `rb.MoveRotation(q)`. To teleport a body, set `rb.position`.
{% endtab %}
{% tab title="Godot" %}
For a lift or a moving platform, use an animatable body and set its `position` and `rotation` every tick. This lift goes up and down:

{% code title="lift.gd" %}
```gdscript
class_name Lift
extends SimulatedAnimatableBody3D

@export var height := 3.0
var start := Vector3.ZERO


#@on(spawned)
func _begin() -> void:
	start = position


#@simulate
func _move(_delta: float) -> void:
	position = start + Vector3.UP * pingpong(Match.time, height)
```
{% endcode %}

What stands on it moves along by friction, and what is in its way is pushed.
{% endtab %}
{% tab title="Godot C#" %}
For a lift or a moving platform, use an animatable body and set its `Position` and `Rotation` every tick. This lift goes up and down:

{% code title="Lift.cs" %}
```csharp
public partial class Lift : SimulatedAnimatableBody3D
{
    [Export] public float Height = 3f;
    Vector3 start;

    [On<Events.Spawned>]
    void Begin() => start = Position;

    [Simulate]
    void Move()
    {
        float up = Mathf.PingPong(Match.Time, Height);
        Position = start + Vector3.Up * up;
    }
}
```
{% endcode %}

What stands on it moves along by friction, and what is in its way is pushed.
{% endtab %}
{% tab title="Three.js" %}
For a lift or a moving platform, use a body of type `"kinematic"` and set its velocity. This lift goes up and down:

```ts
import { Match, Physics3D, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Lift extends Simulated {
    @simulate move(body: Physics3D.Body) {
        body.velocity = new Vec3(0, Math.sin(Match.time) * 2, 0);
    }
}
```

Bodies on it move along by friction, and bodies in its way are pushed.
{% endtab %}
{% tab title="Unreal" %}
For a lift or a moving platform, set the Purr Body's **Type** to **Kinematic** and move the Actor every tick. This lift goes up and down:

{% code title="Lift.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Lift.generated.h"

UCLASS()
class ALift : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY(EditAnywhere) float Speed = 200;

	SIMULATE() void Move()
	{
		const float Up = FMath::Sin(Match::Time()) * Speed;
		AddActorWorldOffset(FVector(0, 0, Up * Match::DeltaTime()));
	}
};
```
{% endcode %}

What stands on it moves along, and what is in its way is pushed. The platform needs simple collision for that.
{% endtab %}
{% endtabs %}

## Push another object

{% tabs %}
{% tab title="Unity" %}
Get its body, and use it like your own. This barrel pushes everything around it away:

```csharp
public class Barrel : SimulatedIdentity
{
    public float force = 700, radius = 6;

    public void Explode()
    {
        Vector3 here = transform.position;
        foreach (var hit in Physics.OverlapSphere(here, radius))
        {
            var body = hit.GetComponentInParent<PurrRigidbody>();
            if (body != null)   // the floor has none
                body.AddExplosionForce(force, here, radius);
        }
        Destroy(gameObject);
    }
}
```

You can also pick a body in the Inspector: `public PurrRigidbody target;`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Call the same functions on the other body. You can export a field for it, or get it from a [touch](touches.md) or a [query](queries.md).
{% endtab %}
{% tab title="Three.js" %}
Set the same options on the other object's body, such as `crate.body.impulse`. You can get the object from a [touch](touches.md) or a [query](queries.md), or with `Crate.findAll()`.
{% endtab %}
{% tab title="Unreal" %}
Get its Purr Body, and use it like your own. This barrel pushes everything around it away:

{% code title="Barrel.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Barrel.generated.h"

UCLASS()
class ABarrel : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 800;
	UPROPERTY(EditAnywhere) float Radius = 600;

	void Explode()
	{
		const FVector Here = GetActorLocation();
		TArray<ASimulatedActor*> Near;
		Match::SphereOverlapActors(Near, Here, Radius, this);
		for (ASimulatedActor* Each : Near)
			if (auto* Hit = Each->FindComponentByClass<UPurrBodyComponent>())
				Hit->AddRadialImpulse(Here, Radius, Speed, RIF_Linear, true);
		Destroy();
	}
};
```
{% endcode %}

`RIF_Linear` pushes less the farther the body is. `AddRadialForce` with a strength below 0 pulls, like a black hole.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **A push shows in the speed one tick later.** Physics steps after your `[Simulate]` methods, as it does after `FixedUpdate`. To read the result in the same tick, mark the method `[Simulate, After(Stages.Physics)]`.
* **To teleport, `transform.position` works too.** The body keeps its speed.
* **To show the speed in an Animator or a HUD,** see [Physics outside simulated code](plain-code.md).
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Let friction carry what is on a platform.** Don't also move the crate in your code. It can slip when the platform turns back.
* **A platform without a script** can move too: export an `AnimatableBody3D` field on a simulated script, and change its `global_position` there. Or move the simulated node that it is under.
{% endtab %}
{% tab title="Three.js" %}
* **To take a body out of the physics,** set `body.enabled = false`.
* **To read where the physics step put a body,** mark the method `@simulate @after(Stages.Physics)`.
{% endtab %}
{% tab title="Unreal" %}
* **`SetActorLocation` teleports a dynamic body.** A kinematic body moves there during the tick, and pushes what is in its way.
* **`Tick` can't read a body's speed.** Save it in a `UPROPERTY` in simulated code, and read that.
* **To make a car tip over less,** lower its **Center Of Mass Offset**.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [More about moving bodies](moving-bodies/details.md): keep a list of bodies, and look up what a `PurrRigidbody` has.
{% endtab %}
{% tab title="Unreal" %}
* [Physics in Unreal](../../unreal/physics.md): all settings and functions of a Purr Body.
{% endtab %}
{% endtabs %}
* [Collisions and triggers](touches.md): react to what your bodies hit.
* [Joints](joints.md): hold bodies together.
* [Characters](character.md): make a player that walks and jumps.
