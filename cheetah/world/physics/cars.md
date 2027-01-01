---
description: Make a car with suspension, tires and a handbrake that drives the same for every player.
---

# Cars

A car is a physics body held up by its wheels. Each wheel finds the ground under it, carries the car on a spring, and grips with its tire.

**PurrCar** (`Physics3D.Car` in Three.js) drives it for you. You give it the pedals, and it works out what every wheel does.

## 1. Set up the car

{% tabs %}
{% tab title="Unity" %}
**You already have a car with Unity's `WheelCollider`s?** Right-click it in the Hierarchy and choose **PurrNet Cheetah > Make Bodies Simulated**. Then go to step 2.

**Starting from nothing:**

1. Put a `PurrRigidbody` with a **Mass** of 1500 and a `BoxCollider` on the car.
2. Under it, add an empty object for each wheel, at the top of its suspension. Give each a **Purr Wheel Collider**.
3. Set each wheel's **Radius** and **Suspension Distance** to fit your model. The Scene view draws both.
4. Drag the wheel's model into **Wheel Mesh**. The model then turns, steers and bounces without code.

Keep the model next to the wheel's object, not above it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Make a `VehicleBody3D` with a **Mass** of 1000 and a `CollisionShape3D`.
2. Under it, add a `VehicleWheel3D` for each wheel, at the top of its suspension.
3. Turn on **Use As Traction** for the wheels the engine drives, and **Use As Steering** for the ones that steer.
4. Set each wheel's **Radius** and **Rest Length** to fit your model, and its **Stiffness** to about 40.
5. Put the wheel's model under its `VehicleWheel3D`. The model then turns, steers and bounces without code.

These are Godot's own nodes, so a car you already have works too. The car's front faces **+z**.
{% endtab %}
{% tab title="Three.js" %}
Give the entity a body, a collider, a `Physics3D.Car` and a wheel for each corner. The example in step 2 has all of them.

* `center` is the top of the wheel's suspension.
* `mesh: "WheelFL"` names the wheel's object in your model. That object then turns, steers and bounces without code.
* The car's front faces **+z**, as in glTF models.
{% endtab %}
{% tab title="Unreal" %}
1. Make a Blueprint of your car's class. Its root is the body: a **Box Collision**, or a mesh with collision.
2. **Add > Purr Body**, with a **Mass** of 1500.
3. **Add > Purr Wheel** for each wheel, where the wheel is at rest. Set its **Wheel Radius**, **Suspension Max Raise** and **Suspension Max Drop**.
4. Put each wheel's mesh under its Purr Wheel. The mesh then turns, steers and bounces without code.

Chaos Vehicles don't work in a match, because they behave a little differently on every machine.
{% endtab %}
{% endtabs %}

## 2. Drive it

{% tabs %}
{% tab title="Unity" %}
Add a **Purr Car** next to the `PurrRigidbody`. It finds the wheels itself. Then give it the pedals every tick:

```csharp
public class Racer : SimulatedIdentity
{
    [Simulate]
    void Drive(PurrCar car)
    {
        car.throttle = Input.GetAxisRaw("Vertical");
        car.steer = Input.GetAxisRaw("Horizontal");
        car.handbrake = Input.GetKey(KeyCode.Space);
    }
}
```

| Pedal | What it does |
|---|---|
| `throttle` | From -1 to 1. Below 0 it brakes first, then drives backwards |
| `steer` | From -1 to 1. Above 0 turns right |
| `brake` | From 0 to 1 |
| `handbrake` | Locks the rear wheels, so the tail slides out |
{% endtab %}
{% tab title="Godot" %}
Add a **PurrCar** node directly under the `VehicleBody3D`. Then give it the pedals every tick:

{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedVehicleBody3D

@onready var car: PurrCar = $PurrCar


#@simulate
func _drive(_delta: float) -> void:
	car.throttle = Input.get_axis("move_back", "move_forward")
	car.steer = Input.get_axis("move_right", "move_left")
	car.handbrake = Input.is_action_pressed("ui_accept")
```
{% endcode %}

| Pedal | What it does |
|---|---|
| `throttle` | From -1 to 1. Below 0 it brakes first, then drives backwards |
| `steer` | From -1 to 1. Above 0 turns left |
| `brake` | From 0 to 1 |
| `handbrake` | Locks the wheels that don't steer, so the tail slides out |
{% endtab %}
{% tab title="Godot C#" %}
Add a `Node` directly under the `VehicleBody3D` and attach `addons/purr/csharp/PurrCar.cs` to it. Then give it the pedals every tick:

{% code title="Racer.cs" %}
```csharp
public partial class Racer : SimulatedVehicleBody3D
{
    [Simulate]
    void Drive(PurrCar car)
    {
        car.Throttle = Input.GetAxis("move_back", "move_forward");
        car.Steer = Input.GetAxis("move_right", "move_left");
        car.Handbrake = Input.IsActionPressed("ui_accept");
    }
}
```
{% endcode %}

| Pedal | What it does |
|---|---|
| `Throttle` | From -1 to 1. Below 0 it brakes first, then drives backwards |
| `Steer` | From -1 to 1. Above 0 turns left |
| `Brake` | From 0 to 1 |
| `Handbrake` | Locks the wheels that don't steer, so the tail slides out |

The **PurrCar** in the Add Child Node window is for GDScript. C# can't drive that one.
{% endtab %}
{% tab title="Three.js" %}
Ask for the car in the tick, and give it the pedals:

{% code title="racer.ts" %}
```ts
import {
    defineEntity, Events, Input, on, Physics3D, simulate, Simulated, Vec3,
    type Devices, type f32,
} from "@purrnet/cheetah";

export class Pedals extends Input {
    gas: f32 = 0;
    turn: f32 = 0;
    drift = false;

    sample(devices: Devices) {
        const k = devices.keyboard;
        this.gas = (k.w.pressed ? 1 : 0) - (k.s.pressed ? 1 : 0);
        this.turn = (k.a.pressed ? 1 : 0) - (k.d.pressed ? 1 : 0);
        this.drift = k.space.pressed;
    }
}

export class Racer extends Simulated {
    @simulate
    drive(pedals: Pedals, car: Physics3D.Car) {
        car.throttle = pedals.gas;
        car.steer = pedals.turn;
        car.handbrake = pedals.drift;
    }

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        RaceCar.spawn({ position: new Vec3(0, 1, 0), owner: e.player });
    }
}

const WHEEL = { radius: 0.35, suspensionDistance: 0.3 };

export const RaceCar = defineEntity({
    racer: Racer,
    body: new Physics3D.Body({ mass: 1500 }),
    box: new Physics3D.BoxCollider({ size: new Vec3(1.8, 0.5, 4) }),
    car: new Physics3D.Car({ topSpeed: 50, drive: "all" }),
    frontLeft: new Physics3D.WheelCollider({
        ...WHEEL, center: new Vec3(0.8, -0.1, 1.3),
    }),
    frontRight: new Physics3D.WheelCollider({
        ...WHEEL, center: new Vec3(-0.8, -0.1, 1.3),
    }),
    rearLeft: new Physics3D.WheelCollider({
        ...WHEEL, center: new Vec3(0.8, -0.1, -1.3),
    }),
    rearRight: new Physics3D.WheelCollider({
        ...WHEEL, center: new Vec3(-0.8, -0.1, -1.3),
    }),
});
```
{% endcode %}

| Pedal | What it does |
|---|---|
| `throttle` | From -1 to 1. Below 0 it brakes first, then drives backwards |
| `steer` | From -1 to 1. Above 0 turns left |
| `brake` | From 0 to 1 |
| `handbrake` | Locks the rear wheels, so the tail slides out |
{% endtab %}
{% tab title="Unreal" %}
Give the car a **Purr Car**. It finds the wheels itself. In C++, make it in the constructor and give it the pedals every tick:

{% code title="Racer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrCar.h"
#include "Racer.generated.h"

UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// Its body and wheels are in its Blueprint
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrCarComponent> Pedals;

	ARacer()
	{
		Pedals = CreateDefaultSubobject<UPurrCarComponent>(TEXT("Pedals"));
	}

	SIMULATE(WithOwner) void Drive()
	{
		Pedals->Throttle =
			Input::IsKeyDown(EKeys::W) - Input::IsKeyDown(EKeys::S);
		Pedals->Steer =
			Input::IsKeyDown(EKeys::D) - Input::IsKeyDown(EKeys::A);
		Pedals->bHandbrake = Input::IsKeyDown(EKeys::SpaceBar);
	}
};
```
{% endcode %}

In a Blueprint, choose **Add > Purr Car** instead, and use its **Set Throttle**, **Set Steer**, **Set Brake** and **Set Handbrake** from Event Simulated Tick.

| Pedal | What it does |
|---|---|
| `Throttle` | From -1 to 1. Below 0 it brakes first, then drives backwards |
| `Steer` | From -1 to 1. Above 0 turns right |
| `Brake` | From 0 to 1 |
| `bHandbrake` | Locks the rear wheels, so the tail slides out |
{% endtab %}
{% endtabs %}

A pedal stays where it is until your code moves it.

## Tune it

{% tabs %}
{% tab title="Unity" %}
| Setting | What it does |
|---|---|
| **Drive** | Which wheels the engine turns: rear, front or all |
| **Top Speed**, **Reverse Speed** | The fastest it goes, in meters a second. 40 is 144 km/h |
| **Acceleration**, **Brake Force** | How quickly it gains and loses speed. The tires still have to hold |
| **Steer Angle**, **Steer Angle At Top Speed** | How far the wheels turn, standing still and at top speed |
| **Steer Speed** | How quickly they turn there |
| **Anti Roll** | How much the car resists leaning in a turn |
| **Downforce** | How hard it is pressed onto the road at top speed. `1` is its own weight |
{% endtab %}
{% tab title="Godot / Godot C#" %}
| Setting | What it does |
|---|---|
| **Top Speed**, **Reverse Speed** | The fastest it goes, in meters a second. 40 is 144 km/h |
| **Acceleration**, **Braking** | How quickly it gains and loses speed. The tires still have to hold |
| **Steer Angle**, **Steer Angle At Top Speed** | How far the wheels turn, standing still and at top speed |
| **Steer Speed** | How quickly they turn there |
| **Anti Roll** | How much the car resists leaning in a turn |
| **Downforce** | How hard it is pressed onto the road at top speed. `1` is its own weight |
{% endtab %}
{% tab title="Three.js" %}
| Setting | What it does |
|---|---|
| `drive` | Which wheels the engine turns: `"rear"`, `"front"` or `"all"` |
| `topSpeed`, `reverseSpeed` | The fastest it goes, in meters a second. 40 is 144 km/h |
| `acceleration`, `brakeForce` | How quickly it gains and loses speed. The tires still have to hold |
| `steerAngle`, `steerAngleAtTopSpeed` | How far the wheels turn, standing still and at top speed |
| `steerSpeed` | How quickly they turn there |
| `antiRoll` | How much the car resists leaning in a turn |
| `downforce` | How hard it is pressed onto the road at top speed. `1` is its own weight |
{% endtab %}
{% tab title="Unreal" %}
| Setting | What it does |
|---|---|
| **Drive** | Which wheels the engine turns: rear, front or all |
| **Top Speed**, **Reverse Speed** | The fastest it goes, in centimeters a second. 4000 is 144 km/h |
| **Acceleration**, **Brake Force** | How quickly it gains and loses speed. The tires still have to hold |
| **Steer Angle**, **Steer Angle At Top Speed** | How far the wheels turn, standing still and at top speed |
| **Steer Speed** | How quickly they turn there |
| **Anti Roll** | How much the car resists leaning in a turn |
| **Downforce** | How hard it is pressed onto the road at top speed. `1` is its own weight |
{% endtab %}
{% endtabs %}

## Good to know

* **Read `speed` for a dashboard or an engine sound.** It is the car's forward speed, and below 0 when it drives backwards.
* **Don't set the wheels yourself while the car has a PurrCar.** It sets their motor, brakes and steering every tick. To drive them from your own code, see [Car wheels](wheels.md).
* **A parked car stays where it is,** on a slope too. It costs almost nothing until something moves it.

## Next

* [Car wheels](wheels.md): drive the wheels yourself, change their grip and score a drift.
* [Bodies and colliders](bodies-and-colliders.md): the body under the car.
