---
description: Keep text in the match, and write numbers into it the same way on every machine.
---

# Text and numbers

Keep text in a simulated field when it is part of the match, such as a player's name or a log. Every machine gets the same characters.

You don't need this for a label. [Write text you only show](#show-text-on-screen) in your UI, from the numbers in the match.

## Write numbers into text

This script writes the lap and its time for a scoreboard:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Lap : SimulatedIdentity
{
    public float seconds;
    public int laps;
    public string board = "";

    [Simulate]
    void Write()
    {
        seconds += Match.deltaTime;
        int minutes = (int)(seconds / 60);
        float rest = seconds - minutes * 60;
        // "Lap 03 01:07.250"
        board = $"Lap {laps:D2} {minutes:00}:{rest:00.000}";
    }
}
```

Use `$"..."`, `ToString("F2")`, `string.Format`, `+` or a `StringBuilder`, as in any script.

| Format | Example | Result |
|---|---|---|
| `F2`: decimals | `3.14159f.ToString("F2")` | `3.14` |
| `N0`: thousands | `1234567.ToString("N0")` | `1,234,567` |
| `P1`: percent | `0.125f.ToString("P1")` | `12.5 %` |
| `D3`: zeros in front | `7.ToString("D3")` | `007` |
| `X4`: hex | `255.ToString("X4")` | `00FF` |
| A pattern of `0`, `#`, `.` and `,` | `7.25f.ToString("00.000")` | `07.250` |
{% endtab %}
{% tab title="Godot" %}
{% code title="lap.gd" %}
```gdscript
class_name Lap
extends SimulatedIdentity

var seconds := 0.0
var laps := 0
var board := ""


#@simulate
func _write(delta: float) -> void:
	seconds += delta
	var minutes := int(seconds / 60.0)
	var rest := seconds - minutes * 60
	# "Lap 03 01:07.250"
	board = "Lap %02d %02d:%06.3f" % [laps, minutes, rest]
```
{% endcode %}

Use `str()`, `+` or a `%` format, as in any script.

| Format | Example | Result |
|---|---|---|
| `%s`: any value | `"%s" % name` | `Ann` |
| `%d`: a whole number | `"%d" % 7.9` | `7` |
| `%.2f`: decimals | `"%.2f" % 3.14159` | `3.14` |
| `%03d`: zeros in front | `"%03d" % 7` | `007` |
| `%+d`: with a sign | `"%+d" % 3` | `+3` |
| `%X`: hex | `"%X" % 255` | `FF` |
| `%.1v`: a vector | `"%.1v" % Vector2(1, 2.5)` | `(1.0, 2.5)` |
| `%%`: a percent sign | `"%d%%" % 40` | `40%` |
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Lap.cs" %}
```csharp
public partial class Lap : SimulatedIdentity
{
    public float Seconds;
    public int Laps;
    public string Board = "";

    [Simulate]
    void Write()
    {
        Seconds += Match.DeltaTime;
        int minutes = (int)(Seconds / 60);
        float rest = Seconds - minutes * 60;
        // "Lap 03 01:07.250"
        Board = $"Lap {Laps:D2} {minutes:00}:{rest:00.000}";
    }
}
```
{% endcode %}

Use `$"..."`, `ToString("F2")`, `string.Format`, `+` or a `StringBuilder`, as in any script.

| Format | Example | Result |
|---|---|---|
| `F2`: decimals | `3.14159f.ToString("F2")` | `3.14` |
| `N0`: thousands | `1234567.ToString("N0")` | `1,234,567` |
| `P1`: percent | `0.125f.ToString("P1")` | `12.5 %` |
| `D3`: zeros in front | `7.ToString("D3")` | `007` |
| `X4`: hex | `255.ToString("X4")` | `00FF` |
| A pattern of `0`, `#`, `.` and `,` | `7.25f.ToString("00.000")` | `07.250` |
{% endtab %}
{% tab title="Three.js" %}
{% code title="lap.ts" %}
```ts
import { Match, simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class Lap extends Simulated {
    seconds = 0;
    laps: i32 = 0;
    board = "";

    @simulate write() {
        this.seconds += Match.deltaTime;
        // "Lap 3 67.250 s"
        this.board = `Lap ${this.laps} ${this.seconds.toFixed(3)} s`;
    }
}
```
{% endcode %}

`x.toFixed(3)` writes up to 9 decimals. Write the number there, not a variable. `${x}` and `String(x)` write as few digits as possible.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Lap.h" %}
```cpp
UCLASS()
class ALap : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() float Seconds = 0;
	UPROPERTY() int32 Laps = 0;
	UPROPERTY() FString Board;

	SIMULATE() void Write()
	{
		Seconds += Match::DeltaTime();
		const int32 Minutes = FMath::FloorToInt(Seconds / 60);
		const float Rest = Seconds - Minutes * 60;
		// "Lap 03 01:07.250"
		Board = FString::Printf(
			TEXT("Lap %02d %02d:%06.3f"), Laps, Minutes, Rest);
	}
};
```
{% endcode %}

| Write | Gives |
|---|---|
| `FString::Printf(TEXT("%03d"), 7)` | `007` |
| `FString::Printf(TEXT("%.2f"), 3.14159f)` | `3.14` |
| `FString::Printf(TEXT("%s"), *Name)` | The text |
| `FString::Printf(TEXT("%d%%"), 40)` | `40%` |
| `FString::FromInt(7)` | `7` |
| `FString::SanitizeFloat(3)` | `3.0` |
| `FString::FormatAsNumber(12000)` | `12,000` |
{% endtab %}
{% endtabs %}

## Show text on screen

A label only needs the numbers. Write its text in your UI, with everything your engine can do:

{% tabs %}
{% tab title="Unity" %}
```csharp
[View]
void Show() => label.text = $"{speed:0} km/h";
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
func _process(_delta: float) -> void:
	$Label.text = "%d km/h" % speed
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[View]
void Show() => Label.Text = $"{Speed:0} km/h";
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@view show(model: Object3D) {
    label.textContent = `${this.speed.toFixed(0)} km/h`;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
void ACar::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Label->SetText(FText::AsNumber(Speed));
}
```
{% endtab %}
{% endtabs %}

## Good to know

* **Decimals always use a point.** Your players' language settings don't change the text of the match.
* **A half rounds away from zero:** `0.125` with two decimals is `0.13`.

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **A `bool` is written `true` or `false`,** and not `True` or `False`.
* **Money and exponents aren't supported.** `ToString("C")` and `ToString("E2")` give an error in simulated code. Use `$"${price:N2}"`.
{% endtab %}
{% tab title="Godot" %}
* **A whole float has no `.0`.** `str(3.0)` is `3` in the match.
* **Write the format in the line,** right before the `%`. A format in a variable gives an error.
{% endtab %}
{% tab title="Three.js" %}
* **`toUpperCase`, `split` and `padStart`** give an error in simulated code (PTS0002). Call them in a `@view`.
{% endtab %}
{% tab title="Unreal" %}
* **Write the format in the call,** as `TEXT("...")`. A format in a variable gives an error.
* **For one of a few choices, use an enum.** An `FName` works too, but the match has to compare its text.
{% endtab %}
{% endtabs %}

## Next

* [What works on text](text/details.md): every method, and what to write when you get an error.
* [Showing the match on screen](views.md): labels, HUDs and effects.
