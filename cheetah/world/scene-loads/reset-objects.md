---
description: Start a new round without a reload. Put some objects back where they were, and leave the rest alone.
---

# Reset a round without a reload

For a new round, you don't have to load the level again. Send an event to the objects that should start over, and let each one put itself back.

## Put an object back

This crate remembers where it started:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Restarted : IEvent { }

public class Crate : SimulatedIdentity
{
    public Vector3 home;

    [On<Events.EarlySpawned>]
    void Setup() => home = transform.position;

    [On<Restarted>]
    void Restart()
    {
        transform.position = home;
        entity.Snap();
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

@warning_ignore("unused_signal")
signal restarted

var home := Vector3.ZERO


#@on(early_spawned)
func _setup() -> void:
	home = position


#@on(restarted)
func _restart() -> void:
	position = home
	Simulated.snap(self)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Crate.cs" %}
```csharp
public struct Restarted : IEvent { }

public partial class Crate : SimulatedIdentity
{
    public Vector3 Home;

    [On<Events.EarlySpawned>]
    void Setup() => Home = Position;

    [On<Restarted>]
    void Restart()
    {
        Position = Home;
        Entity.Snap();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="crate.ts" %}
```ts
import { Events, MatchEvent, on, Simulated, Vec3 } from "@purrnet/cheetah";

export class Restarted extends MatchEvent {}

export class Crate extends Simulated {
    home = Vec3.zero;

    @on(Events.EarlySpawned) setup() {
        this.home = this.position;
    }

    @on(Restarted) restart() {
        this.position = this.home;
        this.snap();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Crate.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Crate.generated.h"

USTRUCT()
struct FRestarted : public FMatchEvent
{
	GENERATED_BODY()
};

UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FVector Home = FVector::ZeroVector;

	ON(EarlySpawned) void Setup() { Home = GetActorLocation(); }

	ON(Restarted) void Restart()
	{
		TeleportTo(Home, GetActorRotation());
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The snap makes the crate [teleport](../../simulated-code/spawning/teleporting.md). Without it, you would see it glide back.
{% endtab %}
{% tab title="Unreal" %}
`TeleportTo` shows the crate there right away. With `SetActorLocation`, you would see it glide back.
{% endtab %}
{% endtabs %}

## Start the round again

The object that runs the round sends the event to each crate:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Round : SimulatedIdentity
{
    [Command]
    public void Restart([Sender] PlayerID sender = default)
    {
        foreach (var crate in FindAll<Crate>())
            crate.Send(new Restarted());
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="round.gd" %}
```gdscript
class_name Round
extends SimulatedIdentity


#@command @sender
func restart(_sender: int) -> void:
	for crate: Crate in Simulated.find_all(Crate):
		crate.restarted.emit()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Round.cs" %}
```csharp
public partial class Round : SimulatedIdentity
{
    [Command]
    public void Restart([Sender] PlayerID sender = default)
    {
        foreach (var crate in FindAll<Crate>())
            crate.Send(new Restarted());
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="round.ts" %}
```ts
import { command, Simulated, type Sender } from "@purrnet/cheetah";
import { Crate, Restarted } from "./crate.js";

export class Round extends Simulated {
    @command restart(sender?: Sender) {
        for (const crate of Crate.findAll()) crate.send(Restarted);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Round.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Crate.h"
#include "Simulated.h"
#include "Round.generated.h"

UCLASS()
class ARound : public ASimulatedActor
{
	GENERATED_BODY()

public:
	COMMAND(WithSender) void Restart(FPlayerID Sender)
	{
		for (ACrate* Crate : Match::FindAll<ACrate>())
			Crate->Send(FRestarted{});
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Stop a physics body

If the crate has a `PurrRigidbody`, clear its speed too, and move the body instead of the transform:

```csharp
[On<Restarted>]
void Restart()
{
    rb.linearVelocity = Vector3.zero;
    rb.angularVelocity = Vector3.zero;
    rb.position = home;
    entity.Snap();
}
```
{% endtab %}
{% tab title="Unreal" %}
## Stop a physics body

If the crate has a **Purr Body** that simulates physics, clear its speed too:

```cpp
Body->SetPhysicsLinearVelocity(FVector::ZeroVector);
Body->SetPhysicsAngularVelocityInDegrees(FVector::ZeroVector);
```
{% endtab %}
{% endtabs %}

## Next

* [Load, restart and change levels](../scene-loads.md): reset everything with a reload.
* [Events](../../simulated-code/events.md): send an event to one object or to everyone.
* [Teleport](../../simulated-code/spawning/teleporting.md): move an object without a glide.
