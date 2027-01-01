---
description: Update a health bar, play an animation or a sound, and keep values that only this screen needs.
---

# Showing the match on screen

Sounds, animations and UI aren't part of the match. Each machine shows them on its own screen. You write them in the same class as your simulated code, and mark them so that Cheetah knows.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/_2bLbMv1KGA" when="available" %}
{% endtab %}
{% endtabs %}

## Update the UI every frame

This knight shows its health on a bar above its head:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Knight : SimulatedIdentity
{
    public int hp = 10;
    public Slider healthBar;

    [View]
    void ShowHealth() => healthBar.value = hp;
}
```

`[View]` runs the method every frame, on this screen only.
{% endtab %}
{% tab title="Godot" %}
{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

var hp := 10


func _process(_delta: float) -> void:
	($HealthBar as ProgressBar).value = hp
```
{% endcode %}

Godot's own `_process` runs every frame, on this screen only.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Knight.cs" %}
```csharp
public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    [Export] public ProgressBar HealthBar;

    [View]
    void ShowHealth() => HealthBar.Value = Hp;
}
```
{% endcode %}

`[View]` runs the method every frame, on this screen only. Godot's own `_Process` works too.
{% endtab %}
{% tab title="Three.js" %}
{% code title="knight.ts" %}
```ts
import { Simulated, view, type i32 } from "@purrnet/cheetah";
import { healthBar } from "./ui.js";

export class Knight extends Simulated {
    hp: i32 = 10;

    @view showHealth() {
        healthBar.value = this.hp;
    }
}
```
{% endcode %}

`@view` runs the method every frame, on this screen only. `healthBar` is a `<progress>` element of your page. To change the object's Three.js model, take it as a parameter: `showHealth(model: Object3D)`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Knight.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/TextRenderComponent.h"
#include "Simulated.h"
#include "Knight.generated.h"

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 10;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UTextRenderComponent> Label;

	AKnight()
	{
		Label = CreateDefaultSubobject<UTextRenderComponent>(TEXT("Label"));
		Label->SetupAttachment(RootComponent);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		Label->SetText(FText::AsNumber(Hp));
	}
};
```
{% endcode %}

Unreal's own `Tick` runs every frame, on this screen only. A simulated Actor ticks already, so you don't turn it on. In a Blueprint, use **Event Tick**.
{% endtab %}
{% endtabs %}

Use this for anything that stays on screen. A player who joins late sees the right health too, because the bar always shows the current value.

## Play something once

Now the knight also plays an animation when it gets hit, and opens a death screen when it dies. The hit is an [event](events.md):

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
    public Animator animator;
    public GameObject deathScreen;

    [On<Hit>]
    void Hurt(Hit hit)
    {
        hp -= hit.damage;
        View(() => animator.SetTrigger("Hit"));
        if (hp <= 0)
            View(verified: true, () => deathScreen.SetActive(true));
    }
}
```

* `View(() => ...)` plays it once on each screen, instantly.
* `View(verified: true, () => ...)` waits until the server confirms it.

A class that uses `View(...)` must be `partial`.
{% endtab %}
{% tab title="Godot" %}
{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

signal hit(damage: int)

var hp := 10


#@on(hit)
func _hurt(damage: int) -> void:
	hp -= damage
	Simulated.view(func(): ($AnimationPlayer as AnimationPlayer).play("hit"))
	if hp <= 0:
		Simulated.view_verified(func(): ($DeathScreen as Control).show())
```
{% endcode %}

* `Simulated.view(...)` plays it once on each screen, instantly.
* `Simulated.view_verified(...)` waits until the server confirms it.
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
    [Export] public AnimationPlayer Animator;
    [Export] public Control DeathScreen;

    [On<Hit>]
    void Hurt(Hit hit)
    {
        Hp -= hit.Damage;
        View(() => Animator.Play("hit"));
        if (Hp <= 0)
            View(verified: true, () => DeathScreen.Show());
    }
}
```
{% endcode %}

* `View(() => ...)` plays it once on each screen, instantly.
* `View(verified: true, () => ...)` waits until the server confirms it.
{% endtab %}
{% tab title="Three.js" %}
{% code title="knight.ts" %}
```ts
import { MatchEvent, on, Simulated, View, type i32 } from "@purrnet/cheetah";
import { deathScreen, playHit } from "./ui.js";

export class Hit extends MatchEvent {
    damage: i32 = 1;
}

export class Knight extends Simulated {
    hp: i32 = 10;

    @on(Hit) hurt(hit: Hit) {
        this.hp -= hit.damage;
        View(() => playHit(this));
        if (this.hp <= 0) View({ verified: true }, () => deathScreen.open());
    }
}
```
{% endcode %}

* `View(() => ...)` plays it once on each screen, instantly.
* `View({ verified: true }, () => ...)` waits until the server confirms it.

`playHit` and `deathScreen` are your page's own code.
{% endtab %}
{% tab title="Unreal" %}
Add this to `AKnight`:

```cpp
UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> HitSound;
UPROPERTY() TObjectPtr<UUserWidget> DeathScreen;

ON(Struck) void Hurt(const FStruck& Struck)
{
	Hp -= Struck.Damage;
	PlayHit();
	if (Hp <= 0) ShowDeath();
}

VIEW_CALL() UFUNCTION() void PlayHit()
{
	UGameplayStatics::PlaySoundAtLocation(this, HitSound, GetActorLocation());
}

VIEW_CALL(Verified) UFUNCTION() void ShowDeath() { DeathScreen->AddToViewport(); }
```

* `VIEW_CALL()` plays it once on each screen, instantly.
* `VIEW_CALL(Verified)` waits until the server confirms it.

In a Blueprint, use a Custom Event with a **Match View Call** node right after it.
{% endtab %}
{% endtabs %}

To play it instantly, your machine guesses what happens, and now and then it guesses wrong. That's fine for a hit animation. For something you can't take back, such as a death screen, wait for the server.

You can also react to the event in a method of its own. See [Play a sound or an effect](events.md#play-a-sound-or-an-effect).

## Keep a value for this screen only

Some values are only for show, such as the time when a red flash ends. Keep them out of the match with a local field.

{% tabs %}
{% tab title="Unity" %}
Add this to `Knight`:

```csharp
public GameObject redFlash;
[Local] float flashUntil;

[On<Hit>, Local]
void StartFlash() => flashUntil = Time.time + 0.2f;

[View]
void ShowFlash() => redFlash.SetActive(Time.time < flashUntil);
```
{% endtab %}
{% tab title="Godot" %}
A field whose name starts with `_` is local. Add this to `knight.gd`:

```gdscript
var _flash_until := 0


#@on(hit) @local
func _start_flash(_damage: int) -> void:
	_flash_until = Time.get_ticks_msec() + 200


func _process(_delta: float) -> void:
	($RedFlash as Control).visible = Time.get_ticks_msec() < _flash_until
```
{% endtab %}
{% tab title="Godot C#" %}
Add this to `Knight`:

```csharp
[Export] public Control RedFlash;
[Local] ulong flashUntil;

[On<Hit>, Local]
void StartFlash() => flashUntil = Godot.Time.GetTicksMsec() + 200;

[View]
void ShowFlash() => RedFlash.Visible = Godot.Time.GetTicksMsec() < flashUntil;
```
{% endtab %}
{% tab title="Three.js" %}
Add this to `Knight`. `redFlash` is an element of your page:

```ts
@local flashUntil = 0;

@on(Hit) @local startFlash() {
    this.flashUntil = performance.now() + 200;
}

@view showFlash() {
    redFlash.hidden = performance.now() >= this.flashUntil;
}
```
{% endtab %}
{% tab title="Unreal" %}
A field without `UPROPERTY` is local. Add this to `AKnight`:

```cpp
double FlashUntil = 0;

ON(Struck, Local) UFUNCTION() void StartFlash() { FlashUntil = GetWorld()->GetTimeSeconds() + 0.2; }
```

Then read it in `Tick`:

```cpp
const bool bFlash = GetWorld()->GetTimeSeconds() < FlashUntil;
Label->SetTextRenderColor(bFlash ? FColor::Red : FColor::White);
```

In a Blueprint, tick **Transient** in the variable's Details.
{% endtab %}
{% endtabs %}

## Good to know

* **Code that shows things can't change the match.** To change the match from UI, send a [command](commands.md).
* **Movement looks smooth without extra code.** Cheetah fills in the frames between two ticks. For a model that you place yourself, see [Smooth a model you place yourself](views/smoothing.md).
* **Wait for the server before you count something,** such as hits for an achievement. A wrong guess would count too.

{% tabs %}
{% tab title="Unity" %}
* **If you get PCS0548,** simulated code uses an animator, a sound or your UI. Put the line in `View(() => ...)`, or let your IDE's quick fix do it.
* **If you get PCS0543,** the code in a `View(...)` changes the match. Move that part to the line before.
* **A `[Local]` list can become `null`** when its GameObject is used again. See [Reused GameObjects](../unity/reused-gameobjects.md).
{% endtab %}
{% tab title="Godot" %}
* **If you get an error on an `AnimationPlayer`, a sound or a control,** simulated code uses it. Put the line in `Simulated.view(func(): ...)`.
{% endtab %}
{% tab title="Godot C#" %}
* **If you get PCS0548,** simulated code uses an animation player, a sound or a control. Put the line in `View(() => ...)`.
* **If you get PCS0543,** the code in a `View(...)` changes the match. Move that part to the line before.
{% endtab %}
{% tab title="Three.js" %}
* **If you get PTS0003,** simulated code uses a sound, a model or the page. Put the line in `View(() => ...)`.
{% endtab %}
{% tab title="Unreal" %}
* **If you get PUE0002,** simulated code calls something that only Unreal has. Put it in a `VIEW_CALL()` method.
* **If you get PUE0006,** simulated code reads a local field, or local code changes the match.
* **A `UPROPERTY` that the match can't hold is local too,** such as a mesh or a sound.
{% endtab %}
{% endtabs %}

## Next

* [Effects and sounds](effects.md): spawn explosions, muzzle flashes and sounds.
* [When a field changes](views/field-changes.md): run code when a value changes.
* [Reuse an effect](views/reuse-an-effect.md): play the same effect from several places.
* [Show many objects with one view](views/one-view-for-many.md): one method for all of them.
