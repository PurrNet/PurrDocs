---
description: Choose how a player's machine keeps up with the match, and what to do when other players overshoot or jump.
---

# Prediction

A player's machine doesn't wait for the others. It guesses what they press, and corrects the match when a guess was wrong. This is called *rollback*, and it's the default. [How Cheetah works](../../how-it-works.md) shows it.

## Choose another way

{% tabs %}
{% tab title="Unity" %}
Set **Prediction** in **Project Settings > PurrNet Cheetah**, under **Match**:

| Value | What you see |
|---|---|
| **Rollback** | Everything reacts right away. When a guess was wrong, it's corrected |
| **Delay** | No guesses and no corrections. Your own input waits until it reached the host |
| **Owned** | Only your own objects and their children react right away. Everything else is shown a moment later, as the host confirmed it |
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set **Project Settings > Cheetah > Prediction**:

| Value | What you see |
|---|---|
| **Rollback** | Everything reacts right away. When a guess was wrong, it's corrected |
| **Delay** | No guesses and no corrections. Your own input waits until it reached the host |
| **Owned** | Only your own objects and their children react right away. Everything else is shown a moment later, as the host confirmed it |
{% endtab %}
{% tab title="Three.js" %}
Set `prediction` in the options of `purr()`, such as `purr({ prediction: "owned" })`:

| Value | What you see |
|---|---|
| `"rollback"` | Everything reacts right away. When a guess was wrong, it's corrected |
| `"delay"` | No guesses and no corrections. Your own input waits until it reached the host |
| `"owned"` | Only your own objects and their children react right away. Everything else is shown a moment later, as the host confirmed it |
{% endtab %}
{% tab title="Unreal" %}
Set **Project Settings > Plugins > PurrNet Cheetah > Prediction**:

| Value | What you see |
|---|---|
| **Rollback** | Everything reacts right away. When a guess was wrong, it's corrected |
| **Delay** | No guesses and no corrections. Your own input waits until it reached the host |
| **Owned** | Only the Actors you own, and those attached to them, react right away. Everything else is shown a moment later, as the host confirmed it |
{% endtab %}
{% endtabs %}

## Other players overshoot when they stop

When another player lets go of a key, your machine doesn't know it yet. It guesses that they still hold it, for up to 0.15 seconds. So they move a little too far and ease back. Your own player never does this.

To have less of it:

{% tabs %}
{% tab title="Unity" %}
* **Show the others a moment later.** Set **Prediction** to **Owned**. They no longer overshoot. A ball that you push then also moves a moment later.
* **Guess less.** Give your own input an [`Extrapolate` method](../../world/input/your-own-input/details.md#write-your-own-guess).
* **Ease back more softly.** Set the [correction smoothing](#make-corrections-softer) to 2. They still move as far.
{% endtab %}
{% tab title="Godot" %}
* **Show the others a moment later.** Set **Prediction** to **Owned**. They no longer overshoot. A ball that you push then also moves a moment later.
* **Guess less.** Mark the movement in [your own input](../../world/input/your-own-input.md#choose-how-each-field-is-sent) with `#@dont_extrapolate`.
* **Ease back more softly.** Set the [correction smoothing](#make-corrections-softer) to 2. They still move as far.
{% endtab %}
{% tab title="Godot C#" %}
* **Show the others a moment later.** Set **Prediction** to **Owned**. They no longer overshoot. A ball that you push then also moves a moment later.
* **Guess less.** Give your own input an [`Extrapolate` method](../../world/input/your-own-input/details.md#write-your-own-guess).
* **Ease back more softly.** Set the [correction smoothing](#make-corrections-softer) to 2. They still move as far.
{% endtab %}
{% tab title="Three.js" %}
* **Show the others a moment later.** Set `prediction` to `"owned"`. They no longer overshoot. A ball that you push then also moves a moment later.
* **Guess less.** Mark the movement in [your own input](../../world/input/your-own-input.md#choose-how-each-field-is-sent) with `@dontExtrapolate`.
* **Ease back more softly.** Set the [correction smoothing](#make-corrections-softer) to 2. They still move as far.
{% endtab %}
{% tab title="Unreal" %}
* **Show the others a moment later.** Set **Prediction** to **Owned**. They no longer overshoot. A ball that you push then also moves a moment later.
* **Guess less.** Mark the movement in [your own input](../../world/input/your-own-input.md#choose-how-each-field-is-sent) with `meta = (DontExtrapolate)`.
* **Ease back more softly.** Set the [correction smoothing](#make-corrections-softer) to 2. They still move as far.
{% endtab %}
{% endtabs %}

## Make corrections softer

The **correction smoothing** says how softly an object moves to its right place after a wrong guess:

* **1**, the default, follows the player's ping.
* **2** takes twice as long.
* **0** jumps there.

It only changes what this player sees, so you can put it in your options menu:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class SmoothingOption : MonoBehaviour
{
    // Your slider calls this
    public void Set(float value) =>
        PurrRunner.current.correctionSmoothing = value;
}
```

To change it for everyone, set **Correction Smoothing** on your runner, under **Advanced Settings**.
{% endtab %}
{% tab title="Godot" %}
{% code title="smoothing_option.gd" %}
```gdscript
extends HSlider


func _ready() -> void:
	value_changed.connect(func(value: float) -> void:
		Purr.correction_smoothing = value)
```
{% endcode %}

To change it for everyone, set **Project Settings > Cheetah > Correction Smoothing**.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="SmoothingOption.cs" %}
```csharp
public partial class SmoothingOption : HSlider
{
    public override void _Ready() =>
        ValueChanged += value => Session.CorrectionSmoothing = (float)value;
}
```
{% endcode %}

To change it for everyone, set **Project Settings > Cheetah > Correction Smoothing**.
{% endtab %}
{% tab title="Three.js" %}
```ts
sim.correctionSmoothing = 2;
```

To change it for everyone, set it when you load the game:

```ts
const sim = await Simulation.load(game, { correctionSmoothing: 2 });
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
GetGameInstance()->GetSubsystem<UPurrMatch>()->SetCorrectionSmoothing(2.f);
```

It's a Blueprint node too. To change it for everyone, set **Project Settings > Plugins > PurrNet Cheetah > Correction Smoothing**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C# / Three.js / Unreal" %}
## Predict only what is near

In a big world, a machine can save time by predicting only what is near its own player. Objects farther away are shown a moment later, as the host confirmed them. This only works with Rollback.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Set **Prediction range** in the same place, in world units. With 0, everything is predicted.
{% endtab %}
{% tab title="Godot C#" %}
Set it [in code](../settings.md#set-them-in-code), in world units:

```csharp
[assembly: Settings(predictionRange = 50)]
```
{% endtab %}
{% tab title="Three.js" %}
Set it in the options of `purr()`, in world units:

```ts
purr({ predictionRange: 50 })
```
{% endtab %}
{% tab title="Unreal" %}
Set **Prediction Range** in the same place, in centimeters. With 0, everything is predicted.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
{% version range=">0.58.0" %}
Players get each other's inputs a moment before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, set `earlyInputs = false` in the [`Settings` line](../settings.md#set-them-in-code).
{% endversion %}
{% endtab %}
{% tab title="Godot" %}
{% version range=">0.58.0" %}
Players get each other's inputs a moment before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, turn off **Project Settings > Cheetah > Early Inputs**.
{% endversion %}
{% endtab %}
{% tab title="Godot C#" %}
{% version range=">0.58.0" %}
Players get each other's inputs a moment before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, set `earlyInputs = false` in the [`Settings` line](../settings.md#set-them-in-code).
{% endversion %}
{% endtab %}
{% tab title="Three.js" %}
{% version range=">0.58.0" %}
Players get each other's inputs a moment before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, pass `earlyInputs: false` to `purr()`.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
{% version range=">0.58.0" %}
Players get each other's inputs a moment before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, turn off **Early Inputs** in the same place.
{% endversion %}
{% endtab %}
{% endtabs %}

## Next

* [How Cheetah works](../../how-it-works.md): see rollback in a small demo.
* [Your own input type](../../world/input/your-own-input.md): change how others' input is guessed.
* [When the game stutters](stutter.md): loading screens, and slow ticks.
