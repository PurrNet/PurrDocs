---
description: Show many simulated objects from one place, with one view for all of them.
---

# Show many objects at once

A [view method](../views.md#update-the-ui-every-frame) belongs to one object. To draw a minimap or a list of names, write one view for all of them instead.

{% tabs %}
{% tab title="Unity" %}
Make the view `static`, and take what you want to show as parameters:

```csharp
[View]
static void Show(Knight knight, PurrRigidbody body)
```

It runs every frame, once for each knight that has a body.
{% endtab %}
{% tab title="Godot" %}
On a `SimulatedSystem`, make `_process` static, and take what you want to show as parameters:

```gdscript
static func _process(delta: float, knight: Knight, hp: Health) -> void:
```

It runs every frame, once for each knight that has a `Health` component. You can leave out `delta`.
{% endtab %}
{% tab title="Godot C#" %}
Make the view `static`, and take what you want to show as a parameter:

```csharp
[View]
static void DisplayCrate(Crate crate)
```

It runs every frame, once for each crate. To read the body, use your script class that extends `SimulatedRigidBody3D`.
{% endtab %}
{% tab title="Three.js" %}
Make the view `static`, and take what you want to show as parameters:

```ts
@view static show(knight: Knight, body: Physics3D.Body)
```

It runs every frame, once for each knight that has a body, even one without a model. To receive the Three.js model, use a `@view` that isn't static.
{% endtab %}
{% tab title="Unreal" %}
Loop over them in any `Tick`, a HUD or a subsystem:

```cpp
for (TActorIterator<AKnight> It(GetWorld()); It; ++It)
```

It finds each knight this machine shows. For thousands of them, `UPurrMatch::CopyTo` reads one field of them all in one call. In a Blueprint, use **Copy Match Field**.
{% endtab %}
{% endtabs %}

Like any view, it can't change the match.

{% tabs %}
{% tab title="Unity" %}
## Run it on several threads

For thousands of objects, mark a static view `[View, Native]`. It runs as native code on several threads, reads the match and updates `[Local]` fields:

```csharp
[View, Native]
static void Fade(Query<FighterRow> fighters)
{
    foreach (ref var f in fighters.Parallel())
        f.fighter.flash = Mathf.Max(0, f.fighter.flash - 0.1f);
}
```

`FighterRow` is a [query](../many-objects.md) row. In `[Simulate]` methods its rows are read-only.
{% endtab %}
{% tab title="Godot" %}
## Hear a signal of all of them

Pick the signal with a typed parameter. This hears every knight:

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

The handler gets the signal's arguments first, then the node that sent it. `Simulated.on` and `Simulated.verified` take the same.
{% endtab %}
{% tab title="Godot C#" %}
## Run it on several threads

For thousands of objects, mark a static view `[View, Native]`. It runs as native code on several threads, reads the match and updates `[Local]` fields:

```csharp
[View, Native]
static void Fade(Query<FighterRow> fighters)
{
    foreach (ref var f in fighters.Parallel())
        f.Fighter.Flash = Mathf.Max(0, f.Fighter.Flash - 0.1f);
}
```

`FighterRow` is a [query](../many-objects.md) row. In `[Simulate]` methods its rows are read-only.
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](../views.md): the view of one object.
* [Hiding state from players](../../multiplayer/hiding-state.md): keep secrets a machine must not see.
