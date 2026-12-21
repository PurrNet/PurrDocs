---
description: Animation, sound, UI and other things each machine shows for itself, written beside the match and never in it.
---

# What only this machine shows

Your simulated code is the match. It runs the same way on every machine, and it is rolled back and checked every tick.
What a machine *shows* is a different matter: an animation, a sound, a UI panel or a burst of particles belongs to that
machine alone, so you write it apart from the match.

A simulated class holds both. It has the match's fields and code, and right beside them, the code that shows this
machine's version of the object. This page covers the ways to write that second part, and where each one fits:

* a **View**, a few lines that run once after a tick, written right where the cause is,
* a **local handler**, which hears one of the match's events on this machine,
* a **view method**, which runs every frame and reads the match's fields,
* a **local field**, which holds this machine's own values.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: the View lambda, which C++ can't run, and a Blueprint's own view call. Field-change
handlers, marked position and rotation fields, static views and snapping aren't there either. The rest works: `Tick`
reads the Actor's match fields, a write of the match from this machine's code is refused (PUE0006), and local and
verified handlers (each with a Blueprint node) and `VIEW_CALL()` methods cover what is shown.
{% endhint %}
{% endtab %}
{% endtabs %}

## A first example

Here a knight loses health when it takes damage. The health is the match's. The hit animation, the sound, the death
screen and the game-over panel are this machine's.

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

C++ can't run a lambda out of a method only the match runs, so in place of a View, `Hurt` calls `VIEW_CALL()`
methods (see [View calls](#view-calls)).
{% endtab %}
{% endtabs %}

## The four tools

### A View, where the cause is

{% tabs %}
{% tab title="Unity" %}
**`View(() => ...)`** goes right where the cause is. Each machine runs the lambda once, after the tick has run there,
as it predicts it. With `verified: true`, it runs once the server has confirmed the tick instead.

What the lambda reads of the match is copied at the line it stands on, and it changes nothing of the match. It runs
only once, so anything a machine that joins later must see belongs in a `[View]` method.

A class with a `View(...)` is `partial`: each lambda becomes a method of a part of the class that is made for you. Your
IDE offers to add the word.

Inside `View(...)`, put visual updates directly in the lambda. Calling an unmarked instance helper on the simulated
identity there gives PCS0543. For example, write `View(verified: true, () => flashes++)` for a `[Local] int flashes`
field. Keep `[Local]` on the field: a plain helper can't take that attribute.
{% endtab %}

{% tab title="Godot" %}
**`Simulated.view(func(): ...)`** goes right where the cause is. Each machine runs the lambda once, after the tick has
run there, as it predicts it. **`Simulated.view_verified(func(): ...)`** runs it once the server has confirmed the tick
instead.

What the lambda reads of the match is copied at its line, and it changes nothing of the match.
{% endtab %}

{% tab title="Godot C#" %}
**`View(() => ...)`** goes right where the cause is. Each machine runs the lambda once, after the tick has run there,
as it predicts it. With `verified: true`, it runs once the server has confirmed the tick instead.

What the lambda reads of the match is copied at the line it stands on, and it changes nothing of the match. It runs
only once, so anything a machine that joins later must see belongs in a `[View]` method (or `_Process`).

A class with a `View(...)` is `partial`: each lambda becomes a method of a part of the class that is made for you. Your
IDE offers to add the word.

Inside `View(...)`, put visual updates directly in the lambda. Calling an unmarked instance helper on the simulated
identity there gives PCS0543. For example, write `View(verified: true, () => flashes++)` for a `[Local] int flashes`
field. Keep `[Local]` on the field: a plain helper can't take that attribute.
{% endtab %}

{% tab title="Three.js" %}
**`View(() => ...)`** goes right where the cause is. Each machine runs the lambda once, after the tick has run there,
as it predicts it. With `{ verified: true }`, it runs once the server has confirmed the tick instead.

What the lambda reads of the match is copied at the line it stands on, and it changes nothing of the match. It runs
only once, so anything a machine that joins later must see belongs in a `@view` method.
{% endtab %}

{% tab title="Unreal" %}
There is no View lambda in Unreal: C++ can't run one out of a method that only the match runs. Write the lines in a
method marked `VIEW_CALL() UFUNCTION()` and call it where the cause is (see [View calls](#view-calls)), or hear the
event in a local handler. Simulated code that writes `View(...)` is refused, and says so.
{% endtab %}
{% endtabs %}

### A local handler, when this machine hears an event

A local handler hears one of the match's events on this machine, at the moment this machine predicts the tick. A
rollback may take that tick back, so use a local handler to start an effect, not to count something.

A verified handler hears the event once the server has confirmed the tick. Network rollback can't take that
confirmation back, though playing a [recording](../testing/README.md) can deliver the event again.

{% tabs %}
{% tab title="Unity" %}
A local handler is a method marked `[On<T>, Local]`. A verified one is marked `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Godot" %}
Godot's events are signals, connected at the top of `_ready`:

* `Simulated.on(signal, fn)` runs in the match.
* `Simulated.local(signal, fn)` runs on this machine, as it predicts the tick.
* `Simulated.verified(signal, fn)` runs once the server has confirmed it.
{% endtab %}

{% tab title="Godot C#" %}
A local handler is a method marked `[On<T>, Local]`. A verified one is marked `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Three.js" %}
A local handler is a method marked `@on(T) @local`. A verified one is marked `@on(T) @local @verified`.
{% endtab %}

{% tab title="Unreal" %}
A local handler is a method marked `ON(T, Local) UFUNCTION()`. A verified one is marked
`ON(T, Local, Verified) UFUNCTION()`. In a Blueprint, it's an event node such as **On Damage (Local)**, with
**Verified** ticked in its Details (see [Events](events.md#on-this-machine)).
{% endtab %}
{% endtabs %}

### A view method, every frame

A view method runs on this machine every frame, and reads the match's fields as this frame has them. Use it for a
health bar, a panel shown while something is true, or a model's wobble.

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
Mark the method `@view`. It is handed the Three.js model.
{% endtab %}

{% tab title="Unreal" %}
Your view method is the Actor's own `Tick`, as Unreal has it: a simulated Actor ticks already. `BeginPlay` and `EndPlay` are this machine's too. In a Blueprint, **Event Tick**,
**Begin Play** and every other event of Unreal's are this machine's.
{% endtab %}
{% endtabs %}

### A local field, this machine's own

A local field is this machine's: it is never sent, rolled back or checked. Only this machine's code reads and writes
it.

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
Leave out the `UPROPERTY`: `float Flash = 0;`. A `UPROPERTY` of a type the match can't hold (a mesh, a sound, a text
component) is this machine's too. In a Blueprint, a variable ticked **Transient** in its Details is this machine's.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### One GameObject, several entities

**One GameObject shows several entities over a match.** When an entity goes, its object goes to sleep in a pool, and
the next entity of that prefab wakes it again. So `Awake` runs once, `OnEnable` and `OnDisable` run each time, and
`OnDestroy` doesn't run at all until the match stops.

An instance `[Local]` field keeps its value across frames, even when only a `[View]` uses it. After `OnDisable` sees
the departing entity, the pool clears the field to its type's default before the next entity wakes. For example,
`[Local] public List<int> log = new List<int>();` becomes `null`. Reusing the object skips both the field initializer
and `Awake`. In a `[View]` or `[On<Damage>, Local]` handler, write `log ??= new List<int>();` before
`log.Add(d.amount);` so each entity gets its own list.

A plain `MonoBehaviour` beside it on the object keeps what the last entity left. Reset it in `OnEnable`, and let go of
what it made (a material, a mesh, a subscription) in `OnDisable`, which still knows the entity that went.
{% endtab %}
{% endtabs %}

## A line left in the match

In the match's code, a line that reaches the engine's own objects (an animator, a sound, a UI panel, a plain script of
yours) is refused at its line, and the message says where the line can go instead.

{% tabs %}
{% tab title="Unity" %}
The error (PCS0548) says where it goes, with the wrap first among its fixes:

```csharp
[On<Damage>] void Hurt(Damage d)
{
    hp -= d.amount;
    animator.SetTrigger("Hit");   // error: wrap it where it is, View(() => animator.SetTrigger("Hit"));
}                                 // or write it in an [On<Damage>, Local] method that hears Damage, or in a [View]
```

Your IDE's fix wraps it where it stands, and **Make Simulated** wraps such lines when it ports a script (see
[Making your scripts simulated](../unity/making-scripts-simulated.md)). An effect, such as an `Instantiate` of
particles or a sound, is written the same way (see [Effects](effects.md)).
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
The error (PCS0548) says where it goes, with the wrap first among its fixes:

```csharp
[On<Damage>] void Hurt(Damage d)
{
    Hp -= d.Amount;
    Animator.Play("hit");   // error (PCS0548): wrap it where it is, View(() => Animator.Play("hit"));
}                           // or write it in an [On<Damage>, Local] method, or in a [View] / _Process
```
{% endtab %}

{% tab title="Three.js" %}
```ts
@on(Damage) hurt(d: Damage) {
    this.hp -= d.amount;
    hitSound.play();   // refused (PTS0003): write it in View(() => hitSound.play()),
}                      // an @on(Damage) @local method or a @view
```
{% endtab %}

{% tab title="Unreal" %}
The Output Log says it at the line of your C++:

```cpp
void AKnight::Hurt(const FDamage& D)
{
	Hp -= D.Amount;
	HitSound->Play();   // refused: HitSound is this machine's. Play it in a VIEW_CALL() UFUNCTION()
}                       // method and call that here, or in an ON(Damage, Local) UFUNCTION() method, or in Tick
```

Reading a member without `UPROPERTY` is PUE0006, and calling what only Unreal has is PUE0002. A call of `PlaySound`
says to play it in a `VIEW_CALL()` method and call that.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## What a View is handed

What the lambda reads of the match is handed to it: numbers, bools, enums, vectors, rotations and colors, an entity,
text (as the line had it) and your `ScriptableObject` assets.

A line inside the lambda that changes the match is an error. A line that calls the match's code is an error too, and
it says to work the value out on the line before.
{% endtab %}

{% tab title="Godot C#" %}
## What a View is handed

What the lambda reads of the match is handed to it: numbers, bools, enums, vectors, rotations and colors, an entity,
and text (as the line had it).

A line inside the lambda that changes the match is an error. A line that calls the match's code is an error too, and
it says to work the value out on the line before.
{% endtab %}

{% tab title="Three.js" %}
## What a View is handed

What the lambda reads of the match is handed to it: numbers, bools, enums, vectors, rotations and colors, and an
entity.

A line inside the lambda that changes the match is an error. A line that calls the match's code is an error too, and
it says to work the value out on the line before.
{% endtab %}
{% endtabs %}

## View calls

A view call is a View you call by name. Where the match's code calls it, the call works as if it were wrapped in a View
lambda. Write one for an effect that several places start, or for one with more than a line to it.

* Its body is this machine's, as a View's lambda is: it reaches the engine's objects and changes nothing of the match.
* Its arguments are worked out in the match, at the call, and handed to it: numbers, bools, text, enums and vectors. A
  parameter's default is sent where the call leaves it out.
* Called on another simulated object, it runs on that object, on each machine that shows it.
* A static one needs no object: call it from any of the match's code.
* A verified view call waits until the server has confirmed the tick, at every call.
* Called from this machine's own code (a view method, a local handler, a View's lambda), it is a plain call.
* It returns nothing.

{% tabs %}
{% tab title="Unity" %}
Mark the method `[ViewCall]`, or `[ViewCall, Verified]` to wait for the server.

Its class is `partial`, and a class of static ones is `static partial`. Another simulated object isn't an argument it
takes: call the method on that object (`rival.Cheer(0.5f)`), or pass the values of it that the method needs.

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
{% endtab %}

{% tab title="Godot" %}
Register the function with `Simulated.view_call(fn)` in `_ready`, or `Simulated.view_call_verified(fn)` to wait for
the server.

It is local code, so its name starts with `_`, and each parameter has a type. A static one is called by its class,
`Knight._flash(...)`. Another simulated node can be one of its arguments, and a parameter's default is a literal (`1`,
`0.5`, `true`, `"hit"`).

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
{% endtab %}

{% tab title="Godot C#" %}
Mark the method `[ViewCall]`, or `[ViewCall, Verified]` to wait for the server.

Its class is `partial`, and a class of static ones is `static partial`. Another simulated node isn't an argument it
takes: call the method on that node (`Rival.Cheer(0.5f)`), or pass the values of it that the method needs.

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
{% endtab %}

{% tab title="Three.js" %}
Mark the method `@viewCall`, or `@viewCall({ verified: true })` to wait for the server.

Another simulated object can be one of its arguments, and a parameter's default is a literal (`1`, `0.5`, `true`,
`"hit"`).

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
Mark the method `VIEW_CALL() UFUNCTION()`, or `VIEW_CALL(Verified) UFUNCTION()` to wait for the server. The
`UFUNCTION()` lets Unreal find it by its name, and the mark comes first. These come from Cheetah's own tests:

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

- **Parameters**: numbers, `bool`, enums, `FString`, `FVector`, `FVector2D`, `FQuat`, `FRotator`, `FPlayerID` and
  pointers to simulated Actors. A `USTRUCT`, a `TArray`, a `TSubclassOf`, a plain pointer, a returned value or a `T&` it
  changes are refused.
- **An override** carries no mark, or the same one, and plays in the marked method's place.
- **`UFUNCTION(BlueprintImplementableEvent)`** makes it one a Blueprint draws, and C++ needs no body. A simulated graph
  calls a C++ `VIEW_CALL() UFUNCTION(BlueprintCallable)` as it calls any C++ method. A view call of the Blueprint's own
  isn't available yet.
- Its body changes nothing of the match: a write there is refused (PUE0006).
{% endtab %}
{% endtabs %}

## Reacting when a field changes

To run code when a simulated field changes, bind a field-change handler instead of comparing against the previous
value yourself. The handler runs either in the match, or on this machine when it hears the change.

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
{% endtab %}
{% endtabs %}

A field-change handler takes `()`, `(newValue)` or `(oldValue, newValue)`, matching the watched field's type. The
field can hold a number, a boolean, an enum, a vector, a rotation, a color, an entity or a plain struct.

{% tabs %}
{% tab title="Unity" %}
The analyzer checks the field's name and the handler's signature as you type.

### Watching a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with
the same three signatures:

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

* The method is static exactly where the field is. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method is this machine's C#**, on the object that shows the entity: it reaches
  Unity's objects and plain C# (an `Animator`, an `AudioSource`, a UI panel, a plain script).
* **A static `[OnChanged, Local]` method has no object**, so it is compiled with the simulation's code and reaches none
  of them (PCS0510). It changes `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in
  a `[View]` method.
{% endtab %}

{% tab title="Godot C#" %}
The analyzer checks the field's name and the handler's signature as you type.

### Watching a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with
the same three signatures:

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

* The method is static exactly where the field is. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method is this machine's C#**, on the node that shows the entity: it reaches
  Godot's nodes and plain C# (an `AnimationPlayer`, an `AudioStreamPlayer3D`, a `Control`, a plain script).
* **A static `[OnChanged, Local]` method has no object**, so it is compiled with the simulation's code and reaches none
  of them (PCS0510). It changes `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in
  a `[View]` method (or `_Process`).
{% endtab %}
{% endtabs %}

## Smooth corrections on a model you place yourself

When a prediction turns out wrong, the match corrects it. The simulation already smooths those corrections on the
position and rotation of simulated transforms and physics bodies, so if the engine places the model for you, there's
nothing to add. Scale gets ordinary interpolation between ticks.

For a model you place yourself, mark the **match fields** that hold its position and rotation. Say your simulation
tracks the tip of a crane. Here's how to place a visual child called Hook at that tip every frame:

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

Put the markers at the top of `_ready()` in the script that declares the fields, and pass the field name directly.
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

Use a floating-point number or vector for the position, and a quaternion or an angle in radians for the rotation.
Rotations take the shorter arc. A field's name alone has no effect: only the mark counts.

When a prediction is wrong, the match corrects immediately. The next frame keeps the hook where you saw it and eases
out the difference: every 75 ms the remaining error halves. New motion still shows up as usual. Read the marked fields
directly each frame, since adding a smoothing step of your own would make the hook lag. Unmarked floating-point fields
still blend between ticks, but they can jump on a correction.

If you use sharding or a prediction range, a marked 2D or 3D position can also decide where the entity is. The first
eligible position takes priority over the transform, so mark the entity's world position first if you also track a
local offset like the crane tip.

For a teleport, snap the entity in the match. That clears the error and shows the new pose immediately (see
[Teleporting](spawning.md#teleporting)).

{% tabs %}
{% tab title="Unity" %}
Call `entity.Snap()` in the match.

A `[Verified]` component or singleton in a view still blends between confirmed ticks. It never picks up the predicted
view's remaining error.
{% endtab %}

{% tab title="Godot" %}
Call `Simulated.snap(self)` (or `Simulated.snap(other)` / `Simulated.snap(field)`) in the match.
{% endtab %}

{% tab title="Godot C#" %}
Call `Entity.Snap()` in the match.
{% endtab %}

{% tab title="Three.js" %}
Call `this.snap()` (or `entity.snap()`) in the match.
{% endtab %}
{% endtabs %}

## Static views

A static view runs once per matching entity each frame. All its component parameters come from the same entity, and
if one is missing, the view skips that entity. The class the method is written in adds no filter. Keep changes to the
simulation in ticks, commands or simulated events.

{% tabs %}
{% tab title="Unity" %}
`[View] static void Show(Knight knight, PurrRigidbody body)` receives each shown knight that has a body. You can also
take just `PurrRigidbody body` to see every shown body.
{% endtab %}

{% tab title="Godot" %}
On a `SimulatedSystem`, write `static func _process(delta: float, knight: Knight, hp: Health) -> void:` to read each
knight with a `Health` component. You can leave out the frame delta.

To hear a knight's signal from a static system, select it with a typed parameter. The handler receives the signal's
arguments first, then the components of the knight that sent it. The sending node also goes after the signal's
arguments. For example, if a basket emits two integers, a system using `Simulated.on` can receive them alongside two
components with `static func store(a: int, b: int, basket: Basket, apple: Apple, pear: Pear) -> void:`.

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

Use the same selector with `Simulated.on` for match logic, or with `Simulated.verified` for confirmed events. The
compiler reads the selector without calling it or creating a knight.
{% endtab %}

{% tab title="Godot C#" %}
`[View] static void DisplayCrate(Crate crate)` receives each shown crate. Use the script class that extends
`SimulatedRigidBody3D` to read the body. A plain static view takes simulated nodes or `Entity`. To read an optional
`IComponent` struct, use a [native view](../multiplayer/hiding-state.md#predicting-without-a-secret) to copy its
visible fields into local display state.
{% endtab %}

{% tab title="Three.js" %}
`@view static show(knight: Knight, body: Physics3D.Body)` reads every matching entity, even one without a model. Use an
instance `@view` to receive the Three.js model.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Native views and parallel local loops

A plain `[View]` method runs in C# on the main thread. Mark a static view `[View, Native]` to compile it into the
native frame loop instead. There it reads the match and updates `[Local]` fields on threads, with no per-entity C#
overhead:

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

In `[Simulate]`, `Query<TRow>` rows are read-only. Per-entity `[Simulate]` methods (or static methods taking
`ref TComponent`) already run in parallel across entities on their own.
{% endtab %}

{% tab title="Godot C#" %}
## Native views and parallel local loops

A plain `[View]` method runs in C# on the main thread. Mark a static view `[View, Native]` to compile it into the
native frame loop instead. There it reads the match and updates `[Local]` fields on threads, with no per-entity C#
overhead:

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

In `[Simulate]`, `Query<TRow>` rows are read-only. Per-entity `[Simulate]` methods (or static methods taking
`ref TComponent`) already run in parallel across entities on their own.
{% endtab %}
{% endtabs %}

## What a view doesn't do

A view shows things. It doesn't move, switch off or make what the match holds.

{% tabs %}
{% tab title="Unity" %}
This machine's code that moves a simulated object, turns one off or makes one is an error. Move or turn a child that
only shows (a model with nothing simulated on it), or do it in the match's code.

That covers moving a simulated object, turning one off, switching a simulated script off or instantiating a simulated
prefab in a `[View]`, an `[On<T>, Local]` or a `View(...)`. A child that only shows has no simulated script,
`PurrRigidbody` or collider.
{% endtab %}

{% tab title="Godot" %}
`_process`, `Simulated.view(func(): ...)`, and functions given to `Simulated.local(...)` or `Simulated.verified(...)`
are this machine's code. Change the match's fields and nodes' places in simulated handlers (`Simulated.on(...)`),
never there. To move something on screen, move a child that only shows (a mesh with no script).
{% endtab %}

{% tab title="Godot C#" %}
This machine's code that moves a simulated object, turns one off or makes one is an error. Move or turn a child that
only shows (a model with nothing simulated on it), or do it in the match's code.
{% endtab %}

{% tab title="Three.js" %}
This machine's code that moves a simulated object, turns one off or makes one is an error. Move or turn a child that
only shows (a model with nothing simulated on it), or do it in the match's code.
{% endtab %}

{% tab title="Unreal" %}
What `Tick`, `BeginPlay`, a local handler or a `VIEW_CALL()` method writes to the match is refused (PUE0006): a match
field, the Actor's place, or a direct call of a `COMMAND`, `SIMULATE` or `ON` method, or of one that changes the
match. The next frame would undo it. Move a component that only shows (a mesh), change the match in its own code, or
send a [command](commands.md).

The check reads these methods a token at a time, since they may hold any C++: a write through a reference, or through a
function of the engine's, isn't seen. It's undone by the next frame all the same.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Still taken out for you

Until they are settled, two kinds of line stay where you wrote them and are taken out of the match for you:

* A raise of a C# event, a delegate or a `UnityEvent` (`OnChanged?.Invoke(hp)`). Its plain C# listeners hear it on
  each machine once the tick has run (see [C# events, UnityEvents and delegates](events/csharp-events.md)).
* An `Instantiate` whose field the Inspector decides (see [Effects](effects.md#when-the-inspector-decides)).
{% endtab %}
{% endtabs %}

## Next

* [Effects](effects.md): particles and sounds made on each machine once the tick has run.
* [Events](events.md): the match's events, and handlers on this machine.
* [Hiding state from players](../multiplayer/hiding-state.md): what a machine may not see at all.
