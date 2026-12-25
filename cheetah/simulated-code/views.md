---
description: Play a sound, start an animation or update the UI from a simulated object.
---

# Showing the match on screen

Play a sound, start an animation or update the UI from a simulated object. All of this is *local*: each machine shows it for its own player, and the match doesn't store it.

You write it in the same class as your simulated code, but in its own places.

## Play a sound, an animation or update the UI

This knight loses health when it takes damage. It plays a hit animation and a sound, and shows a game-over panel.

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Damage : IEvent
{
    public int amount;
}

public partial class Knight : SimulatedIdentity
{
    public int hp = 10;
    public Animator animator;
    public AudioSource hitSound;
    public GameObject gameOverPanel;
    public DeathScreen deathScreen;                              // a plain script of yours

    [On<Damage>] void Hurt(Damage d)                             // the match
    {
        hp -= d.amount;
        View(() => animator.SetTrigger("Hit"));                  // this machine, once the tick has run there
        if (hp <= 0) View(verified: true, () => deathScreen.Open());   // ...once the server confirmed the tick
    }

    [On<Damage>, Local] void ShowHurt(Damage d) => hitSound.Play();    // this machine, when it hears the event

    [View] void Show() => gameOverPanel.SetActive(hp <= 0);      // this machine, every frame
}
```

What's new here:

* `Hurt` is part of the match. It changes `hp` on every machine.
* `View(() => ...)` plays the animation, once, right after the tick has run. A *tick* is a fixed step of the match's time.
* `View(verified: true, () => ...)` waits until the server has confirmed the tick. Use it for things that must not be wrong, such as a death screen.
* `[On<Damage>, Local]` plays the sound when this machine hears the event.
* `[View]` updates the panel every frame.

The class is `partial` because it uses `View(...)`.
{% endtab %}

{% tab title="Godot" %}
{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

signal damaged(amount: int)

var hp := 10


func _ready() -> void:
	Simulated.on(damaged, _hurt)                       # the match
	Simulated.local(damaged, _show_hurt)               # this machine, when it hears the event


func _hurt(amount: int) -> void:                       # the match
	hp -= amount
	Simulated.view(func(): (get_node("AnimationPlayer") as AnimationPlayer).play("hit"))   # once the tick has run here
	if hp <= 0:
		Simulated.view_verified(func(): (get_node("DeathScreen") as Control).show())       # ...once the server confirmed it


func _show_hurt(_amount: int) -> void:                 # this machine, when it hears the event
	(get_node("HitSound") as AudioStreamPlayer3D).play()


func _process(_delta: float) -> void:                  # every frame
	(get_node("GameOver") as Control).visible = hp <= 0
```
{% endcode %}

What's new here:

* `_hurt` is part of the match. It changes `hp` on every machine.
* `Simulated.view(...)` plays the animation, once, right after the tick has run. A *tick* is a fixed step of the match's time.
* `Simulated.view_verified(...)` waits until the server has confirmed the tick. Use it for things that must not be wrong, such as a death screen.
* `Simulated.local(damaged, _show_hurt)` plays the sound when this machine hears the signal.
* `_process` updates the panel every frame.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Knight.cs" %}
```csharp
public struct Damage : IEvent
{
    public int Amount;
}

public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    [Export] public AnimationPlayer Animator;
    [Export] public AudioStreamPlayer3D HitSound;
    [Export] public Control GameOverPanel;
    [Export] public DeathScreen DeathScreen;                     // a plain Godot script of yours

    [On<Damage>] void Hurt(Damage d)                             // the match
    {
        Hp -= d.Amount;
        View(() => Animator.Play("hit"));                        // this machine, once the tick has run there
        if (Hp <= 0) View(verified: true, () => DeathScreen.Open());   // ...once the server confirmed the tick
    }

    [On<Damage>, Local] void ShowHurt(Damage d) => HitSound.Play();    // this machine, when it hears the event

    [View] void UpdateGameOver() => GameOverPanel.Visible = Hp <= 0;       // this machine, every frame
}
```
{% endcode %}

What's new here:

* `Hurt` is part of the match. It changes `Hp` on every machine.
* `View(() => ...)` plays the animation, once, right after the tick has run. A *tick* is a fixed step of the match's time.
* `View(verified: true, () => ...)` waits until the server has confirmed the tick. Use it for things that must not be wrong, such as a death screen.
* `[On<Damage>, Local]` plays the sound when this machine hears the event.
* `[View]` updates the panel every frame.

The class is `partial` because it uses `View(...)`.
{% endtab %}

{% tab title="Three.js" %}
```ts
import { local, MatchEvent, on, Simulated, verified, view, View, type i32 } from "@purrnet/cheetah";
import type { Object3D } from "three";
import { deathScreen, gameOverPanel, hitSound, playHit } from "./ui.js";

export class Damage extends MatchEvent {
    amount: i32 = 1;
}

export class Knight extends Simulated {
    hp: i32 = 10;

    @on(Damage) hurt(d: Damage) {                              // the match
        this.hp -= d.amount;
        View(() => playHit(this));                             // this machine, once the tick has run there
        if (this.hp <= 0) View({ verified: true }, () => deathScreen.open());  // ...once the server confirmed the tick
    }

    @on(Damage) @local showHurt(d: Damage) {                   // this machine, when it hears the event
        hitSound.play();
    }

    @view show(model: Object3D) {                              // this machine, every frame
        gameOverPanel.hidden = this.hp > 0;
    }
}
```

What's new here:

* `hurt` is part of the match. It changes `hp` on every machine.
* `View(() => ...)` plays the animation, once, right after the tick has run. A *tick* is a fixed step of the match's time.
* `View({ verified: true }, () => ...)` waits until the server has confirmed the tick. Use it for things that must not be wrong, such as a death screen.
* `@on(Damage) @local` plays the sound when this machine hears the event.
* `@view` updates the panel every frame.

`ui.js` is your page's own code.
{% endtab %}

{% tab title="Unreal" %}
{% code title="Knight.h" %}
```cpp
USTRUCT()
struct FDamage : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Amount = 0;
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()

public:
	AKnight();

	UPROPERTY() int32 Hp = 10;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UAudioComponent> HitSound;     // Unreal's: this machine's
	UPROPERTY(VisibleAnywhere) TObjectPtr<UTextRenderComponent> Label;
	float Flash = 0;                                                     // no UPROPERTY: this machine's

	ON(Damage) void Hurt(const FDamage& D);                              // the match
	VIEW_CALL() UFUNCTION() void PlayHit(int32 Amount);                  // this machine, once the tick has run there
	VIEW_CALL(Verified) UFUNCTION() void PlayDeath();                    // ...once the server confirmed the tick
	ON(Damage, Local) UFUNCTION() void ShowHurt(const FDamage& D);       // this machine, when it hears the event

	virtual void Tick(float DeltaSeconds) override;                      // this machine, every frame
};
```
{% endcode %}

{% code title="Knight.cpp" %}
```cpp
void AKnight::Hurt(const FDamage& D)
{
	Hp -= D.Amount;
	PlayHit(D.Amount);
	if (Hp <= 0) PlayDeath();
}

void AKnight::PlayHit(int32 Amount) { Flash = 0.25f; }
void AKnight::PlayDeath() { Label->SetText(FText::FromString(TEXT("Fallen"))); }
void AKnight::ShowHurt(const FDamage& D) { HitSound->Play(); }

void AKnight::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Flash = FMath::Max(Flash - DeltaSeconds, 0.0f);
	if (Hp > 0) Label->SetText(FText::AsNumber(Hp));       // Hp is the match's, as this frame shows it
}
```
{% endcode %}

What's new here:

* `Hurt` is part of the match. It changes `Hp` on every machine.
* `VIEW_CALL()` marks a method that only shows something. `Hurt` calls `PlayHit`, and it runs once, right after the tick has run. A *tick* is a fixed step of the match's time.
* `VIEW_CALL(Verified)` waits until the server has confirmed the tick. Use it for things that must not be wrong, such as a death screen.
* `ON(Damage, Local)` plays the sound when this machine hears the event.
* `Tick` updates the label every frame.
{% endtab %}
{% endtabs %}

## Choose where to write it

{% tabs %}
{% tab title="Unity" %}
| You want to | Write |
|---|---|
| Play something once: a sound, an animation, particles | `View(() => ...)` in the simulated method |
| Show something only once it is certain | `View(verified: true, () => ...)` |
| Keep a health bar, a score or a panel up to date | A `[View]` method |
| React to an event of the match | A method marked `[On<T>, Local]` |
| Start the same effect from several places | A method marked `[ViewCall]` |
| Remember a value only on this machine | A `[Local]` field |
{% endtab %}
{% tab title="Godot" %}
| You want to | Write |
|---|---|
| Play something once: a sound, an animation, particles | `Simulated.view(func(): ...)` in the simulated function |
| Show something only once it is certain | `Simulated.view_verified(func(): ...)` |
| Keep a health bar, a score or a panel up to date | `_process` |
| React to a signal of the match | `Simulated.local(signal, fn)` |
| Start the same effect from several places | `Simulated.view_call(fn)` |
| Remember a value only on this machine | A field whose name starts with `_` |
{% endtab %}
{% tab title="Godot C#" %}
| You want to | Write |
|---|---|
| Play something once: a sound, an animation, particles | `View(() => ...)` in the simulated method |
| Show something only once it is certain | `View(verified: true, () => ...)` |
| Keep a health bar, a score or a panel up to date | A `[View]` method, or `_Process` |
| React to an event of the match | A method marked `[On<T>, Local]` |
| Start the same effect from several places | A method marked `[ViewCall]` |
| Remember a value only on this machine | A `[Local]` field |
{% endtab %}
{% tab title="Three.js" %}
| You want to | Write |
|---|---|
| Play something once: a sound, an animation, particles | `View(() => ...)` in the simulated method |
| Show something only once it is certain | `View({ verified: true }, () => ...)` |
| Keep a health bar, a score or a panel up to date | A `@view` method |
| React to an event of the match | A method marked `@on(T) @local` |
| Start the same effect from several places | A method marked `@viewCall` |
| Remember a value only on this machine | A `@local` field |
{% endtab %}
{% tab title="Unreal" %}
| You want to | Write |
|---|---|
| Play something once: a sound, an animation, particles | A `VIEW_CALL() UFUNCTION()` method, called from the simulated method |
| Show something only once it is certain | A `VIEW_CALL(Verified) UFUNCTION()` method |
| Keep a health bar, a score or a panel up to date | `Tick` |
| React to an event of the match | A method marked `ON(T, Local) UFUNCTION()` |
| Remember a value only on this machine | A field without `UPROPERTY` |
{% endtab %}
{% endtabs %}

## Play something once

{% tabs %}
{% tab title="Unity" %}
Write `View(() => ...)` right where the cause is, inside your simulated method. Each machine runs it once, after it has run the tick.

* It can use Unity's objects: an animator, a sound, a UI panel, a script of yours.
* It can read the match's values. Each value is copied at the line where you wrote the View.
* It can't change the match.

A machine runs it as it *predicts* the tick, before the server has confirmed it. Add `verified: true` to wait for the server.
{% endtab %}

{% tab title="Godot" %}
Write `Simulated.view(func(): ...)` right where the cause is, inside your simulated function. Each machine runs it once, after it has run the tick.

* It can use Godot's nodes: an animation player, a sound, a control.
* It can read the match's values. Each value is copied at the line where you wrote the view.
* It can't change the match.

A machine runs it as it *predicts* the tick, before the server has confirmed it. Use `Simulated.view_verified(func(): ...)` to wait for the server.
{% endtab %}

{% tab title="Godot C#" %}
Write `View(() => ...)` right where the cause is, inside your simulated method. Each machine runs it once, after it has run the tick.

* It can use Godot's nodes: an animation player, a sound, a control, a script of yours.
* It can read the match's values. Each value is copied at the line where you wrote the View.
* It can't change the match.

A machine runs it as it *predicts* the tick, before the server has confirmed it. Add `verified: true` to wait for the server.
{% endtab %}

{% tab title="Three.js" %}
Write `View(() => ...)` right where the cause is, inside your simulated method. Each machine runs it once, after it has run the tick.

* It can use the page and Three.js: a model, a sound, an HTML element.
* It can read the match's values. Each value is copied at the line where you wrote the View.
* It can't change the match.

A machine runs it as it *predicts* the tick, before the server has confirmed it. Add `{ verified: true }` to wait for the server.
{% endtab %}

{% tab title="Unreal" %}
1. Declare a method marked `VIEW_CALL() UFUNCTION()`.
2. Write the sound, animation or particles in it. It can be any Unreal C++, but it can't change the match.
3. Call it from your simulated method, right where the cause is. Each machine runs it once, after it has run the tick.

A machine runs it as it *predicts* the tick, before the server has confirmed it. Use `VIEW_CALL(Verified)` to wait for the server.

[Reuse an effect](#reuse-an-effect-from-several-places) lists what you can pass to it.
{% endtab %}
{% endtabs %}

For explosions, muzzle flashes and other things you spawn, see [Effects and sounds](effects.md).

## Update the UI every frame

A *view method* runs on this machine every frame. It reads the match's fields as they are in this frame. Use it for a health bar, a panel that shows while something is true, or a model's wobble.

{% tabs %}
{% tab title="Unity" %}
Mark the method `[View]`.
{% endtab %}

{% tab title="Godot" %}
Your view method is `_process`.
{% endtab %}

{% tab title="Godot C#" %}
Mark the method `[View]`, or use an unmarked `_Process`.
{% endtab %}

{% tab title="Three.js" %}
Mark the method `@view`. It receives the Three.js model.
{% endtab %}

{% tab title="Unreal" %}
Your view method is the Actor's own `Tick`. A simulated Actor ticks already, so you don't need to turn it on. `BeginPlay` and `EndPlay` are local too.

In a Blueprint, **Event Tick**, **Begin Play** and every other Unreal event are local.
{% endtab %}
{% endtabs %}

Also use a view method for anything a player who joins late must see. An effect that played once is over by then, but a view method always shows the current values.

## Hear an event on this machine

A *local handler* runs on this machine when it hears one of the match's [events](events.md).

{% tabs %}
{% tab title="Unity" %}
Mark the method `[On<T>, Local]`. To wait until the server has confirmed the tick, mark it `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Godot" %}
Godot's events are signals. Connect them at the top of `_ready`:

* `Simulated.on(signal, fn)` runs in the match.
* `Simulated.local(signal, fn)` runs on this machine, as it predicts the tick.
* `Simulated.verified(signal, fn)` runs on this machine, once the server has confirmed the tick.
{% endtab %}

{% tab title="Godot C#" %}
Mark the method `[On<T>, Local]`. To wait until the server has confirmed the tick, mark it `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Three.js" %}
Mark the method `@on(T) @local`. To wait until the server has confirmed the tick, mark it `@on(T) @local @verified`.
{% endtab %}

{% tab title="Unreal" %}
Mark the method `ON(T, Local) UFUNCTION()`. To wait until the server has confirmed the tick, mark it `ON(T, Local, Verified) UFUNCTION()`.

In a Blueprint, use an event node such as **On Damage (Local)**, and tick **Verified** in its Details to wait. See [Events](events.md#play-a-sound-or-an-effect).
{% endtab %}
{% endtabs %}

Which one to use:

* **Local**, to start an effect at once. The prediction can be wrong, and a *rollback* (going back to replay with the right input) can undo the tick. So don't count things here.
* **Verified**, for anything that must be right, such as a count. Rollback can't undo a confirmed tick. Playing a [recording](../testing/README.md) can deliver the event again.

## Keep a value only on this machine

A local field is never sent, rolled back or checked. Only local code reads and writes it. Use one for a fade timer or a smoothed value.

{% tabs %}
{% tab title="Unity" %}
Mark the field `[Local]`.
{% endtab %}

{% tab title="Godot" %}
Start the field's name with `_`.
{% endtab %}

{% tab title="Godot C#" %}
Mark the field `[Local]`.
{% endtab %}

{% tab title="Three.js" %}
Mark the field `@local`.
{% endtab %}

{% tab title="Unreal" %}
Leave out the `UPROPERTY`: `float Flash = 0;`. A `UPROPERTY` of a type the match can't hold (a mesh, a sound, a text component) is local too.

In a Blueprint, tick **Transient** in the variable's Details.
{% endtab %}
{% endtabs %}

## Move only what shows

Local code can't move a simulated object, turn it off or spawn one. Do that in simulated code.

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
If you do it in local code, you get an error. To move something only on screen, move a child that only shows: a model with nothing simulated on it.
{% endtab %}

{% tab title="Godot" %}
`_process`, `Simulated.view(...)`, and functions given to `Simulated.local(...)` or `Simulated.verified(...)` are all local. Change the match's fields and nodes' positions in `Simulated.on(...)` handlers instead.

To move something only on screen, move a child that only shows: a mesh with no script.
{% endtab %}

{% tab title="Unreal" %}
To move something only on screen, move a component that only shows, such as a mesh. To change the match from local code, send a [command](commands.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
This covers a `[View]` method, an `[On<T>, Local]` handler and a `View(...)`. The error also covers switching off a simulated script and instantiating a simulated prefab. A child that only shows has no simulated script, `PurrRigidbody` or collider.
{% endtab %}

{% tab title="Unreal" %}
A write to the match from `Tick`, `BeginPlay`, a local handler or a `VIEW_CALL()` method gives an error (PUE0006). That means a match field, the Actor's place, or a direct call of a `COMMAND`, `SIMULATE` or `ON` method, or of any method that changes the match.

The check can miss a write through a reference or through an engine function. The next frame undoes that write anyway.
{% endtab %}
{% endtabs %}

## Reuse an effect from several places

A *view call* is a View with a name. Write one when several places start the same effect, or when the effect needs more than a line.

{% tabs %}
{% tab title="Unity" %}
Mark the method `[ViewCall]`, or `[ViewCall, Verified]` to wait for the server. Then call it from simulated code:

```csharp
public struct Damage : IEvent
{
    public int amount;
}

public partial class Knight : SimulatedIdentity
{
    public int hp = 10;
    public string title = "Knight";
    public Knight rival;
    public Animator animator;
    public AudioSource cheer;
    public DeathScreen deathScreen;

    [ViewCall] void PlayHit(int amount) => animator.SetTrigger(amount > 3 ? "Stagger" : "Hit");
    [ViewCall] public void Cheer(float loud) => cheer.PlayOneShot(cheer.clip, loud);
    [ViewCall, Verified] void PlayDeath() => deathScreen.Open();      // once the server confirmed the tick

    [On<Damage>] void Hurt(Damage d)                                  // the match
    {
        hp -= d.amount;
        PlayHit(d.amount);                          // a View: this knight's object, on each machine
        if (rival != null) rival.Cheer(0.5f);       // ...the other knight's object
        Scoreboard.Flash(title, hp);                // ...no object
        if (hp <= 0) PlayDeath();
    }
}

public static partial class Scoreboard
{
    [ViewCall] public static void Flash(string who, int hp) => Debug.Log(who + " at " + hp);
}
```

The class must be `partial`. A class of static view calls is `static partial`.
{% endtab %}

{% tab title="Godot" %}
Register the function in `_ready` with `Simulated.view_call(fn)`, or `Simulated.view_call_verified(fn)` to wait for the server. Then call it from simulated code:

{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

signal damaged(amount: int)

var hp := 10
var title := "Knight"
var rival: Knight


func _ready() -> void:
	Simulated.view_call(_play_hit)                     # a View where the match's code calls it
	Simulated.view_call(_cheer)
	Simulated.view_call(_flash)
	Simulated.view_call_verified(_play_death)          # ...once the server confirmed the tick
	Simulated.on(damaged, _hurt)


func _hurt(amount: int) -> void:                       # the match
	hp -= amount
	_play_hit(amount)                                  # a View: this knight's node, on each machine
	if rival != null:
		rival._cheer(0.5)                              # ...the other knight's node
	Knight._flash(title, hp)                           # ...no node
	if hp <= 0:
		_play_death()


func _play_hit(amount: int) -> void:                   # plain GDScript: Godot's nodes, this machine
	(get_node("AnimationPlayer") as AnimationPlayer).play("stagger" if amount > 3 else "hit")


func _cheer(loud: float) -> void:
	(get_node("Cheer") as AudioStreamPlayer3D).play(loud)


static func _flash(who: String, left: int) -> void:
	print(who, " at ", left)


func _play_death() -> void:
	(get_node("DeathScreen") as Control).show()
```
{% endcode %}

The function is local, so its name starts with `_`. Give each parameter a type. Call a static one by its class: `Knight._flash(...)`.
{% endtab %}

{% tab title="Godot C#" %}
Mark the method `[ViewCall]`, or `[ViewCall, Verified]` to wait for the server. Then call it from simulated code:

{% code title="Knight.cs" %}
```csharp
public struct Damage : IEvent
{
    public int Amount;
}

public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    public string Title = "Knight";
    public Knight Rival;
    [Export] public AnimationPlayer Animator;
    [Export] public AudioStreamPlayer3D CheerSound;
    [Export] public DeathScreen DeathScreen;

    [ViewCall] void PlayHit(int amount) => Animator.Play(amount > 3 ? "stagger" : "hit");
    [ViewCall] public void Cheer(float loud) => CheerSound.Play(loud);
    [ViewCall, Verified] void PlayDeath() => DeathScreen.Open();      // once the server confirmed the tick

    [On<Damage>] void Hurt(Damage d)                                  // the match
    {
        Hp -= d.Amount;
        PlayHit(d.Amount);                          // a View: this knight's node, on each machine
        if (Rival != null) Rival.Cheer(0.5f);       // ...the other knight's node
        Scoreboard.Flash(Title, Hp);                // ...no node
        if (Hp <= 0) PlayDeath();
    }
}

public static partial class Scoreboard
{
    [ViewCall] public static void Flash(string who, int hp) => GD.Print(who, " at ", hp);
}
```
{% endcode %}

The class must be `partial`. A class of static view calls is `static partial`.
{% endtab %}

{% tab title="Three.js" %}
Mark the method `@viewCall`, or `@viewCall({ verified: true })` to wait for the server. Then call it from simulated code:

```ts
import { MatchEvent, on, Simulated, viewCall, type f32, type i32 } from "@purrnet/cheetah";

export class Damage extends MatchEvent {
    amount: i32 = 1;
}

export class Knight extends Simulated {
    hp: i32 = 10;
    title: string = "Knight";
    rival: Knight | null = null;

    @viewCall playHit(amount: i32) {                           // plain TypeScript: the page's own
        console.log(amount > 3 ? "stagger" : "hit");
    }

    @viewCall cheer(loud: f32) {
        console.log("cheer", loud);
    }

    @viewCall({ verified: true }) playDeath() {                // once the server confirmed the tick
        console.log(this.title, "fell");
    }

    @viewCall static flash(who: string, hp: i32) {
        document.title = `${who} at ${hp}`;
    }

    @on(Damage) hurt(d: Damage) {                              // the match
        this.hp -= d.amount;
        this.playHit(d.amount);                                // a View: this knight's object, on each machine
        if (this.rival !== null) this.rival.cheer(0.5);        // ...the other knight's object
        Knight.flash(this.title, this.hp);                     // ...no object
        if (this.hp <= 0) this.playDeath();
    }
}
```
{% endtab %}

{% tab title="Unreal" %}
Mark the method `VIEW_CALL() UFUNCTION()`, or `VIEW_CALL(Verified) UFUNCTION()` to wait for the server. The mark comes first. `UFUNCTION()` lets Unreal find the method by its name.

This example comes from Cheetah's own tests:

{% code title="Knights.h (part)" %}
```cpp
// A class's own, with no Actor: the match's banner
UCLASS()
class ABanner : public ASimulatedActor
{
	GENERATED_BODY()
public:
	VIEW_CALL() UFUNCTION() static void Flash(int32 Hp, FVector At);
	VIEW_CALL(Verified) UFUNCTION() static void Tolled(const FString& Words);
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Hp = 10;
	UPROPERTY() TObjectPtr<AKnight> Rival;
	UPROPERTY() TObjectPtr<UAudioComponent> HitSound;
	float Glowing = 0;

	ON(Struck) void Hurt(const FStruck& Struck);

	VIEW_CALL() UFUNCTION() void PlayHit(int32 Amount, EBlow Blow = EBlow::Light);
	VIEW_CALL() UFUNCTION() void Cheer(float Loud, const FVector& At);
	VIEW_CALL(Verified) UFUNCTION() void PlayDeath();
};
```
{% endcode %}

{% code title="Knights.cpp (part)" %}
```cpp
void AKnight::Hurt(const FStruck& Struck)                // the match
{
	Hp -= Struck.Amount;
	PlayHit(Struck.Amount);                              // sent: this knight's Actor, on each machine
	if (Struck.Amount > 3) PlayHit(Struck.Amount, EBlow::Heavy);
	if (Rival) Rival->Cheer(0.5f, GetActorLocation());   // ...the other knight's Actor
	ABanner::Flash(Hp, GetActorLocation());              // ...no Actor
	if (Hp <= 0) PlayDeath();
}

// This machine's: any Unreal C++
void AKnight::PlayHit(int32 Amount, EBlow Blow)
{
	HitSound->SetVolumeMultiplier(Blow == EBlow::Heavy ? 1.0f : Amount * 0.1f);
	HitSound->Play();
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

How a view call works:

* Its body is local code. It uses the engine's objects and changes nothing in the match.
* Its arguments are worked out in the match, at the call. If you leave one out, the parameter's default is sent.
* Call it on another simulated object, and it runs on that object, on each machine that shows it.
* A static one needs no object. Call it from any simulated code.
* A verified one always waits until the server has confirmed the tick.
* Called from local code, it is an ordinary call.
* It returns nothing.

What you can pass to it:

{% tabs %}
{% tab title="Unity" %}
Numbers, bools, text, enums and vectors. You can't pass another simulated object. Call the method on that object (`rival.Cheer(0.5f)`), or pass the values you need from it.
{% endtab %}

{% tab title="Godot" %}
Numbers, bools, text, enums, vectors and other simulated nodes. A parameter's default is a literal (`1`, `0.5`, `true`, `"hit"`).
{% endtab %}

{% tab title="Godot C#" %}
Numbers, bools, text, enums and vectors. You can't pass another simulated node. Call the method on that node (`Rival.Cheer(0.5f)`), or pass the values you need from it.
{% endtab %}

{% tab title="Three.js" %}
Numbers, bools, text, enums, vectors and other simulated objects. A parameter's default is a literal (`1`, `0.5`, `true`, `"hit"`).
{% endtab %}

{% tab title="Unreal" %}
* **You can pass** numbers, `bool`, enums, `FString`, `FVector`, `FVector2D`, `FQuat`, `FRotator`, `FPlayerID` and pointers to simulated Actors.
* **You get an error for** a `USTRUCT`, a `TArray`, a `TSubclassOf`, a plain pointer, a returned value or a `T&` that the method changes.

Two more rules:

* **An override** has no mark, or the same mark. It plays in place of the marked method.
* **To draw it in a Blueprint**, use `UFUNCTION(BlueprintImplementableEvent)`. C++ then needs no body. A simulated graph can call a C++ `VIEW_CALL() UFUNCTION(BlueprintCallable)` like any C++ method.
{% endtab %}
{% endtabs %}

## Reacting when a field changes

To run code when a simulated field changes, write a field-change handler. You don't need to compare with the previous value yourself.

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Forge : SimulatedIdentity
{
    public float heat;
    public int transitions;
    public AudioSource overheatSound;

    [OnChanged(nameof(heat))]
    void OnHeatChanged(float oldHeat, float newHeat)
    {
        if (newHeat > oldHeat) transitions++;
    }

    [OnChanged(nameof(heat)), Local, Verified]
    void OnHeatVerified(float oldHeat, float newHeat)
    {
        if (newHeat >= 100f && oldHeat < 100f) overheatSound.Play();
    }
}
```

`OnHeatChanged` runs in the match. `OnHeatVerified` is local, and runs once the server has confirmed the change.
{% endtab %}

{% tab title="Godot" %}
{% code title="forge.gd" %}
```gdscript
class_name Forge
extends SimulatedIdentity

var heat := 0.0
var transitions := 0


func _ready() -> void:
	Simulated.changed(heat, _on_heat_changed)
	Simulated.changed_verified("heat", _on_heat_verified)


func _on_heat_changed(old_heat: float, new_heat: float) -> void:
	if new_heat > old_heat:
		transitions += 1


func _on_heat_verified(old_heat: float, new_heat: float) -> void:
	if new_heat >= 100.0 and old_heat < 100.0:
		(get_node("OverheatSound") as AudioStreamPlayer3D).play()
```
{% endcode %}

`_on_heat_changed` runs in the match. `_on_heat_verified` is local, and runs once the server has confirmed the change.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Forge.cs" %}
```csharp
public partial class Forge : SimulatedIdentity
{
    public float Heat;
    public int Transitions;
    [Export] public AudioStreamPlayer3D OverheatSound;

    [OnChanged(nameof(Heat))]
    void OnHeatChanged(float oldHeat, float newHeat)
    {
        if (newHeat > oldHeat) Transitions++;
    }

    [OnChanged(nameof(Heat)), Local, Verified]
    void OnHeatVerified(float oldHeat, float newHeat)
    {
        if (newHeat >= 100f && oldHeat < 100f) OverheatSound.Play();
    }
}
```
{% endcode %}

`OnHeatChanged` runs in the match. `OnHeatVerified` is local, and runs once the server has confirmed the change.
{% endtab %}

{% tab title="Three.js" %}
```ts
import { local, onChanged, Simulated, verified, type f32, type i32 } from "@purrnet/cheetah";
import { hitSound } from "./ui.js";

export class Forge extends Simulated {
    heat: f32 = 0;
    transitions: i32 = 0;

    @onChanged("heat")
    onHeatChanged(oldHeat: f32, newHeat: f32) {
        if (newHeat > oldHeat) this.transitions += 1;
    }

    @onChanged("heat") @local @verified
    onHeatVerified(oldHeat: f32, newHeat: f32) {
        if (newHeat >= 100 && oldHeat < 100) hitSound.play();
    }
}
```

`onHeatChanged` runs in the match. `onHeatVerified` is local, and runs once the server has confirmed the change.
{% endtab %}

{% tab title="Unreal" %}
{% code title="Forge.h" %}
```cpp
UCLASS()
class AForge : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() float Heat = 0;
	UPROPERTY() int32 Transitions = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> OverheatSound;

	ON_CHANGED(Heat) void Count(float Was)
	{
		if (Heat > Was) Transitions++;
	}

	ON_CHANGED(Heat, Local, Verified) UFUNCTION() void Warn(float Was, float Now)
	{
		if (Now >= 100 && Was < 100) UGameplayStatics::PlaySoundAtLocation(this, OverheatSound, GetActorLocation());
	}
};
```
{% endcode %}

* `Count` runs in the match. `Warn` is local, and runs once the server has confirmed the change.
* The handler takes nothing, what the field was, or what it was and what it is now.
* The field can hold a number, a `bool`, an enum, a vector, a rotation, a color, an `FPlayerID`, a pointer to a simulated Actor, or a `USTRUCT` of those.
* In a Blueprint, use **On Heat Changed (Simulated)** or **(Local)**. There is one for each variable.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The handler takes `()`, `(newValue)` or `(oldValue, newValue)`, with the type of the field. The field can hold a number, a boolean, an enum, a vector, a rotation, a color, an entity or a plain struct.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
The analyzer checks the field's name and the handler's parameters as you type.
{% endtab %}
{% endtabs %}

## Smooth a model you place yourself

When a prediction is wrong, the match corrects it. Cheetah already smooths that correction for simulated transforms and physics bodies. If the engine places the model for you, there is nothing to add.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
If you place a model yourself from a match field, mark the field as a position or a rotation. Here the match tracks the tip of a crane, and a child called Hook follows it every frame:
{% endtab %}

{% tab title="Unreal" %}
If you place a model yourself from a match field, mark the field as a position or a rotation. Here the match tracks the tip of a crane, and a child called Hook follows it every frame:

{% code title="Crane.h" %}
```cpp
UCLASS()
class ACrane : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(meta = (Position)) FVector Tip = FVector::ZeroVector;
	UPROPERTY(meta = (Rotation)) FQuat Turn = FQuat::Identity;
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Hook;

	ACrane()
	{
		Hook = CreateDefaultSubobject<USceneComponent>(TEXT("Hook"));
		Hook->SetupAttachment(RootComponent);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		Hook->SetRelativeLocationAndRotation(Tip, Turn);
	}
};
```
{% endcode %}

* **Position**: an `FVector`, an `FVector2D` or a `float`.
* **Rotation**: an `FQuat`. It takes the shorter way around.
* **Read the field directly each frame.** Smoothing of your own would make the hook lag.
* **Only the mark counts.** The field's name has no effect.

After a wrong prediction, the match is right at once. On screen, the hook starts where you last saw it and eases to the right place. This takes at most a fraction of a second, and less on a fast connection.

For a teleport, call `TeleportTo` in the match, so it doesn't ease. See [Teleporting](spawning.md#teleporting).

To make every correction softer or sharper on this machine, call `SetCorrectionSmoothing` on `UPurrMatch`. `1` is the default, `2` takes twice as long, and `0` jumps at once.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Crane : SimulatedIdentity
{
    [Position] public Vector3 tip;
    [Rotation] public Quaternion turn = Quaternion.identity;
    public Transform hook;

    [View] void Show()
    {
        hook.localPosition = tip;
        hook.localRotation = turn;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="crane.gd" %}
```gdscript
class_name Crane
extends SimulatedIdentity

var tip := Vector3.ZERO
var turn := Quaternion.IDENTITY


func _ready() -> void:
	Simulated.position(tip)
	Simulated.rotation(turn)


func _process(_delta: float) -> void:
	var hook := $Hook as Node3D
	hook.position = tip
	hook.quaternion = turn
```
{% endcode %}

Put the marks at the top of `_ready()`, in the script that declares the fields. Pass the field itself.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Crane.cs" %}
```csharp
public partial class Crane : SimulatedIdentity
{
    [Position] public Vector3 Tip;
    [Rotation] public Quaternion Turn = Quaternion.Identity;
    [Export] public Node3D Hook;

    [View] void UpdateHook()
    {
        Hook.Position = Tip;
        Hook.Quaternion = Turn;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { position, Quat, rotation, Simulated, Vec3, view } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class Crane extends Simulated {
    @position tip = Vec3.zero;
    @rotation turn = Quat.identity;

    @view show(model: Object3D) {
        const hook = model.getObjectByName("Hook")!;
        const p = this.tip, q = this.turn;
        hook.position.set(p.x, p.y, p.z);
        hook.quaternion.set(q.x, q.y, q.z, q.w);
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* **Position**: a floating-point number or a vector.
* **Rotation**: a quaternion, or an angle in radians. It takes the shorter way around.
* **Read the field directly each frame.** Smoothing of your own would make the hook lag.
* **Only the mark counts.** The field's name has no effect.

After a wrong prediction, the match is right at once. On screen, the hook starts where you last saw it and eases to the right place: the remaining error halves every 75 ms. New motion still shows as usual.

For a teleport, *snap* the entity in the match, so it doesn't ease. See [Teleporting](spawning.md#teleporting).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Call `entity.Snap()` in the match.
{% endtab %}

{% tab title="Godot" %}
Call `Simulated.snap(self)` in the match. `Simulated.snap(other)` and `Simulated.snap(field)` work too.
{% endtab %}

{% tab title="Godot C#" %}
Call `Entity.Snap()` in the match.
{% endtab %}

{% tab title="Three.js" %}
Call `this.snap()` or `entity.snap()` in the match.
{% endtab %}
{% endtabs %}

## If you get an error

In simulated code, a line that uses the engine's own objects gives an error at that line. That includes an animator, a sound, a UI panel or a plain script of yours. The message says where to move the line.

{% tabs %}
{% tab title="Unity" %}
The error is PCS0548:

```csharp
[On<Damage>] void Hurt(Damage d)
{
    hp -= d.amount;
    animator.SetTrigger("Hit");   // error: wrap it where it is, View(() => animator.SetTrigger("Hit"));
}                                 // or write it in an [On<Damage>, Local] method that hears Damage, or in a [View]
```

Your IDE's fix wraps the line for you. **Make Simulated** does it too when it converts a script. See [Making your scripts simulated](../unity/making-scripts-simulated.md).

**PCS0543** means that a `View(...)` calls an unmarked helper method of the simulated class. Put the visual lines directly in the lambda. For example, write `View(verified: true, () => flashes++)` for a `[Local] int flashes` field. `[Local]` goes on the field: a plain helper can't have it.
{% endtab %}

{% tab title="Godot" %}
```gdscript
func _hurt(amount: int) -> void:
	hp -= amount
	(get_node("AnimationPlayer") as AnimationPlayer).play("hit")   # refused: put it in Simulated.view(func(): ...),
	                                                               # a function given to Simulated.local(...), or _process
```
{% endtab %}

{% tab title="Godot C#" %}
The error is PCS0548:

```csharp
[On<Damage>] void Hurt(Damage d)
{
    Hp -= d.Amount;
    Animator.Play("hit");   // error (PCS0548): wrap it where it is, View(() => Animator.Play("hit"));
}                           // or write it in an [On<Damage>, Local] method, or in a [View] / _Process
```

**PCS0543** means that a `View(...)` calls an unmarked helper method of the simulated class. Put the visual lines directly in the lambda. For example, write `View(verified: true, () => flashes++)` for a `[Local] int flashes` field. `[Local]` goes on the field: a plain helper can't have it.
{% endtab %}

{% tab title="Three.js" %}
The error is PTS0003:

```ts
@on(Damage) hurt(d: Damage) {
    this.hp -= d.amount;
    hitSound.play();   // refused (PTS0003): write it in View(() => hitSound.play()),
}                      // an @on(Damage) @local method or a @view
```
{% endtab %}

{% tab title="Unreal" %}
The error shows in the Output Log, with the line of your C++:

```cpp
void AKnight::Hurt(const FDamage& D)
{
	Hp -= D.Amount;
	HitSound->Play();   // refused: HitSound is this machine's. Play it in a VIEW_CALL() UFUNCTION()
}                       // method and call that here, or in an ON(Damage, Local) UFUNCTION() method, or in Tick
```

* **PUE0006**: simulated code reads a member without `UPROPERTY`.
* **PUE0002**: simulated code calls something that only Unreal has. For `PlaySound`, the message tells you to play it in a `VIEW_CALL()` method.
* An error on `View(...)`: C++ can't run a lambda from a method that only the match runs. Use a `VIEW_CALL()` method.
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity" %}
### What a View can read from the match

Numbers, bools, enums, vectors, rotations, colors, an entity, text and your `ScriptableObject` assets.

Inside the lambda, a line that changes the match is an error. A line that calls simulated code is an error too: work the value out on the line before.

Each lambda becomes a method in a generated part of the class. That's why the class must be `partial`. Your IDE offers to add the word.
{% endtab %}

{% tab title="Godot C#" %}
### What a View can read from the match

Numbers, bools, enums, vectors, rotations, colors, an entity and text.

Inside the lambda, a line that changes the match is an error. A line that calls simulated code is an error too: work the value out on the line before.

Each lambda becomes a method in a generated part of the class. That's why the class must be `partial`. Your IDE offers to add the word.
{% endtab %}

{% tab title="Three.js" %}
### What a View can read from the match

Numbers, bools, enums, vectors, rotations, colors and an entity.

Inside the lambda, a line that changes the match is an error. A line that calls simulated code is an error too: work the value out on the line before.
{% endtab %}

{% tab title="Unreal" %}
### No View lambda

C++ can't run a lambda from a method that only the match runs. Write a `VIEW_CALL()` method instead, and call it from the match. In a Blueprint, it is a Custom Event with a **Match View Call** node right after it.

### Show many Actors from one place

To show many Actors at once, loop over them in any `Tick`, a HUD or a subsystem. `for (TActorIterator<AKnight> It(GetWorld()); It; ++It)` finds each knight this machine shows.

For thousands of them, `UPurrMatch::CopyTo` reads one field of them all in one call. In a Blueprint, use **Copy Match Field**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### One GameObject, several entities

When an entity is destroyed, its GameObject goes to sleep in a pool. The next entity of that prefab wakes it again. So:

* `Awake` runs once.
* `OnEnable` and `OnDisable` run each time.
* `OnDestroy` doesn't run until the match stops.

**An instance `[Local]` field** keeps its value across frames, even when only a `[View]` uses it. When the entity goes, the pool clears the field to its type's default, after `OnDisable`. Reusing the object skips field initializers and `Awake`.

For example, `[Local] public List<int> log = new List<int>();` becomes `null`. In a `[View]` or `[On<Damage>, Local]` handler, write `log ??= new List<int>();` before `log.Add(d.amount);`. Each entity then gets its own list.

**A plain `MonoBehaviour`** on the same object keeps what the last entity left. Reset it in `OnEnable`. In `OnDisable`, release what it made: a material, a mesh, a subscription. `OnDisable` still knows the entity that went.

### Lines moved out of the match for you

Two kinds of line can stay in simulated code without a View. Cheetah takes them out of the match for you:

* **Raising a C# event, a delegate or a `UnityEvent`** (`OnChanged?.Invoke(hp)`). Its plain C# listeners hear it on each machine once the tick has run. See [C# events, UnityEvents and delegates](events/csharp-events.md).
* **An `Instantiate` whose field the Inspector decides.** See [Effects](effects.md#when-the-inspector-decides).

This is temporary: it may change once these two cases are settled.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Watching a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with the same three forms:

```csharp
public class Convoy : SimulatedIdentity
{
    public static int scrap;          // the match's: every machine has the same
    [Local] public static int shown;  // this machine's own

    [OnChanged(nameof(scrap))]
    static void ScrapMatch(int now)
    {
        if (now >= 10) scrap = 0;
    }

    [OnChanged(nameof(scrap)), Local]
    static void ScrapHere(int now) => shown = now;
}
```

* The method is static when the field is static. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method** is ordinary C# on the object that shows the entity. It can use Unity's objects and plain C#.
* **A static `[OnChanged, Local]` method** has no object, so it can't use Unity's objects or plain C# (PCS0510). It can only change `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in a `[View]` method.
{% endtab %}

{% tab title="Godot C#" %}
### Watching a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with the same three forms:

```csharp
public partial class Convoy : SimulatedIdentity
{
    public static int Scrap;          // the match's: every machine has the same
    [Local] public static int Shown;  // this machine's own

    [OnChanged(nameof(Scrap))]
    static void ScrapMatch(int now)
    {
        if (now >= 10) Scrap = 0;
    }

    [OnChanged(nameof(Scrap)), Local]
    static void ScrapHere(int now) => Shown = now;
}
```

* The method is static when the field is static. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method** is ordinary C# on the node that shows the entity. It can use Godot's nodes and plain C#.
* **A static `[OnChanged, Local]` method** has no object, so it can't use Godot's nodes or plain C# (PCS0510). It can only change `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in a `[View]` method or `_Process`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
### More about smoothing

* Scale and unmarked floating-point fields blend between ticks, but unmarked fields can jump on a correction.
* With sharding or a prediction range, a marked 2D or 3D position can also decide where the entity is. The first eligible position takes priority over the transform. If you also mark a local offset, such as the crane's tip, mark the entity's world position first.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* A `[Verified]` component or singleton in a view still blends between confirmed ticks. It never picks up the predicted view's remaining error.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
### Static views

A static view runs every frame, once for each entity that has all the components in its parameters. An entity that lacks one is skipped. The class you write the method in adds no filter.

Like any view, it can't change the match. Do that in ticks, commands or simulated events.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
`[View] static void Show(Knight knight, PurrRigidbody body)` receives each shown knight that has a body. With only `PurrRigidbody body`, it receives every shown body.
{% endtab %}

{% tab title="Godot" %}
On a `SimulatedSystem`, write `static func _process(delta: float, knight: Knight, hp: Health) -> void:` to read each knight with a `Health` component. You can leave out `delta`.

To hear a knight's signal from a static system, select the signal with a typed parameter:

{% code title="knight_effects.gd" %}
```gdscript
class_name KnightEffects
extends SimulatedSystem


static func _ready() -> void:
	Simulated.local(func(k: Knight): return k.damaged, show_damage)


static func show_damage(amount: int, knight: Knight) -> void:
	print(knight.name, " took ", amount, " damage")
```
{% endcode %}

The handler receives the signal's arguments first, then the node that sent it or its components. For example, a basket emits two integers. A system that uses `Simulated.on` can receive them with two components: `static func store(a: int, b: int, basket: Basket, apple: Apple, pear: Pear) -> void:`.

Use the same selector with `Simulated.on` for match logic, or with `Simulated.verified` for confirmed events. The compiler reads the selector without calling it or creating a knight.
{% endtab %}

{% tab title="Godot C#" %}
`[View] static void DisplayCrate(Crate crate)` receives each shown crate. To read the body, use the script class that extends `SimulatedRigidBody3D`.

A plain static view takes simulated nodes or `Entity`. To read an optional `IComponent` struct, use a [native view](../multiplayer/hiding-state.md#predicting-without-a-secret) that copies its visible fields into local fields.
{% endtab %}

{% tab title="Three.js" %}
`@view static show(knight: Knight, body: Physics3D.Body)` reads every matching entity, even one without a model. To receive the Three.js model, use an instance `@view`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Run a view on several threads

A plain `[View]` method runs in C# on the main thread. For many entities, mark a static view `[View, Native]`. It is compiled into the native frame loop, where it reads the match and updates `[Local]` fields on threads. It has no C# cost per entity.

```csharp
[View, Native]
static void Fade(Query<FighterRow> fighters)
{
    foreach (ref var f in fighters.Parallel())
        f.fighter.flash = Mathf.Max(0, f.fighter.flash - 0.1f);

    Parallel.ForEach(fighters, (ref FighterRow f) =>
    {
        f.fighter.flash = Mathf.Max(0, f.fighter.flash - 0.1f);
    });
}
```

In `[Simulate]`, `Query<TRow>` rows are read-only. Per-entity `[Simulate]` methods, and static ones that take `ref TComponent`, already run in parallel across entities.
{% endtab %}

{% tab title="Godot C#" %}
### Run a view on several threads

A plain `[View]` method runs in C# on the main thread. For many entities, mark a static view `[View, Native]`. It is compiled into the native frame loop, where it reads the match and updates `[Local]` fields on threads. It has no C# cost per entity.

```csharp
[View, Native]
static void Fade(Query<FighterRow> fighters)
{
    foreach (ref var f in fighters.Parallel())
        f.Fighter.Flash = Mathf.Max(0, f.Fighter.Flash - 0.1f);

    Parallel.ForEach(fighters, (ref FighterRow f) =>
    {
        f.Fighter.Flash = Mathf.Max(0, f.Fighter.Flash - 0.1f);
    });
}
```

In `[Simulate]`, `Query<TRow>` rows are read-only. Per-entity `[Simulate]` methods, and static ones that take `ref TComponent`, already run in parallel across entities.
{% endtab %}
{% endtabs %}

## Next

* [Effects and sounds](effects.md): spawn explosions, muzzle flashes and sounds.
* [Events](events.md): the match's events, and handlers on this machine.
* [Hiding state from players](../multiplayer/hiding-state.md): keep secrets a machine must not see.
