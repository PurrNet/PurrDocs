---
description: Run code when two 3D objects start or stop touching, to pick up a coin, take damage or play a sound.
---

# Collisions and triggers

Run code when two objects start or stop touching: pick up a coin, take damage, play a sound.

## React to a hit

{% tabs %}
{% tab title="Unity" %}
Use Unity's messages, with a mark above them. This player picks up coins, and loses health when something hits it hard:

```csharp
public class Collector : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched>]
    void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Coin")) return;
        coins += 1;
        Destroy(other.gameObject);
    }

    [On<Events.Touched>]
    void OnCollisionEnter(Collision collision)
    {
        if (collision.relativeVelocity.magnitude > 8)
            health -= 10;
    }
}
```

| It runs when | Message | Mark |
|---|---|---|
| A touch starts | `OnCollisionEnter`, `OnTriggerEnter` | `[On<Events.Touched>]` |
| A touch goes on | `OnCollisionStay`, `OnTriggerStay` | `[On<Events.Touched>]` |
| A touch ends | `OnCollisionExit`, `OnTriggerExit` | `[On<Events.Parted>]` |

**Don't forget the mark.** Without it, the message never runs for objects of the match.
{% endtab %}
{% tab title="Godot" %}
Attach this script to an `Area3D`. When a `Crate` enters it, the coin disappears:

{% code title="coin.gd" %}
```gdscript
class_name Coin
extends SimulatedArea3D

var taken := false


#@on(body_entered)
func _entered(body: Node3D) -> void:
	if body is Crate and not taken:
		taken = true
		queue_free()
```
{% endcode %}

`Crate` is the class from the [overview](README.md#make-it-jump). For the end of a touch, use `#@on(body_exited)`. Rigid bodies and areas have both signals.
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to an `Area3D`. When a `Crate` enters it, the coin disappears:

{% code title="Coin.cs" %}
```csharp
public partial class Coin : SimulatedArea3D
{
    public bool Taken;

    [On<Events.Touched>]
    void OnTouched(Events.Touched t)
    {
        if (Taken || t.Other is not Crate) return;
        Taken = true;
        QueueFree();
    }
}
```
{% endcode %}

`Crate` is the class from the [overview](README.md#make-it-jump). Rigid bodies and areas get these events:

| It runs when | Mark | What it has |
|---|---|---|
| A touch starts | `[On<Events.Touched>]` | `Other`, and `Trigger`, which is true for an area |
| A touch ends | `[On<Events.Parted>]` | `Other`, `Trigger` |
| Two bodies meet faster than 1 meter per second | `[On<Events.Hit>]` | `Other`, `Point`, `Normal`, `Speed` |
{% endtab %}
{% tab title="Three.js" %}
This player counts the triggers it enters, and loses health when something hits it hard:

```ts
import { on, Physics3D, Simulated, type i32 } from "@purrnet/cheetah";

export class Collector extends Simulated {
    coins: i32 = 0;
    health: i32 = 100;

    @on(Physics3D.Touched) touched(e: Physics3D.Touched) {
        if (e.trigger) this.coins += 1;
    }

    @on(Physics3D.Hit) hit(e: Physics3D.Hit) {
        if (e.speed > 8) this.health -= 10;
    }
}
```

| It runs when | Event | What it has |
|---|---|---|
| A touch starts | `Physics3D.Touched` | `other`, `part`, `otherPart`, `trigger` |
| A touch ends | `Physics3D.Parted` | `other`, `part`, `otherPart`, `trigger` |
| Two bodies meet faster than 1 meter per second | `Physics3D.Hit` | `other`, `point`, `normal`, `speed` |

`other` is the entity it touched. `part` and `otherPart` are the colliders.
{% endtab %}
{% tab title="Unreal" %}
This player picks up coins, and loses health when something hits it hard:

{% code title="Collector.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Collector.generated.h"

UCLASS()
class ACoin : public ASimulatedActor
{
	GENERATED_BODY()
};

UCLASS()
class ACollector : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Coins = 0;
	UPROPERTY() int32 Health = 100;

	ON(Touched) void Collect(const FTouched& Touch)
	{
		ACoin* Coin = Cast<ACoin>(Touch.Other);
		if (!Coin) return;
		Coins += 1;
		Coin->Destroy();
	}

	ON(Hit) void Bump(const FHit& Hit)
	{
		if (Hit.Speed > 800) Health -= 10;
	}
};
```
{% endcode %}

| It runs when | Event | What it has |
|---|---|---|
| A touch starts | `ON(Touched)`, `FTouched` | `Other`, `bSensor` |
| A touch ends | `ON(Parted)`, `FParted` | `Other`, `bSensor` |
| Two bodies meet faster than 1 meter per second | `ON(Hit)`, `FHit` | `Other`, `ImpactPoint`, `ImpactNormal`, `Speed` in centimeters a second |

`Other` is `nullptr` for scenery. `bSensor` is true when one of the two only overlaps. In a Blueprint, use **On Touched (Simulated)**, **On Parted (Simulated)** and **On Hit (Simulated)**.
{% endtab %}
{% endtabs %}

## Play a sound

{% tabs %}
{% tab title="Unity" %}
Take the event itself, and add `Local` to the mark. The method then runs only on this machine, and can't change the match:

```csharp
public class Bell : SimulatedIdentity
{
    public AudioSource clang;

    [On<Events.Touched>, Local]
    void Ring(Events.Touched touch) => clang.Play();
}
```

A local method can only read its own object. For a sound that depends on how hard the hit was, keep the speed in a field in the simulated message, and use it in a [view](../../simulated-code/views.md).
{% endtab %}
{% tab title="Godot" %}
Add `@local` to the mark. The function then runs only on this machine, and can't change the match:

{% code title="bell.gd" %}
```gdscript
class_name Bell
extends SimulatedRigidBody3D

@onready var _clang: AudioStreamPlayer3D = $Clang


#@on(body_entered) @local
func _ring(_body: Node3D) -> void:
	_clang.play()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Add `Local` to the mark. The method then runs only on this machine, and can't change the match:

{% code title="Bell.cs" %}
```csharp
public partial class Bell : SimulatedRigidBody3D
{
    [Export] public AudioStreamPlayer3D Clang;

    [On<Events.Touched>, Local]
    void Ring(Events.Touched t) => Clang.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Add `@local` to the mark. The method then runs only on this machine, and can't change the match:

```ts
import { local, on, Physics3D, Simulated } from "@purrnet/cheetah";

export class Bell extends Simulated {
    @on(Physics3D.Touched) @local ring(e: Physics3D.Touched) {
        new Audio("/clang.mp3").play();
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
Add `Local` to the mark, and make the method a `UFUNCTION()`. It then runs only on this machine, and can't change the match:

{% code title="Bell.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Kismet/GameplayStatics.h"
#include "Bell.generated.h"

UCLASS()
class ABell : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Clang;

	ON(Touched, Local) UFUNCTION() void Ring(const FTouched& Touch)
	{
		UGameplayStatics::PlaySoundAtLocation(this, Clang, GetActorLocation());
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Good to know

* **Two triggers never touch each other.** One of the two has to be solid.
{% tabs %}
{% tab title="Unity" %}
* **Both objects get the message,** once for each pair of colliders. A body with two colliders that lands on the floor gets `OnCollisionEnter` twice.
* **A script on a child object** only gets the messages of a trigger on that child, as in Unity. For a solid collider, put the script on the object with the `PurrRigidbody`.
* **To get the other body,** write `collision.gameObject.GetComponent<PurrRigidbody>()`. It is `null` for the floor.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **A character that walks into a wall sends no touch.** Use `is_on_wall()` after its move, or put an area in front of the wall.
* **An area only finds bodies on the layers of its own mask.** Its **Monitorable** isn't used.
* **An `Area3D` without a script** is part of the match only if an exported field of a simulated script points to it.
* **A body that is freed inside an area still leaves it.** The other body is then `null`, so check for that first.
{% endtab %}
{% tab title="Three.js" %}
* **A trigger** is a collider with `trigger: true`. Bodies pass through it.
* **To react for every crate in one place,** make the method `static` and add a part as a parameter: `static hit(e: Physics3D.Touched, crate: CrateState)`.
{% endtab %}
{% tab title="Unreal" %}
* **A component that blocks some things and overlaps others** needs **Generate Overlap Events** on to notice what it overlaps.
* **Unreal's own Begin Overlap and Event Hit** run on one machine only. Use the events above to change the match.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot" %}
* [More about 3D collisions](touches/details.md): measure a crash, and get every touch in one method.
{% endtab %}
{% endtabs %}
* [Raycasts and queries](queries.md): check whether a body is touching the ground right now.
* [Layers](layers.md): choose what can touch at all.
* [Show the match on screen](../../simulated-code/views.md): sounds, sparks and score.
