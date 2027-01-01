---
description: Drive a car's wheels from your own code, change their grip and read what they stand on.
---

# Car wheels

[PurrCar](cars.md) drives a whole car for you. For your own engine or gearbox, leave it out and set the wheels from your code.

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

`PurrWheelCollider` works like Unity's `WheelCollider` and has the same members. If you converted a car, change the type in your script and drag the wheels in again.
{% endtab %}
{% tab title="Godot" %}
{% code title="car.gd" %}
```gdscript
class_name Car
extends SimulatedVehicleBody3D


#@simulate
func _drive(_delta: float) -> void:
	engine_force = Input.get_axis("move_back", "move_forward") * 1500.0
	steering = Input.get_axis("move_right", "move_left") * 0.5
	brake = 30.0 if Input.is_action_pressed("ui_accept") else 0.0
```
{% endcode %}

The engine drives the wheels with **Use As Traction**, and the steering turns those with **Use As Steering**. You can also set each wheel on its own.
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

The engine drives the wheels with **Use As Traction**, and the steering turns those with **Use As Steering**. You can also set each wheel on its own.
{% endtab %}
{% tab title="Three.js" %}
{% code title="driver.ts" %}
```ts
import { Physics3D, simulate, Simulated } from "@purrnet/cheetah";
import { Pedals } from "./racer.js";

export class Driver extends Simulated {
    @simulate drive(
        pedals: Pedals,
        frontLeft: Physics3D.WheelCollider,
        frontRight: Physics3D.WheelCollider,
        rearLeft: Physics3D.WheelCollider,
        rearRight: Physics3D.WheelCollider,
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

Each parameter is the wheel with that name in the car's `defineEntity`. `Pedals` is the input class from [Cars](cars.md). Use `Driver` in place of `Racer` and `Physics3D.Car`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Car.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "PurrWheel.h"
#include "Components/BoxComponent.h"
#include "Car.generated.h"

UCLASS()
class ACar : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrWheelComponent> FrontLeft;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrWheelComponent> FrontRight;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrWheelComponent> RearLeft;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrWheelComponent> RearRight;

	ACar()
	{
		RootComponent = CreateDefaultSubobject<UBoxComponent>(TEXT("Box"));
		Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
		FrontLeft = AddWheel(TEXT("FrontLeft"));
		FrontRight = AddWheel(TEXT("FrontRight"));
		RearLeft = AddWheel(TEXT("RearLeft"));
		RearRight = AddWheel(TEXT("RearRight"));
	}

	SIMULATE(WithOwner) void Drive()
	{
		const float Gas =
			Input::IsKeyDown(EKeys::W) - Input::IsKeyDown(EKeys::S);
		const float Turn =
			Input::IsKeyDown(EKeys::D) - Input::IsKeyDown(EKeys::A);
		const float Brake = Input::IsKeyDown(EKeys::SpaceBar) ? 3000 : 0;

		RearLeft->SetDriveTorque(Gas * 1500);
		RearRight->SetDriveTorque(Gas * 1500);
		FrontLeft->SetSteerAngle(Turn * 30);
		FrontRight->SetSteerAngle(Turn * 30);
		RearLeft->SetBrakeTorque(Brake);
		RearRight->SetBrakeTorque(Brake);
	}

private:
	UPurrWheelComponent* AddWheel(const TCHAR* Name)
	{
		auto* Wheel = CreateDefaultSubobject<UPurrWheelComponent>(Name);
		Wheel->SetupAttachment(RootComponent);
		return Wheel;
	}
};
```
{% endcode %}

Place the wheels in a Blueprint of this class. Torque is in newton meters and steering in degrees.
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

@onready var wheels: Array[VehicleWheel3D] = [
	$FrontLeft, $FrontRight, $RearLeft, $RearRight,
]


#@on(spawned)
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
    @on(Events.Spawned) wear(
        rearLeft: Physics3D.WheelCollider,
        rearRight: Physics3D.WheelCollider,
    ) {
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
		for (auto* Wheel : Match::FindAll<UPurrWheelComponent>())
		{
			auto Friction = Wheel->GetSidewaysFriction();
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
        if (!rear.GetGroundHit(out WheelHit hit)) return;   // in the air
        if (Mathf.Abs(hit.sidewaysSlip) > 0.3f)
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


#@simulate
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
        if (hit === null) return;   // in the air
        if (Math.abs(hit.sidewaysSlip) > 0.3)
            this.points += Match.deltaTime;
    }
}
```
{% endcode %}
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
		const auto* Rear = Car->RearLeft.Get();
		if (!Rear->IsGrounded()) return;
		if (FMath::Abs(Rear->GetSidewaysSlip()) > 0.3f)
			Points += Match::DeltaTime();
	}
};
```
{% endcode %}

`GetGroundActor()` is what the wheel stands on, and `GetGroundForce()` how hard it presses.
{% endtab %}
{% endtabs %}

## Show it on a dashboard

{% tabs %}
{% tab title="Unity" %}
Any script can read a wheel, but only simulated code can change one:

```csharp
public class Dashboard : MonoBehaviour
{
    public PurrWheelCollider wheel;
    public UnityEngine.UI.Text rpm;

    void Update() => rpm.text = wheel.rpm.ToString("0");
}
```
{% endtab %}
{% tab title="Godot" %}
Keep the value in a field in the tick, and show the field:

{% code title="dashboard_car.gd" %}
```gdscript
class_name DashboardCar
extends SimulatedVehicleBody3D

@onready var rear: VehicleWheel3D = $RearLeft
@onready var _dial: Label = $Hud/Rpm
var rpm := 0.0


#@simulate
func _measure(_delta: float) -> void:
	rpm = rear.get_rpm()


func _process(_delta: float) -> void:
	_dial.text = "%d" % rpm
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Keep the value in a field in the tick, and show the field:

{% code title="DashboardCar.cs" %}
```csharp
public partial class DashboardCar : SimulatedVehicleBody3D
{
    [Export] public VehicleWheel3D Rear;
    [Export] public Label Dial;
    public float Rpm;

    [Simulate] void Measure() => Rpm = Rear.GetRpm();

    [View] void ShowRpm() => Dial.Text = Rpm.ToString("0");
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Your page can read a wheel, but only simulated code can change one:

{% code title="dashboard.ts" %}
```ts
import { Physics3D, Simulated, view } from "@purrnet/cheetah";
import { Driver } from "./driver.js";

const rpm = document.querySelector("#rpm")!;

export class Dashboard extends Simulated {
    @view static show(
        driver: Driver, rearLeft: Physics3D.WheelCollider,
    ) {
        if (driver.isOwner)
            rpm.textContent = rearLeft.rpm.toFixed(0);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
`Tick`, a widget and a Blueprint's Event Tick can read a wheel, but only simulated code can change one:

```cpp
const float Rpm = Car->RearLeft->GetRPM();
RpmText->SetText(FText::AsNumber(FMath::RoundToInt(Rpm)));
```
{% endtab %}
{% endtabs %}

## Good to know

* **A wheel is a ray, not a shape.** It finds the ground below it, but nothing bumps into it and no raycast hits it. The car's collider does that.
* **A motor, a brake and a steering angle stay as they are** until your code sets them again.
{% tabs %}
{% tab title="Unity" %}
* **To place a wheel's model from code,** leave **Wheel Mesh** empty and use `GetWorldPose` in a [view](../../simulated-code/views.md).
* **A wheel stands on every layer** except its `excludeLayers`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Don't move a `VehicleWheel3D` in code.** Set its rest length, its travel or its steering.
* **Engine Force, Steering and Brake in the car's Inspector do nothing,** as in Godot. Set them in code, or on each wheel.
{% endtab %}
{% tab title="Three.js" %}
* **To place a wheel's model from code,** leave out `mesh` and use the `position` and `rotation` of `wheel.worldPose()`.
* **A wheel stands on what its body collides with.** Give it a `mask` to change that.
{% endtab %}
{% tab title="Unreal" %}
* **Read and change settings with functions** in simulated code, such as `GetWheelRadius` and `SetSpringRate`.
* **A wheel stands on what its Wheel Trace Collision Responses block.**
{% endtab %}
{% endtabs %}

## Next

* [Cars](cars.md): set up the car, or let PurrCar drive it.
* [Effects and sounds](../../simulated-code/effects.md): skid marks and engine noise.
