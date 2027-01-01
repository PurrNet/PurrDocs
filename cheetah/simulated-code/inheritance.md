---
description: Build simulated classes on top of a shared base class, override its methods, and find every object that derives from it.
---

# Base classes and inheritance

When several kinds of object do mostly the same thing, put the shared part in a base class. A simulated class can derive from another simulated class, as anywhere else in your language.

The example here is a set of pickups. They all spin, and each kind is worth a different number of points.

## Write the base class

{% tabs %}
{% tab title="Unity" %}
```csharp
public abstract class Pickup : SimulatedIdentity
{
    public abstract int Points();

    [Simulate]
    protected virtual void Spin()
    {
        transform.Rotate(0, 90 * Match.deltaTime, 0);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="pickup.gd" %}
```gdscript
class_name Pickup
extends SimulatedIdentity


func points() -> int:
	return 0


#@simulate
func _spin(delta: float) -> void:
	rotate_y(delta)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Pickup.cs" %}
```csharp
public abstract partial class Pickup : SimulatedIdentity
{
    public abstract int Points();

    [Simulate]
    protected virtual void Spin()
    {
        Rotation += new Vector3(0, Match.DeltaTime, 0);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="pickup.ts" %}
```ts
import {
    Match, Quat, simulate, Simulated, Vec3, type i32
} from "@purrnet/cheetah";

export abstract class Pickup extends Simulated {
    abstract points(): i32;

    @simulate spin() {
        const turn = Quat.axisAngle(Vec3.up, Match.deltaTime);
        this.rotation = this.rotation.mul(turn);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Pickup.h" %}
```cpp
UCLASS(Abstract)
class APickup : public ASimulatedActor
{
	GENERATED_BODY()

public:
	virtual int32 Points() const PURE_VIRTUAL(APickup::Points, return 0;);

	SIMULATE() virtual void Spin()
	{
		AddActorLocalRotation(FRotator(0, 90 * Match::DeltaTime(), 0));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Derive a class from it

A coin has its own points, and spins like every pickup:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Coin : Pickup
{
    public int bonusPoints = 5;

    public override int Points() => bonusPoints;
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="coin.gd" %}
```gdscript
class_name Coin
extends Pickup

@export var bonus_points := 5


func points() -> int:
	return bonus_points
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Coin.cs" %}
```csharp
public partial class Coin : Pickup
{
    [Export] public int BonusPoints = 5;

    public override int Points() => BonusPoints;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="coin.ts" %}
```ts
import { type i32 } from "@purrnet/cheetah";
import { Pickup } from "./pickup.js";

export class Coin extends Pickup {
    bonusPoints: i32 = 5;

    points(): i32 { return this.bonusPoints; }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Coin.h" %}
```cpp
UCLASS()
class ACoin : public APickup
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) int32 BonusPoints = 5;

	virtual int32 Points() const override { return BonusPoints; }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Override what it does each tick

A jump boost spins like the others, and also bobs up and down. It calls the base's method first, then adds its own movement:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class JumpBoost : Pickup
{
    public float duration = 5f;

    public override int Points() => 1;

    [Simulate]
    protected override void Spin()
    {
        base.Spin();
        var bob = Mathf.Sin(Match.time * 3) * 0.01f;
        transform.localPosition += Vector3.up * bob;
    }
}
```

Mark the override with `[Simulate]` too.
{% endtab %}
{% tab title="Godot" %}
{% code title="jump_boost.gd" %}
```gdscript
class_name JumpBoost
extends Pickup

@export var duration := 5.0


func points() -> int:
	return 1


func _spin(delta: float) -> void:
	super(delta)
	position.y += sin(Match.time * 3.0) * 0.01
```
{% endcode %}

The base already has `#@simulate`, so the override doesn't need it.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="JumpBoost.cs" %}
```csharp
public partial class JumpBoost : Pickup
{
    [Export] public float Duration = 5f;

    public override int Points() => 1;

    [Simulate]
    protected override void Spin()
    {
        base.Spin();
        Position += Vector3.Up * Mathf.Sin(Match.Time * 3) * 0.01f;
    }
}
```
{% endcode %}

Mark the override with `[Simulate]` too.
{% endtab %}
{% tab title="Three.js" %}
{% code title="jump_boost.ts" %}
```ts
import { Match, Vec3, type i32 } from "@purrnet/cheetah";
import { Pickup } from "./pickup.js";

export class JumpBoost extends Pickup {
    duration = 5;

    points(): i32 { return 1; }

    override spin() {
        super.spin();
        const bob = Math.sin(Match.time * 3) * 0.01;
        this.position = this.position.add(Vec3.up.scale(bob));
    }
}
```
{% endcode %}

The base already has `@simulate`, so the override doesn't need it.
{% endtab %}
{% tab title="Unreal" %}
{% code title="JumpBoost.h" %}
```cpp
UCLASS()
class AJumpBoost : public APickup
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Duration = 5;

	virtual int32 Points() const override { return 1; }

	virtual void Spin() override
	{
		Super::Spin();
		AddActorWorldOffset(FVector::UpVector * FMath::Sin(Match::Time() * 3));
	}
};
```
{% endcode %}

The base already has `SIMULATE()`, so the override doesn't need it.
{% endtab %}
{% endtabs %}

## Find every object of the base

A search for the base class finds all the classes under it. This collector picks up any pickup near it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Collector : SimulatedIdentity
{
    public int score;
    public float boosted;

    [Simulate]
    void Collect()
    {
        foreach (var pickup in FindAll<Pickup>())   // coins and jump boosts
        {
            var apart = pickup.transform.position - transform.position;
            if (apart.magnitude > 1) continue;

            score += pickup.Points();
            if (pickup is JumpBoost boost) boosted = boost.duration;
            Destroy(pickup.gameObject);
        }
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="collector.gd" %}
```gdscript
class_name Collector
extends SimulatedIdentity

var score := 0
var boosted := 0.0


#@simulate
func _collect(_delta: float) -> void:
	for pickup: Pickup in Simulated.find_all(Pickup):   # coins and jump boosts
		if pickup.global_position.distance_to(global_position) > 1.0:
			continue
		score += pickup.points()
		if pickup is JumpBoost:
			boosted = (pickup as JumpBoost).duration
		pickup.queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Collector.cs" %}
```csharp
public partial class Collector : SimulatedIdentity
{
    public int Score;
    public float Boosted;

    [Simulate]
    void Collect()
    {
        foreach (var pickup in FindAll<Pickup>())   // coins and jump boosts
        {
            if (pickup.GlobalPosition.DistanceTo(GlobalPosition) > 1) continue;

            Score += pickup.Points();
            if (pickup is JumpBoost boost) Boosted = boost.Duration;
            pickup.QueueFree();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="collector.ts" %}
```ts
import { simulate, Simulated, type i32 } from "@purrnet/cheetah";
import { JumpBoost } from "./jump_boost.js";
import { Pickup } from "./pickup.js";

export class Collector extends Simulated {
    score: i32 = 0;
    boosted = 0;

    @simulate collect() {
        for (const pickup of Pickup.findAll()) {   // coins and jump boosts
            if (pickup.position.distance(this.position) > 1) continue;

            this.score += pickup.points();
            if (pickup instanceof JumpBoost) this.boosted = pickup.duration;
            pickup.destroy();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Collector.h" %}
```cpp
UCLASS()
class ACollector : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Score = 0;
	UPROPERTY() float Boosted = 0;

	SIMULATE() void Collect()
	{
		// Finds coins and jump boosts
		for (APickup* Pickup : Match::FindAll<APickup>())
		{
			const FVector Apart = Pickup->GetActorLocation() - GetActorLocation();
			if (Apart.Size() > 100) continue;

			Score += Pickup->Points();
			const AJumpBoost* Boost = Cast<AJumpBoost>(Pickup);
			if (Boost) Boosted = Boost->Duration;
			Pickup->Destroy();
		}
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

`Points` runs the version of the pickup's own class. To read a field that only one class has, test the class first, as for the jump boost's duration.

## Good to know

* **A command can't be overridden.** Have the command call an ordinary method, and override that method.
* **Local code is inherited too.** The base's views and local handlers also run for the classes under it.

{% tabs %}
{% tab title="Unity" %}
* **A field of the base class** (`public Pickup next;`) takes any pickup in the Inspector.
* **Keep both classes in the same assembly.** A base class from another assembly gives an error.
* **In plain C#**, find them with Unity's `FindObjectsByType<Pickup>(FindObjectsSortMode.None)`. On Unity 6000.5 and newer, leave out the argument.
{% endtab %}
{% tab title="Godot" %}
* **You can extend a file too:** `extends "res://pickup.gd"` works like `extends Pickup`.
{% endtab %}
{% tab title="Three.js" %}
* **Spawn the classes under the base,** not the abstract base. `spawn` takes any field, whichever class declares it: `Coin.spawn({ bonusPoints: 7 })`.
{% endtab %}
{% tab title="Unreal" %}
* **A property of the base class** (`UPROPERTY() TObjectPtr<APickup> Next;`) takes any pickup.
* **Blueprints can derive from simulated C++ classes,** and from each other. To override a C++ method in a graph, make it a `BlueprintNativeEvent`. The **Parent** node calls the C++ body. See [Blueprints](../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

## Next

* [More about inheritance](inheritance/details.md): interfaces, the order methods run in, and errors.
* [Simulated scripts](simulated-scripts.md): the rules every simulated class follows.
* [Commands](commands.md): change the match from a button or a menu.
