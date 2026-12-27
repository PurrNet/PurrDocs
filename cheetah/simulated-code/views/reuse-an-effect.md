---
description: Give an effect a name, and start it from several places in your simulated code.
---

# Reuse an effect

A *view call* is a [View](../views.md#play-something-once) with a name. Write one when several places start the same effect, or when the effect is longer than a line.

{% tabs %}
{% tab title="Unity" %}
Mark the method `[ViewCall]`, then call it from simulated code:

```csharp
public partial class Knight : SimulatedIdentity
{
    public int hp = 10;
    public Knight rival;
    public Animator animator;
    public AudioSource cheer;

    [ViewCall]
    void PlayHit(int amount) => animator.SetTrigger(amount > 3 ? "Stagger" : "Hit");

    [ViewCall]
    public void Cheer(float loud) => cheer.PlayOneShot(cheer.clip, loud);

    [On<Damage>]
    void Hurt(Damage d)
    {
        hp -= d.amount;
        PlayHit(d.amount);
        // Plays on the other knight
        if (rival != null) rival.Cheer(0.5f);
    }
}
```

The class must be `partial`.
{% endtab %}
{% tab title="Godot" %}
Register the function with `Simulated.view_call(fn)`, then call it from simulated code:

{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

signal damaged(amount: int)

var hp := 10
var rival: Knight


func _ready() -> void:
	Simulated.view_call(_play_hit)
	Simulated.view_call(_cheer)
	Simulated.on(damaged, _hurt)


func _play_hit(amount: int) -> void:
	($AnimationPlayer as AnimationPlayer).play("stagger" if amount > 3 else "hit")


func _cheer() -> void:
	($Cheer as AudioStreamPlayer3D).play()


func _hurt(amount: int) -> void:
	hp -= amount
	_play_hit(amount)
	# Plays on the other knight
	if rival != null:
		rival._cheer()
```
{% endcode %}

The function is local, so its name starts with `_`. Give each parameter a type.
{% endtab %}
{% tab title="Godot C#" %}
Mark the method `[ViewCall]`, then call it from simulated code:

{% code title="Knight.cs" %}
```csharp
public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    public Knight Rival;
    [Export] public AnimationPlayer Animator;
    [Export] public AudioStreamPlayer3D CheerSound;

    [ViewCall]
    void PlayHit(int amount) => Animator.Play(amount > 3 ? "stagger" : "hit");

    [ViewCall]
    public void Cheer() => CheerSound.Play();

    [On<Damage>]
    void Hurt(Damage d)
    {
        Hp -= d.Amount;
        PlayHit(d.Amount);
        // Plays on the other knight
        if (Rival != null) Rival.Cheer();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Mark the method `@viewCall`, then call it from simulated code:

{% code title="knight.ts" %}
```ts
import { MatchEvent, on, Simulated, viewCall, type f32, type i32 } from "@purrnet/cheetah";
import { cheerSound, playAnimation } from "./ui.js";

export class Knight extends Simulated {
    hp: i32 = 10;
    rival: Knight | null = null;

    @viewCall playHit(amount: i32) {
        playAnimation(this, amount > 3 ? "stagger" : "hit");
    }

    @viewCall cheer(loud: f32) {
        cheerSound.volume = loud;
        cheerSound.play();
    }

    @on(Damage) hurt(d: Damage) {
        this.hp -= d.amount;
        this.playHit(d.amount);
        // Plays on the other knight
        if (this.rival !== null) this.rival.cheer(0.5);
    }
}
```
{% endcode %}

`ui.js` is your page's own code, and `Damage` is an [event](../events.md) of this game.
{% endtab %}
{% tab title="Unreal" %}
Mark the method `VIEW_CALL() UFUNCTION()`, then call it from simulated code:

{% code title="Knight.h" %}
```cpp
UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 10;
	UPROPERTY() TObjectPtr<AKnight> Rival;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UAudioComponent> HitSound;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UAudioComponent> CheerSound;

	ON(Damage) void Hurt(const FDamage& D);
	VIEW_CALL() UFUNCTION() void PlayHit(int32 Amount);
	VIEW_CALL() UFUNCTION() void Cheer(float Loud);
};
```
{% endcode %}

{% code title="Knight.cpp" %}
```cpp
void AKnight::Hurt(const FDamage& D)
{
	Hp -= D.Amount;
	PlayHit(D.Amount);
	// Plays on the other knight
	if (Rival) Rival->Cheer(0.5f);
}

void AKnight::PlayHit(int32 Amount)
{
	HitSound->SetVolumeMultiplier(Amount * 0.1f);
	HitSound->Play();
}

void AKnight::Cheer(float Loud)
{
	CheerSound->SetVolumeMultiplier(Loud);
	CheerSound->Play();
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

The method can use anything the engine has, but it can't change the match and it returns nothing.

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Wait for the server** with `[ViewCall, Verified]`.
* **No object needed?** Make it `static`, in a `static partial` class.
* **You can pass** numbers, bools, text, enums and vectors. For another simulated object, call the method on that object, as with `rival` above.
{% endtab %}
{% tab title="Godot" %}
* **Wait for the server** with `Simulated.view_call_verified(fn)`.
* **No node needed?** Make it a `static func`, and call it by its class: `Knight._flash(...)`.
* **You can pass** numbers, bools, text, enums, vectors and other simulated nodes. A default value must be a literal, such as `1` or `"hit"`.
{% endtab %}
{% tab title="Godot C#" %}
* **Wait for the server** with `[ViewCall, Verified]`.
* **No node needed?** Make it `static`, in a `static partial` class.
* **You can pass** numbers, bools, text, enums and vectors. For another simulated node, call the method on that node, as with `Rival` above.
{% endtab %}
{% tab title="Three.js" %}
* **Wait for the server** with `@viewCall({ verified: true })`.
* **No object needed?** Make it `static`, and call it by its class.
* **You can pass** numbers, bools, text, enums, vectors and other simulated objects. A default value must be a literal, such as `1` or `"hit"`.
{% endtab %}
{% tab title="Unreal" %}
* **Wait for the server** with `VIEW_CALL(Verified) UFUNCTION()`.
* **No Actor needed?** Make it `static`.
* **You can pass** numbers, `bool`, enums, `FString`, `FVector`, `FVector2D`, `FQuat`, `FRotator`, `FPlayerID` and pointers to simulated Actors. You can't pass a `USTRUCT`, a `TArray`, a `TSubclassOf` or a plain pointer.
* **An override** has no mark, or the same mark. It plays in place of the marked method.
* **To draw it in a Blueprint**, use `UFUNCTION(BlueprintImplementableEvent)`. C++ then needs no body. A simulated graph can call a C++ `VIEW_CALL() UFUNCTION(BlueprintCallable)`.
{% endtab %}
{% endtabs %}

* **Called from local code**, it is an ordinary call.

## Next

* [Effects and sounds](../effects.md): spawn explosions, muzzle flashes and sounds.
* [When a field changes](field-changes.md): start an effect when a value changes.
