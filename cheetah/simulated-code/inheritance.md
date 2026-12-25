---
description: Build simulated classes on top of a shared base class, override its methods, and find every object that derives from it.
---

# Base classes and inheritance

A simulated class (one that is part of the match) can derive from another simulated class, as in the rest of your language. Use this when several kinds of object share most of their behavior.

The example on this page is a set of pickups. They all spin and give points, but each kind gives a different number of points or moves a little differently.

## Write the base class

{% tabs %}
{% tab title="Unity / Godot C# / Three.js / Unreal" %}
`Pickup` is abstract. Each class under it must say how many points it gives. All of them spin, once every *tick* (a fixed step of the match's time):
{% endtab %}

{% tab title="Godot" %}
`Pickup` is the base script. Each script under it says how many points it gives. All of them spin, once every *tick* (a fixed step of the match's time):
{% endtab %}
{% endtabs %}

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


func _ready() -> void:
	Simulated.on(tick, _spin)


func points() -> int:
	return 0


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
import { Match, Quat, simulate, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export abstract class Pickup extends Simulated {
    abstract points(): i32;

    @simulate spin() {
        this.rotation = this.rotation.mul(Quat.axisAngle(Vec3.up, Match.deltaTime));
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

	SIMULATE() virtual void Spin();
};
```
{% endcode %}

{% code title="Pickup.cpp" %}
```cpp
void APickup::Spin()
{
	AddActorLocalRotation(FRotator(0, 90 * Match::DeltaTime(), 0));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Derive a class from it

A coin gives its own points, and spins as every pickup does. Put it in a file of its own:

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

## Override a method and call the base

A jump boost gives one point. It also overrides the spin method: it calls the base's version first, then bobs up and down. It goes in its own file too:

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
        base.Spin();                                   // Pickup's turn, then a bob of its own
        transform.localPosition += Vector3.up * Mathf.Sin(Match.time * 3) * 0.01f;
    }
}
```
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
	super(delta)                                  # Pickup's turn, then a bob of its own
	position.y += sin(Match.time * 3.0) * 0.01
```
{% endcode %}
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
        base.Spin();                                   // Pickup's turn, then a bob of its own
        Position += Vector3.Up * Mathf.Sin(Match.Time * 3) * 0.01f;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="jump_boost.ts" %}
```ts
import { Match, Vec3, type i32 } from "@purrnet/cheetah";
import { Pickup } from "./pickup.js";

export class JumpBoost extends Pickup {
    duration = 5;

    points(): i32 { return 1; }

    override spin() {                                  // no mark: a @simulate, as Pickup's
        super.spin();                                  // Pickup's turn, then a bob of its own
        this.position = this.position.add(Vec3.up.scale(Math.sin(Match.time * 3) * 0.01));
    }
}
```
{% endcode %}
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
	virtual void Spin() override;                      // no mark: a SIMULATE, as APickup's
};
```
{% endcode %}

{% code title="JumpBoost.cpp" %}
```cpp
void AJumpBoost::Spin()
{
	Super::Spin();                                     // APickup's turn, then a bob of its own
	AddActorWorldOffset(FVector::UpVector * FMath::Sin(Match::Time() * 3));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

You can call the base's version before your own lines, after them, or not at all.

{% tabs %}
{% tab title="Unity / Godot C#" %}
The override of a `[Simulate]` method is marked `[Simulate]` too.
{% endtab %}

{% tab title="Godot" %}
The base's `Simulated.on(tick, _spin)` calls the new `_spin`, so you don't register it again. A script can still have a `_ready()` of its own, for what only it registers.
{% endtab %}

{% tab title="Three.js" %}
The override of a `@simulate` or `@on(...)` method takes no mark. It is the same kind of method as the one it replaces, and runs in the same order.
{% endtab %}

{% tab title="Unreal" %}
The override of a `SIMULATE` or `ON` method needs no mark. It keeps the base's `After`, `Before` and `WithOwner`.
{% endtab %}
{% endtabs %}

## Find every object of the base

This collector finds every pickup near it, whichever class it is. It adds the pickup's points and removes it:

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
        foreach (var pickup in FindAll<Pickup>())     // every Coin and every JumpBoost
        {
            if (Vector3.Distance(pickup.transform.position, transform.position) > 1) continue;
            score += pickup.Points();                  // the Coin's or the JumpBoost's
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


func _ready() -> void:
	Simulated.on(tick, _collect)


func _collect(_delta: float) -> void:
	for pickup: Pickup in Simulated.find_all(Pickup):        # every Coin and every JumpBoost
		if pickup.global_position.distance_to(global_position) > 1.0:
			continue
		score += pickup.points()                              # the Coin's or the JumpBoost's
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
        foreach (var pickup in FindAll<Pickup>())     // every Coin and every JumpBoost
        {
            if (pickup.GlobalPosition.DistanceTo(GlobalPosition) > 1) continue;
            Score += pickup.Points();                  // the Coin's or the JumpBoost's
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
        for (const pickup of Pickup.findAll()) {       // every Coin and every JumpBoost
            if (pickup.position.distance(this.position) > 1) continue;
            this.score += pickup.points();             // the Coin's or the JumpBoost's
            if (pickup instanceof JumpBoost) this.boosted = pickup.duration;
            pickup.destroy();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Collector.cpp" %}
```cpp
void ACollector::Collect()                             // SIMULATE() void Collect();
{
	for (APickup* Pickup : Match::FindAll<APickup>())  // every ACoin and every AJumpBoost
	{
		if (FVector::Dist(Pickup->GetActorLocation(), GetActorLocation()) > 100) continue;
		Score += Pickup->Points();                     // the ACoin's or the AJumpBoost's
		if (AJumpBoost* Boost = Cast<AJumpBoost>(Pickup)) Boosted = Boost->Duration;
		Pickup->Destroy();
	}
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

- A search for `Pickup` gives every coin and every jump boost.
- Asking a pickup for its points runs the version of its own class.
- To use a field that only one class has, test the class first, as the collector does for the jump boost's duration.

{% tabs %}
{% tab title="Unity" %}
In plain C#, use `UnityEngine.Object.FindObjectsByType<Pickup>(FindObjectsSortMode.None)`. It finds the active objects of the base class and of its subclasses.
{% endtab %}
{% endtabs %}

## Details

- **Fields.** Each object holds its own class's fields and the base's.
- **Local code is inherited too.** Views and local handlers (code that runs only on this machine) also run for the classes under the base. An override runs in place of the base's.
- **Cost.** Your build already knows which version runs, so a call costs the same as a plain one. Only a call through a reference tests the object's class.

{% tabs %}
{% tab title="Unity" %}
- **Inspector fields.** A field typed by the base (`public Pickup next;`) takes an object of any class under it.
{% endtab %}

{% tab title="Godot" %}
- **Extending a script.** Use its `class_name` (`extends Pickup`) or its file (`extends "res://pickup.gd"`).
{% endtab %}

{% tab title="Three.js" %}
- **Spawning.** Spawn a class under the base, not the abstract base. You can give `spawn` any field, whichever class declares it: `Coin.spawn({ bonusPoints: 7 })`.
{% endtab %}

{% tab title="Unreal" %}
- **Order.** An override may repeat the same mark with an order of its own. Another mark is an error. `SIMULATE(After = APickup::Spin)` runs after every class's `Spin`.
- **C++ rules.** `Super::Spin()` and `APickup::Spin()` run that class's own version. `final`, `PURE_VIRTUAL(...)` and `= 0` mean what they do in C++. `Cast<T>` tests which class an Actor is.

- **Blueprints.** A Blueprint of a simulated C++ class works, and so does a child Blueprint of a Blueprint. A child's event runs after its parent's. See [Blueprints](../unreal/blueprints.md).
- **Override a C++ method in a Blueprint.** Make the method a `BlueprintNativeEvent`, as anywhere in Unreal. Its graph runs in the match for that Blueprint's Actors, and its **Parent** node is the C++ body.
- **Interfaces.** When classes with no base in common all do the same thing, such as being hurt, use an interface. `Cast<IDamageable>(Touch.Other)` works in simulated code. Keep one in a field as a `UPROPERTY() TScriptInterface<IDamageable>`.

{% hint style="info" %}
Not available in Unreal yet: two methods with the same name (overloads) where one is part of the match.
{% endhint %}
{% endtab %}
{% endtabs %}

## If you get an error

These give an error when you build, at the line:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| What you wrote | What to do |
|---|---|
| A member that hides one of the base: `new`, or the same name without `override` (PCS0501) | Mark the base's member `virtual` and write `override`, or use another name |
| An override marked as another kind of method (PCS0501) | Use the same mark as the base |
| An abstract method called where no class the code runs for has a body for it (PCS0501) | Give it a body in a class under that one, or make it `virtual` with a body in the base |
| An overridden `[Command]`, or a command that calls a method a class under it overrides (PCS0501) | Send an event in the command, and hear it in a `virtual` `[On<T>]` method that each class overrides. See [Events](events.md) |
| A generic simulated class (PCS0500) | Write a class for each type, with the shared parts in a base class |
| `is` or `as` on the method's own object (PCS0534) | Write a virtual method that each class overrides |
{% endtab %}

{% tab title="Godot" %}
| What you wrote | What to do |
|---|---|
| `super` of a function that no script above has (PGD0081) | Remove the `super` call |
| A function that a command of the base reaches, written again in a script under it (PGD0080) | Emit a signal in the command, and handle it in a function that each script writes again. See [Events](events.md) |
{% endtab %}

{% tab title="Three.js" %}
| What you wrote | What to do |
|---|---|
| `this instanceof Coin` in a method that a class under it overrides (PTS0002) | Override the method instead |
| `spawn` of an abstract class (PTS0002) | Spawn a class under it |
| `instanceof` of a class the reference can never be (PTS0002) | Remove the test |
| An override marked as another kind of method (PTS0004) | Leave its mark out |
| An overridden `@command`, or a command that calls a method a class under it overrides (PTS0004) | Send an event in the command, and hear it in an `@on(...)` method that each class overrides. See [Events](events.md) |
| A field that a class above already declares (PTS0008) | Remove it, and use the one above |
| An event or an input class that derives from another (PTS0008) | Write it as a class of its own |
{% endtab %}

{% tab title="Unreal" %}
| What you wrote | What to do |
|---|---|
| A `virtual` `COMMAND` (PUE0002) | Have the command call a virtual method |
| A call to an override that changes its Actor and returns a value, to the right of `&&` or `\|\|`, in `?:`, or in a `while`'s condition (PUE0002) | Put the value in a local on the line before |
| `Super::M()` where no simulated base has an `M` (PUE0007) | Remove the call |
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
A base class in another assembly also gives an error (PCS0501). Keep both classes in one assembly.
{% endtab %}
{% endtabs %}

Commands have these rules because a command is the same for every class.

## Next

- [Simulated scripts](simulated-scripts.md): the rules every simulated class follows.
- [Events](events.md): what to use when you can't override a command.
- [Commands: changing the match from UI](commands.md): how commands work.
