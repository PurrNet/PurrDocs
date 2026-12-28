---
description: Play a sound, start an animation or update the UI from a simulated object.
---

# Showing the match on screen

Sounds, animations and UI are *local*: each machine shows them for its own player, and the match doesn't know about them. You write them in the same class as your simulated code, but you mark them as local.

There are three ways to do it:

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/_2bLbMv1KGA" when="available" %}

| When | Write |
|---|---|
| Once, when something happens | [`View(() => ...)`](#play-something-once) in the simulated method |
| Every frame | A [`[View]`](#update-the-ui-every-frame) method |
| When you hear an event | An [`[On<T>, Local]`](#hear-an-event-on-this-machine) method |
{% endtab %}
{% tab title="Godot" %}
| When | Write |
|---|---|
| Once, when something happens | [`Simulated.view(func(): ...)`](#play-something-once) in the simulated function |
| Every frame | [`_process`](#update-the-ui-every-frame) |
| When you hear a signal | [`Simulated.local(signal, fn)`](#hear-an-event-on-this-machine) |
{% endtab %}
{% tab title="Godot C#" %}
| When | Write |
|---|---|
| Once, when something happens | [`View(() => ...)`](#play-something-once) in the simulated method |
| Every frame | A [`[View]`](#update-the-ui-every-frame) method, or `_Process` |
| When you hear an event | An [`[On<T>, Local]`](#hear-an-event-on-this-machine) method |
{% endtab %}
{% tab title="Three.js" %}
| When | Write |
|---|---|
| Once, when something happens | [`View(() => ...)`](#play-something-once) in the simulated method |
| Every frame | A [`@view`](#update-the-ui-every-frame) method |
| When you hear an event | An [`@on(T) @local`](#hear-an-event-on-this-machine) method |
{% endtab %}
{% tab title="Unreal" %}
| When | Write |
|---|---|
| Once, when something happens | A [`VIEW_CALL()`](#play-something-once) method, called from the simulated method |
| Every frame | [`Tick`](#update-the-ui-every-frame) |
| When you hear an event | An [`ON(T, Local)`](#hear-an-event-on-this-machine) method |
{% endtab %}
{% endtabs %}

## Play something once

Write it right where the cause is. This knight shows that it was hit, when it hears a damage [event](events.md):

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Knight : SimulatedIdentity
{
    public int hp = 10;
    public Animator animator;

    [On<Damage>]
    void Hurt(Damage d)
    {
        hp -= d.amount;
        // Once on each machine, after it has run this tick
        View(() => animator.SetTrigger("Hit"));
    }
}
```

The class must be `partial`.
{% endtab %}
{% tab title="Godot" %}
```gdscript
func _hurt(amount: int) -> void:
	hp -= amount
	# Once on each machine, after it has run this tick
	Simulated.view(func(): ($AnimationPlayer as AnimationPlayer).play("hit"))
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public partial class Knight : SimulatedIdentity
{
    public int Hp = 10;
    [Export] public AnimationPlayer Animator;

    [On<Damage>]
    void Hurt(Damage d)
    {
        Hp -= d.Amount;
        // Once on each machine, after it has run this tick
        View(() => Animator.Play("hit"));
    }
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
export class Knight extends Simulated {
    hp: i32 = 10;

    @on(Damage) hurt(d: Damage) {
        this.hp -= d.amount;
        // Once on each machine, after it has run this tick
        View(() => playHit(this));
    }
}
```

`playHit` is your page's own function.
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Knight.h
ON(Damage) void Hurt(const FDamage& D);

// Once on each machine, after it has run this tick
VIEW_CALL() UFUNCTION() void PlayHit();
```

```cpp
// Knight.cpp
void AKnight::Hurt(const FDamage& D)
{
	Hp -= D.Amount;
	PlayHit();
}

void AKnight::PlayHit() { HitSound->Play(); }
```
{% endtab %}
{% endtabs %}

It can read the match's values, but it can't change them.

### Wait until it is certain

A machine plays it at once, on its own *prediction* of the tick. Now and then a prediction is wrong. For something you can't take back, such as a death sound, wait until the server has confirmed the tick:

{% tabs %}
{% tab title="Unity" %}
```csharp
if (hp <= 0) View(verified: true, () => deathSound.Play());
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
if hp <= 0:
	Simulated.view_verified(func(): ($DeathSound as AudioStreamPlayer3D).play())
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
if (Hp <= 0) View(verified: true, () => DeathSound.Play());
```
{% endtab %}
{% tab title="Three.js" %}
```ts
if (this.hp <= 0) View({ verified: true }, () => deathSound.play());
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
VIEW_CALL(Verified) UFUNCTION() void PlayDeath();
```
{% endtab %}
{% endtabs %}

To spawn explosions or muzzle flashes, see [Effects and sounds](effects.md).

## Update the UI every frame

A *view method* runs every frame and reads the match as it is now. Use it for a health bar, a score or a game-over panel:

{% tabs %}
{% tab title="Unity" %}
```csharp
[View]
void Show() => gameOverPanel.SetActive(hp <= 0);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
func _process(_delta: float) -> void:
	($GameOver as Control).visible = hp <= 0
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[View]
void UpdateGameOver() => GameOverPanel.Visible = Hp <= 0;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@view show() {
    gameOverPanel.hidden = this.hp > 0;
}
```

It can also take the entity's Three.js model: `@view show(model: Object3D)`.
{% endtab %}
{% tab title="Unreal" %}
```cpp
void AKnight::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	if (Hp > 0) Label->SetText(FText::AsNumber(Hp));
}
```

A simulated Actor ticks already, so you don't turn it on. In a Blueprint, use **Event Tick**.
{% endtab %}
{% endtabs %}

A player who joins late sees this too. An effect that played once is over by then.

## Hear an event on this machine

A *local handler* runs when this machine hears one of the match's [events](events.md):

{% tabs %}
{% tab title="Unity" %}
```csharp
[On<Damage>, Local]
void ShowHurt(Damage d) => hitSound.Play();
```

To wait for the server, write `[On<Damage>, Local, Verified]`.
{% endtab %}
{% tab title="Godot" %}
```gdscript
func _ready() -> void:
	Simulated.on(damaged, _hurt)
	Simulated.local(damaged, _show_hurt)
```

`_hurt` changes the match, and `_show_hurt` plays the sound. To wait for the server, use `Simulated.verified(damaged, _show_hurt)`.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[On<Damage>, Local]
void ShowHurt(Damage d) => HitSound.Play();
```

To wait for the server, write `[On<Damage>, Local, Verified]`.
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Damage) @local showHurt(d: Damage) {
    hitSound.play();
}
```

To wait for the server, write `@on(Damage) @local @verified`.
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Knight.h
ON(Damage, Local) UFUNCTION() void ShowHurt(const FDamage& D);

// Knight.cpp
void AKnight::ShowHurt(const FDamage& D) { Flash = 0.25f; }
```

To wait for the server, write `ON(Damage, Local, Verified)`. In a Blueprint, use an event node such as **On Damage (Local)**, and tick **Verified** in its Details to wait.
{% endtab %}
{% endtabs %}

**Counting something?** Wait for the server. A prediction can be undone and played again, and you would count it twice. Playing a [recording](../testing/README.md) sends confirmed events again too.

## Keep a value only on this machine

A fade timer or a smoothed value isn't part of the match. Make it a local field, which is never sent, undone or checked:

{% tabs %}
{% tab title="Unity" %}
```csharp
[Local] public float flash;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Its name starts with _
var _flash := 0.0
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[Local] public float Flash;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@local flash: f32 = 0;
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// No UPROPERTY
float Flash = 0;
```

A `UPROPERTY` the match can't hold, such as a mesh or a sound, is local too. In a Blueprint, tick **Transient** in the variable's Details.
{% endtab %}
{% endtabs %}

## Good to know

* **Local code can't change the match.** It can't move, spawn or turn off a simulated object. To move something only on screen, move a child that only shows, such as a mesh. To change the match from UI, send a [command](commands.md).

{% tabs %}
{% tab title="Unity" %}
* **PCS0548**: simulated code uses an animator, a sound, a UI panel or a plain script. Wrap the line in `View(() => ...)`. Your IDE's fix does it for you.
* **PCS0543**: a `View(...)` calls an unmarked method of the simulated class. Put the lines in the lambda instead.
* **A View can read** numbers, bools, enums, vectors, rotations, colors, text, an entity and your `ScriptableObject` assets. To use the result of a simulated method, work it out on the line before.
* **Raising a C# event or a `UnityEvent`** in simulated code needs no View. See [C# events, UnityEvents and delegates](events/csharp-events.md).
* **A `[Local]` list turns `null`** when its GameObject is used again. See [Reused GameObjects](../unity/reused-gameobjects.md).
{% endtab %}
{% tab title="Godot" %}
* **An error on a line that uses an `AnimationPlayer`, a sound or a control** means it is in simulated code. Put it in `Simulated.view(func(): ...)`.
{% endtab %}
{% tab title="Godot C#" %}
* **PCS0548**: simulated code uses an animation player, a sound, a control or a plain script. Wrap the line in `View(() => ...)`.
* **PCS0543**: a `View(...)` calls an unmarked method of the simulated class. Put the lines in the lambda instead.
* **A View can read** numbers, bools, enums, vectors, rotations, colors, text and an entity. To use the result of a simulated method, work it out on the line before.
{% endtab %}
{% tab title="Three.js" %}
* **PTS0003**: simulated code uses a sound, a model or the page. Wrap the line in `View(() => ...)`.
* **A View can read** numbers, bools, enums, vectors, rotations, colors and an entity. To use the result of a simulated method, work it out on the line before.
{% endtab %}
{% tab title="Unreal" %}
* **PUE0002**: simulated code calls something that only Unreal has. Put it in a `VIEW_CALL()` method.
* **PUE0006**: simulated code reads a member without `UPROPERTY`, or local code changes the match. The check can miss a change through a reference. The next frame undoes it anyway.
* **C++ has no View lambda.** In a Blueprint, use a Custom Event with a **Match View Call** node right after it.
{% endtab %}
{% endtabs %}

## Next

* [Effects and sounds](effects.md): spawn explosions, muzzle flashes and sounds.
* [Reuse an effect](views/reuse-an-effect.md): start the same effect from several places.
* [When a field changes](views/field-changes.md): run code when a value changes.
* [Smooth a model you place yourself](views/smoothing.md): hide the corrections of the server.
* [Show many objects at once](views/one-view-for-many.md): one view for all of them.
