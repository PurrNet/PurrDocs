---
description: Drive a car's wheels from your own code, change their grip and read what they stand on.
---

# Car wheels

[PurrCar](cars.md) drives a whole car for you. When you want your own engine or gearbox, leave it out and tell each wheel what to do.

## Drive the wheels yourself

Set the motor, the steering and the brakes every tick:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Car : SimulatedIdentity
{
    public PurrWheelCollider frontLeft, frontRight, rearLeft, rearRight;

    [Simulate]
    void Drive()
    {
        float gas = Input.GetAxisRaw("Vertical") * 1500;
        float turn = Input.GetAxisRaw("Horizontal") * 30;
        float brake = Input.GetKey(KeyCode.Space) ? 3000 : 0;

        rearLeft.motorTorque = gas;
        rearRight.motorTorque = gas;
        frontLeft.steerAngle = turn;
        frontRight.steerAngle = turn;
        rearLeft.brakeTorque = brake;
        rearRight.brakeTorque = brake;
    }
}
```

It works like Unity's `WheelCollider`, with the same names. Torque is in newton meters and steering in degrees.
{% endtab %}
{% tab title="Godot" %}
{% code title="car.gd" %}
```gdscript
class_name Car
extends SimulatedVehicleBody3D


func _ready() -> void:
	Simulated.on(tick, _drive)


func _drive(_delta: float) -> void:
	engine_force = Input.get_axis("move_back", "move_forward") * 1500.0
	steering = Input.get_axis("move_right", "move_left") * 0.5
	brake = 30.0 if Input.is_action_pressed("ui_accept") else 0.0
```
{% endcode %}

The car passes it on: the engine to the wheels with **Use As Traction**, the steering to those with **Use As Steering**, and the brake to all. You can also set each wheel by itself.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Car.cs" %}
```csharp
public partial class Car : SimulatedVehicleBody3D
{
    [Simulate]
    void Drive()
    {
        EngineForce = Input.GetAxis("move_back", "move_forward") * 1500;
        Steering = Input.GetAxis("move_right", "move_left") * 0.5f;
        Brake = Input.IsActionPressed("ui_accept") ? 30 : 0;
    }
}
```
{% endcode %}

The car passes it on: the engine to the wheels with **Use As Traction**, the steering to those with **Use As Steering**, and the brake to all. You can also set each wheel by itself.
{% endtab %}
{% tab title="Three.js" %}
{% code title="driver.ts" %}
```ts
import { Physics3D, simulate, Simulated } from "@purrnet/cheetah";
import { Pedals } from "./racer.js";

export class Driver extends Simulated {
    @simulate drive(
        pedals: Pedals,
        frontLeft: Physics3D.WheelCollider, frontRight: Physics3D.WheelCollider,
        rearLeft: Physics3D.WheelCollider, rearRight: Physics3D.WheelCollider,
    ) {
        rearLeft.motorTorque = pedals.gas * 1500;
        rearRight.motorTorque = pedals.gas * 1500;
        frontLeft.steerAngle = pedals.turn * 30;
        frontRight.steerAngle = pedals.turn * 30;
        rearLeft.brakeTorque = pedals.drift ? 3000 : 0;
        rearRight.brakeTorque = pedals.drift ? 3000 : 0;
    }
}
```
{% endcode %}

A parameter is the wheel of that name in the car's `defineEntity`. `Pedals` is the input from [Cars](cars.md). Use this class in place of `Racer` and `Physics3D.Car`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Car.h" %}
```cpp
SIMULATE(WithOwner) void Drive()
{
	const float Gas = ((Input::IsKeyDown(EKeys::W) ? 1 : 0) - (Input::IsKeyDown(EKeys::S) ? 1 : 0)) * 1500;
	const float Turn = ((Input::IsKeyDown(EKeys::D) ? 1 : 0) - (Input::IsKeyDown(EKeys::A) ? 1 : 0)) * 30;
	const float Brake = Input::IsKeyDown(EKeys::SpaceBar) ? 3000 : 0;

	RearLeft->SetDriveTorque(Gas);
	RearRight->SetDriveTorque(Gas);
	FrontLeft->SetSteerAngle(Turn);
	FrontRight->SetSteerAngle(Turn);
	RearLeft->SetBrakeTorque(Brake);
	RearRight->SetBrakeTorque(Brake);
}
```
{% endcode %}

This goes in your car's class, whose fields are its four `UPurrWheelComponent`s. Torque is in newton meters and steering in degrees.
{% endtab %}
{% endtabs %}

## Change the grip

Less grip makes a car slide, on ice or with worn tires:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class IcyTires : SimulatedIdentity
{
    public PurrWheelCollider[] wheels;

    [On<Events.Spawned>]
    void OnSpawned()
    {
        foreach (var wheel in wheels)
        {
            var friction = wheel.sidewaysFriction;
            // 1 is full grip
            friction.stiffness = 0.4f;
            wheel.sidewaysFriction = friction;
        }
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="icy_car.gd" %}
```gdscript
class_name IcyCar
extends SimulatedVehicleBody3D

@onready var wheels: Array[VehicleWheel3D] = [$FrontLeft, $FrontRight, $RearLeft, $RearRight]


func _ready() -> void:
	Simulated.on(spawned, _on_ice)


func _on_ice() -> void:
	for wheel in wheels:
		wheel.wheel_friction_slip = 1.0
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="IcyCar.cs" %}
```csharp
public partial class IcyCar : SimulatedVehicleBody3D
{
    [Export] public VehicleWheel3D[] Wheels;

    [On<Events.Spawned>]
    void OnIce()
    {
        foreach (var wheel in Wheels)
            wheel.WheelFrictionSlip = 1;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="icy-tires.ts" %}
```ts
import { Events, on, Physics3D, Simulated } from "@purrnet/cheetah";

export class IcyTires extends Simulated {
    @on(Events.Spawned) onSpawned(rearLeft: Physics3D.WheelCollider, rearRight: Physics3D.WheelCollider) {
        // 1 is full grip
        rearLeft.sidewaysFriction.stiffness = 0.4;
        rearRight.sidewaysFriction.stiffness = 0.4;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="IcyRoad.h" %}
```cpp
UCLASS()
class AIcyRoad : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ON(Spawned) void Freeze()
	{
		for (UPurrWheelComponent* Wheel : Match::FindAll<UPurrWheelComponent>())
		{
			FPurrWheelFriction Friction = Wheel->GetSidewaysFriction();
			// 1 is full grip
			Friction.Stiffness = 0.4f;
			Wheel->SetSidewaysFriction(Friction);
		}
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Read the ground

A wheel knows whether it touches the ground, and how much its tire slips. This gives points for drifting:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Drift : SimulatedIdentity
{
    public PurrWheelCollider rear;
    public float points;

    [Simulate]
    void Score()
    {
        if (rear.GetGroundHit(out WheelHit hit) && Mathf.Abs(hit.sidewaysSlip) > 0.3f)
            points += Match.deltaTime;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="drift_car.gd" %}
```gdscript
class_name DriftCar
extends SimulatedVehicleBody3D

@onready var rear: VehicleWheel3D = $RearLeft
var points := 0.0


func _ready() -> void:
	Simulated.on(tick, _score)


func _score(delta: float) -> void:
	if rear.is_in_contact() and rear.get_skidinfo() < 0.7:
		points += delta
```
{% endcode %}

`get_skidinfo()` is `1` when the tire rolls and `0` when it slides. `get_contact_body()` is what the wheel stands on.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="DriftCar.cs" %}
```csharp
public partial class DriftCar : SimulatedVehicleBody3D
{
    [Export] public VehicleWheel3D Rear;
    public float Points;

    [Simulate]
    void Score()
    {
        if (Rear.IsInContact() && Rear.GetSkidinfo() < 0.7f)
            Points += Match.DeltaTime;
    }
}
```
{% endcode %}

`GetSkidinfo()` is `1` when the tire rolls and `0` when it slides. `GetContactBody()` is what the wheel stands on.
{% endtab %}
{% tab title="Three.js" %}
{% code title="drift.ts" %}
```ts
import { Match, Physics3D, simulate, Simulated, type f32 } from "@purrnet/cheetah";

export class Drift extends Simulated {
    points: f32 = 0;

    @simulate score(rearLeft: Physics3D.WheelCollider) {
        const hit = rearLeft.groundHit();
        if (hit !== null && Math.abs(hit.sidewaysSlip) > 0.3) this.points += Match.deltaTime;
    }
}
```
{% endcode %}

`groundHit()` is `null` in the air.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Drift.h" %}
```cpp
UCLASS()
class ADrift : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<ACar> Car;
	UPROPERTY() float Points = 0;

	SIMULATE() void Score()
	{
		if (!Car) return;
		const UPurrWheelComponent* Rear = Car->RearLeft;
		if (Rear->IsGrounded() && FMath::Abs(Rear->GetSidewaysSlip()) > 0.3f) Points += Match::DeltaTime();
	}
};
```
{% endcode %}

`GetGroundActor()` is what the wheel stands on, and `GetGroundForce()` how hard it presses.
{% endtab %}
{% endtabs %}

## Good to know

* **A wheel is a ray, not a shape.** It finds the ground below it, but nothing bumps into it and no raycast hits it. The car's collider does that.
* **Change wheels in simulated code only.** Anywhere else it would change on one machine, so you get an error that says what to write.

## Next

* [Cars](cars.md): set up the car, or let PurrCar drive it.
* [Effects and sounds](../../simulated-code/effects.md): skid marks and engine noise.
