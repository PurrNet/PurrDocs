---
description: Run one method on every object with the right scripts, and simulate thousands of bullets without an object for each.
---

# Many objects

One simulated method can work on several scripts of the same object. The match can also hold thousands of bullets or units without an object for each.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/WeHGlfnyqTU" when="available" %}
{% endtab %}
{% endtabs %}

## Code over many objects

{% tabs %}
{% tab title="Unity" %}
A guard's stun time is in another script on the same GameObject. Take both classes in a static `[Simulate]` method:

{% code title="Guard.cs" %}
```csharp
public class Guard : SimulatedIdentity
{
    [Simulate]
    static void Recover(Guard guard, Stunnable stun)
    {
        float left = stun.secondsLeft - Match.deltaTime;
        stun.secondsLeft = Mathf.Max(0, left);
    }
}
```
{% endcode %}

{% code title="Stunnable.cs" %}
```csharp
public class Stunnable : SimulatedIdentity
{
    public float secondsLeft;
}
```
{% endcode %}

It runs every tick, once for each GameObject that has both.
{% endtab %}
{% tab title="Godot" %}
A guard's stun time is in a child node. A `SimulatedSystem` is a script with no node, and its function takes both classes:

{% code title="stun_system.gd" %}
```gdscript
class_name StunSystem
extends SimulatedSystem


#@simulate
static func recover(guard: Guard, stun: Stunnable, delta: float) -> void:
	stun.seconds_left = maxf(0.0, stun.seconds_left - delta)
```
{% endcode %}

The child node extends `SimulatedComponent`, which adds data to the node above it:

{% code title="stunnable.gd" %}
```gdscript
class_name Stunnable
extends SimulatedComponent

var seconds_left := 0.0
```
{% endcode %}

It runs every tick, once for each guard that has a `Stunnable`.
{% endtab %}
{% tab title="Godot C#" %}
A guard's stun time is in a child node. Take both classes in a static `[Simulate]` method:

{% code title="Guard.cs" %}
```csharp
public partial class Guard : SimulatedIdentity
{
    [Simulate]
    static void Recover(Guard guard, Stunnable stun)
    {
        float left = stun.SecondsLeft - Match.DeltaTime;
        stun.SecondsLeft = Mathf.Max(left, 0f);
    }
}
```
{% endcode %}

The child node extends `SimulatedComponent`, which adds data to the node above it:

{% code title="Stunnable.cs" %}
```csharp
public partial class Stunnable : SimulatedComponent
{
    public float SecondsLeft;
}
```
{% endcode %}

It runs every tick, once for each guard that has a `Stunnable`.
{% endtab %}
{% tab title="Three.js" %}
An object can have several classes, which `defineEntity` puts together. Take the ones you need in a static `@simulate` method:

{% code title="guard.ts" %}
```ts
import {
    defineEntity, Match, simulate, Simulated,
} from "@purrnet/cheetah";

export class Stunnable extends Simulated {
    secondsLeft = 0;
}

export class Guard extends Simulated {
    @simulate static recover(guard: Guard, stun: Stunnable) {
        const left = stun.secondsLeft - Match.deltaTime;
        stun.secondsLeft = Math.max(0, left);
    }
}

export const StunnedGuard = defineEntity({
    guard: Guard,
    stun: Stunnable,
});
```
{% endcode %}

It runs every tick, once for each object that has both. `StunnedGuard.spawn()` creates one.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, code that several Actors share is a component. It has its own fields and its own simulated methods, which run for each Actor that has it:

{% code title="Guard.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Guard.generated.h"

UCLASS(meta = (BlueprintSpawnableComponent))
class UStunnable : public USimulatedComponent
{
	GENERATED_BODY()

public:
	UPROPERTY() float SecondsLeft = 0;

	SIMULATE() void Recover()
	{
		const float Left = SecondsLeft - Match::DeltaTime();
		SecondsLeft = FMath::Max(0.f, Left);
	}
};

UCLASS()
class AGuard : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UStunnable> Stun;

	AGuard()
	{
		Stun = CreateDefaultSubobject<UStunnable>(TEXT("Stun"));
	}
};
```
{% endcode %}

In a Blueprint, use **Simulated Component** as the parent class, and add it to an Actor with **Add**.

| To reach | Write |
|---|---|
| A component of this Actor | `Stun->SecondsLeft = 3` |
| A component of another Actor | `Foe->Stun->SecondsLeft = 3` |
| The Actor, from its component | `GetOwner<AGuard>()` |
| Another component of the same Actor | `GetOwner()->FindComponentByClass<UPack>()` |
| Every such component in the match | `Match::FindAll<UStunnable>()` |

An Actor can have one component of each class. Its components stay the same for the whole match, so you can't add or remove one in simulated code.
{% endtab %}
{% endtabs %}

## Simulate thousands of bullets

{% tabs %}
{% tab title="Unity" %}
A bullet doesn't need a GameObject. Put its fields in a struct marked `IComponent`, and spawn that:

```csharp
public struct Bullet : IComponent
{
    public Vector3 position;
    public Vector3 velocity;
    public float secondsLeft;
}

public class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet
    {
        position = transform.localPosition,
        velocity = transform.forward * 20,
        secondsLeft = 3,
    });

    // Runs for each bullet
    [Simulate]
    static void Fly(Entity entity, ref Bullet bullet)
    {
        bullet.position += bullet.velocity * Match.deltaTime;
        bullet.secondsLeft -= Match.deltaTime;
        if (bullet.secondsLeft <= 0) entity.Destroy();
    }
}
```

Nothing shows them yet. [Draw them all together](many-objects/draw.md) from one script.
{% endtab %}
{% tab title="Godot" %}
In GDScript, each simulated object has a node. Leave the mesh out of it, and [draw them all together](many-objects/draw.md).
{% endtab %}
{% tab title="Godot C#" %}
A bullet doesn't need a node. Put its fields in a struct marked `IComponent`, and spawn that:

```csharp
public struct Bullet : IComponent
{
    public Vector3 Position;
    public Vector3 Velocity;
    public float SecondsLeft;
}

public partial class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet
    {
        Position = Position,
        Velocity = -Basis.Z * 20f,
        SecondsLeft = 3,
    });

    // Runs for each bullet
    [Simulate]
    static void Fly(Entity entity, ref Bullet bullet)
    {
        bullet.Position += bullet.Velocity * Match.DeltaTime;
        bullet.SecondsLeft -= Match.DeltaTime;
        if (bullet.SecondsLeft <= 0) entity.Destroy();
    }
}
```

Nothing shows them yet. [Draw them all together](many-objects/draw.md) from one script. You can also [make the whole game this way](../godot-csharp/all-data.md).
{% endtab %}
{% tab title="Three.js" %}
A simulated object has no model until you give it one, so write the bullet as any other class. Then [draw them all together](many-objects/draw.md).
{% endtab %}
{% tab title="Unreal" %}
Each simulated object in Unreal is an Actor. Leave the mesh out of it, and [draw them all together](many-objects/draw.md).
{% endtab %}
{% endtabs %}

## Next

* [Draw thousands of objects](many-objects/draw.md): one script for all of them.
* [Show many objects with one view](views/one-view-for-many.md): a minimap or name tags.
* [Long work on another thread](workers.md): move slow work out of the frame.
