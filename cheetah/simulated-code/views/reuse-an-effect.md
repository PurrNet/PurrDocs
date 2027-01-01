---
description: Put an effect in a method, and play it from several places in your simulated code.
---

# Reuse an effect

Does the same effect play in several places of your code? Put it in a method, and mark the method. Then call it like any other.

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hit : IEvent
{
    public int damage;
}

public partial class Knight : SimulatedIdentity
{
    public int hp = 10;
    public Knight rival;
    public Animator animator;
    public AudioSource cheer;

    [ViewCall]
    void PlayHit(int damage) =>
        animator.SetTrigger(damage > 3 ? "Stagger" : "Hit");

    [ViewCall]
    public void Cheer(float volume) => cheer.PlayOneShot(cheer.clip, volume);

    [On<Hit>]
    void Hurt(Hit hit)
    {
        hp -= hit.damage;
        PlayHit(hit.damage);
        if (rival != null) rival.Cheer(0.5f);   // plays on the other knight
    }
}
```

The class must be `partial`.
{% endtab %}
{% tab title="Godot" %}
{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

signal hit(damage: int)

var hp := 10
var rival: Knight


#@view_call
func _play_hit(damage: int) -> void:
	var player := $AnimationPlayer as AnimationPlayer
	player.play("stagger" if damage > 3 else "hit")


#@view_call
func _cheer() -> void:
	($Cheer as AudioStreamPlayer3D).play()


#@on(hit)
func _hurt(damage: int) -> void:
	hp -= damage
	_play_hit(damage)
	if rival != null:
		rival._cheer()    # plays on the other knight
```
{% endcode %}

The function's name starts with `_`, and each parameter has a type.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Knight.cs" %}
```csharp
public struct Hit : IEvent
{
    public int Damage;
}

public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    public Knight Rival;
    [Export] public AnimationPlayer Animator;
    [Export] public AudioStreamPlayer3D CheerSound;

    [ViewCall]
    void PlayHit(int damage) => Animator.Play(damage > 3 ? "stagger" : "hit");

    [ViewCall]
    public void Cheer() => CheerSound.Play();

    [On<Hit>]
    void Hurt(Hit hit)
    {
        Hp -= hit.Damage;
        PlayHit(hit.Damage);
        if (Rival != null) Rival.Cheer();   // plays on the other knight
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="knight.ts" %}
```ts
import { MatchEvent, on, Simulated, viewCall } from "@purrnet/cheetah";
import type { f32, i32 } from "@purrnet/cheetah";
import { cheerSound, playAnimation } from "./ui.js";

export class Hit extends MatchEvent {
    damage: i32 = 1;
}

export class Knight extends Simulated {
    hp: i32 = 10;
    rival: Knight | null = null;

    @viewCall playHit(damage: i32) {
        playAnimation(this, damage > 3 ? "stagger" : "hit");
    }

    @viewCall cheer(volume: f32) {
        cheerSound.volume = volume;
        cheerSound.play();
    }

    @on(Hit) hurt(hit: Hit) {
        this.hp -= hit.damage;
        this.playHit(hit.damage);
        if (this.rival !== null) this.rival.cheer(0.5);   // plays on the other knight
    }
}
```
{% endcode %}

`ui.js` is your page's own code.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Knight.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/AudioComponent.h"
#include "Simulated.h"
#include "Knight.generated.h"

USTRUCT()
struct FStruck : public FMatchEvent
{
	GENERATED_BODY()

	UPROPERTY() int32 Damage = 1;
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 10;
	UPROPERTY() TObjectPtr<AKnight> Rival;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UAudioComponent> HitSound;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UAudioComponent> CheerSound;

	VIEW_CALL() UFUNCTION() void PlayHit(int32 Damage)
	{
		HitSound->SetVolumeMultiplier(Damage * 0.1f);
		HitSound->Play();
	}

	VIEW_CALL() UFUNCTION() void Cheer() { CheerSound->Play(); }

	ON(Struck) void Hurt(const FStruck& Struck)
	{
		Hp -= Struck.Damage;
		PlayHit(Struck.Damage);
		if (Rival) Rival->Cheer();   // plays on the other knight
	}
};
```
{% endcode %}

In a Blueprint, use a Custom Event with a **Match View Call** node right after it.
{% endtab %}
{% endtabs %}

The method can use anything your engine has, but it can't change the match. It can't return a value.

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **To wait until the server confirms it,** write `[ViewCall, Verified]`.
* **You can pass** numbers, bools, text, enums and vectors. For something about another object, call the method on that object, like `rival.Cheer(0.5f)`.
* **If it doesn't belong to an object,** make the method `static`, in a `static partial` class.
{% endtab %}
{% tab title="Godot" %}
* **To wait until the server confirms it,** write `#@view_call @verified`.
* **You can pass** numbers, bools, text, enums, vectors and other simulated nodes. A default value must be written out, such as `1` or `"hit"`.
* **If it doesn't belong to a node,** make it a `static func`, and call it as `Knight._flash()`.
{% endtab %}
{% tab title="Godot C#" %}
* **To wait until the server confirms it,** write `[ViewCall, Verified]`.
* **You can pass** numbers, bools, text, enums and vectors. For something about another node, call the method on that node, like `Rival.Cheer()`.
* **If it doesn't belong to a node,** make the method `static`, in a `static partial` class.
{% endtab %}
{% tab title="Three.js" %}
* **To wait until the server confirms it,** write `@viewCall({ verified: true })`.
* **You can pass** numbers, bools, text, enums, vectors and other simulated objects. A default value must be written out, such as `1` or `"hit"`.
* **If it doesn't belong to an object,** make it `static`.
{% endtab %}
{% tab title="Unreal" %}
* **To wait until the server confirms it,** write `VIEW_CALL(Verified) UFUNCTION()`.
* **You can pass** numbers, `bool`, enums, `FString`, vectors, rotations, colors, an `FPlayerID`, pointers to simulated Actors, and a `USTRUCT` of those.
* **To play it in a Blueprint,** declare it as `VIEW_CALL() UFUNCTION(BlueprintImplementableEvent)`, without a body.
* **If it doesn't belong to an Actor,** make it `static`.
{% endtab %}
{% endtabs %}

## Next

* [Effects and sounds](../effects.md): spawn explosions, muzzle flashes and sounds.
* [When a field changes](field-changes.md): play an effect when a value changes.
