---
description: Use interfaces for classes with no base in common, see the order overrides run in, and fix inheritance errors.
---

# More about inheritance

This page is for looking things up. Start with [Base classes and inheritance](../inheritance.md).

{% tabs %}
{% tab title="Unity / Godot C# / Unreal" %}
## Interfaces

Some classes do the same thing without having a base class in common. A crate and a knight can both take a hit, for example. Give them an interface:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
{% code title="IDamageable.cs" %}
```csharp
public interface IDamageable
{
    void TakeHit(int amount);
}
```
{% endcode %}

{% code title="Crate.cs" %}
```csharp
public class Crate : SimulatedIdentity, IDamageable
{
    public int planks = 3;

    public void TakeHit(int amount)
    {
        planks -= amount;
        if (planks <= 0) Destroy(gameObject);
    }
}
```
{% endcode %}

These spikes hurt anything that has the interface:

{% code title="Spikes.cs" %}
```csharp
public class Spikes : SimulatedIdentity
{
    [On<Events.Touched>]
    void OnTriggerEnter(Collider other)
    {
        if (other.TryGetComponent(out IDamageable hurt)) hurt.TakeHit(10);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="IDamageable.cs" %}
```csharp
public interface IDamageable
{
    void TakeHit(int amount);
}
```
{% endcode %}

{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedRigidBody3D, IDamageable
{
    public int Planks = 3;

    public void TakeHit(int amount)
    {
        Planks -= amount;
        if (Planks <= 0) QueueFree();
    }
}
```
{% endcode %}

These spikes hurt anything that has the interface:

{% code title="Spikes.cs" %}
```csharp
public partial class Spikes : SimulatedArea3D
{
    [On<Events.Touched>]
    void OnTouched(Events.Touched t)
    {
        if (t.Other is IDamageable hurt) hurt.TakeHit(10);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Damageable.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "Damageable.generated.h"

UINTERFACE()
class UDamageable : public UInterface
{
	GENERATED_BODY()
};

class IDamageable
{
	GENERATED_BODY()

public:
	virtual void TakeHit(int32 Amount) = 0;
};
```
{% endcode %}

{% code title="Crate.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Damageable.h"
#include "Simulated.h"
#include "Crate.generated.h"

UCLASS()
class ACrate : public ASimulatedActor, public IDamageable
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Planks = 3;

	virtual void TakeHit(int32 Amount) override
	{
		Planks -= Amount;
		if (Planks <= 0) Destroy();
	}
};
```
{% endcode %}

These spikes hurt anything that has the interface:

{% code title="Spikes.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Damageable.h"
#include "Simulated.h"
#include "Spikes.generated.h"

UCLASS()
class ASpikes : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ON(Touched) void Prick(const FTouched& Touch)
	{
		if (IDamageable* Hurt = Cast<IDamageable>(Touch.Other)) Hurt->TakeHit(10);
	}
};
```
{% endcode %}

* Keep one in a property as `UPROPERTY() TScriptInterface<IDamageable>`.
* A `USimulatedComponent` can have the interface for its Actor. Find it with `Actor->FindComponentByInterface<IDamageable>()`.
* A **Blueprint Interface** works in simulated graphs, with its **Message** nodes. To let a Blueprint implement a C++ interface, make the function a `BlueprintNativeEvent` or a `BlueprintImplementableEvent`, and call it with `IDamageable::Execute_Mend(Actor, 3)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
A field, a list and a parameter can hold an interface too.
{% endtab %}
{% endtabs %}

## The order overrides run in

An override runs where the base's method would run. A method that runs before or after the base's also runs before or after every override. To change the order of one override, set [an order](../simulated-scripts/execution-order.md) on it.

## What a call costs

The build knows which version runs, so a call costs the same as an ordinary one. Only a call through a reference of the base's type tests the object's class first.

## If you get an error

These give an error when you build, at the line:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| What you wrote | What to do |
|---|---|
| A member with the same name as one in the base, with `new` or without `override` (PCS0501) | Make the base's member `virtual` and write `override`, or choose another name |
| An override with another mark than the base (PCS0501) | Use the same mark |
| An overridden `[Command]` (PCS0501) | Call a `virtual` method in the command, and override that |
| An abstract method that no class gives a body (PCS0501) | Give it a body in a class under it, or make it `virtual` with a body in the base |
| A generic simulated class (PCS0500) | Write a class for each type, and put what they share in a base class |
| `is` or `as` on `this` (PCS0534) | Write a virtual method that each class overrides |
{% endtab %}
{% tab title="Godot" %}
| What you wrote | What to do |
|---|---|
| `super` in a function that no script above has (PGD0081) | Remove the `super` call |
{% endtab %}
{% tab title="Three.js" %}
| What you wrote | What to do |
|---|---|
| `this instanceof Coin` in a method that a class under it overrides (PTS0002) | Override the method instead |
| `spawn` of an abstract class (PTS0002) | Spawn a class under it |
| An override with another mark than the base (PTS0004) | Remove the mark |
| An overridden `@command` (PTS0004) | Call an ordinary method in the command, and override that |
| A field that the base already has (PTS0008) | Remove it, and use the base's |
| An event or an input class that derives from another (PTS0008) | Write the whole class out |
{% endtab %}
{% tab title="Unreal" %}
| What you wrote | What to do |
|---|---|
| A `virtual` `COMMAND` | Call a virtual method in the command, and override that |
| An override with another mark than the base, such as an `ON` for a `SIMULATE` | Remove the mark |
| `Super::Method()` where no simulated class above has it (PUE0007) | Remove the call |
{% endtab %}
{% endtabs %}
