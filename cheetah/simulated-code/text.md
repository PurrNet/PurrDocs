---
description: Keep text in the match, and write numbers into it the same way on every machine.
---

# Text and numbers

Simulated code (code that is part of the match) can keep text, such as a lap time, a player's name or a log. You write it as you usually do in your language, and every machine gets the same characters.

## Write a lap time

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
This script writes a time such as `01:07.250` and a line for a scoreboard:
{% endtab %}

{% tab title="Three.js / Unreal" %}
This class writes the lap time and a line for a scoreboard:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Lap : SimulatedIdentity
{
    public float seconds;
    public int laps, points;
    public string time = "", board = "";

    [Simulate]
    void Write()
    {
        seconds += Match.deltaTime;
        int minutes = (int)(seconds / 60f);
        time = minutes.ToString("00") + ":" + (seconds - minutes * 60).ToString("00.000");   // "01:07.250"
        board = $"Lap {laps:D2}, {points * 1000:N0} points, {seconds / 90f:P1} of par";  // "Lap 03, 12,000 points, 74.7 % of par"
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="lap.gd" %}
```gdscript
class_name Lap
extends SimulatedIdentity

var seconds := 0.0
var laps := 0
var points := 0
var time := ""
var board := ""


func _ready() -> void:
	Simulated.on(tick, _write)


func _write(delta: float) -> void:
	seconds += delta
	var minutes := int(seconds / 60.0)
	time = "%02d:%06.3f" % [minutes, seconds - minutes * 60]                                 # "01:07.250"
	board = "Lap %02d, %d points, %.1f %% of par" % [laps, points * 1000, seconds / 90.0 * 100.0]  # "Lap 03, 12000 points, 74.7 % of par"
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Lap.cs" %}
```csharp
public partial class Lap : SimulatedIdentity
{
    public float Seconds;
    public int Laps, Points;
    public string Time = "", Board = "";

    [Simulate]
    void Write()
    {
        Seconds += Match.DeltaTime;
        int minutes = (int)(Seconds / 60f);
        Time = minutes.ToString("00") + ":" + (Seconds - minutes * 60).ToString("00.000");   // "01:07.250"
        Board = $"Lap {Laps:D2}, {Points * 1000:N0} points, {Seconds / 90f:P1} of par";  // "Lap 03, 12,000 points, 74.7 % of par"
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { Match, simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class Lap extends Simulated {
    seconds = 0;
    laps: i32 = 0;
    points: i32 = 0;
    time = "";
    board = "";

    @simulate write() {
        this.seconds += Match.deltaTime;
        this.time = `${this.seconds.toFixed(3)} s`;                       // "67.250 s"
        this.board = `Lap ${this.laps}, ${this.points * 1000} points`;    // "Lap 3, 12000 points"
    }
}
```
{% endtab %}

{% tab title="Unreal" %}
```cpp
UCLASS()
class ALap : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() float Seconds = 0;
	UPROPERTY() int32 Laps = 0;
	UPROPERTY() int32 Points = 0;
	UPROPERTY() FString Time;
	UPROPERTY() FString Board;

	SIMULATE() void Write();
};

void ALap::Write()
{
	Seconds += Match::DeltaTime();
	const int32 Minutes = FMath::FloorToInt(Seconds / 60);
	Time = FString::Printf(TEXT("%d min %.3f s"), Minutes, Seconds - Minutes * 60);         // "1 min 7.250 s"
	Board = TEXT("Lap ") + FString::FromInt(Laps) + TEXT(", ") + FString::FromInt(Points * 1000) + TEXT(" points");   // "Lap 3, 12000 points"
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
## Format a number

Use `$"..."`, `string.Format`, `ToString("F2")`, `+` or a `StringBuilder`, as in C#.

| Format | Writes | Example |
|---|---|---|
| `F` and decimals | Fixed decimals (`F` alone is `F2`) | `3.14159f.ToString("F2")` is `3.14` |
| `N` and decimals | `,` between thousands | `1234567.ToString("N0")` is `1,234,567` |
| `P` and decimals | A percent, with a space | `0.125f.ToString("P1")` is `12.5 %` |
| `D` and digits | A whole number with leading zeros | `7.ToString("D3")` is `007` |
| `X`, `x` and digits | A whole number in hex | `255.ToString("X4")` is `00FF` |
| A pattern of `0`, `#`, `.` and `,` | `0` is always a digit, `#` is one only where the number has it, `,` separates thousands | `lapTime.ToString("00.000")` is `07.250`; `"#,##0"` |

These formats work in `ToString`, `$"{x:F2}"`, `string.Format`, `StringBuilder.AppendFormat` and `Debug.LogFormat`.
{% endtab %}

{% tab title="Godot" %}
## Format a number

Use `str()`, `+` or a `%` format, as in GDScript: `"%.2f s" % seconds`, or `"%d / %d" % [hp, most]`. Write the format text right before the `%`, not in a variable.

| Format | Writes | Example |
|---|---|---|
| `%s` | The value as `str()` writes it | `"%s" % name` |
| `%d` | A whole number; a float is cut toward zero | `"%d" % 7.9` is `7` |
| `%f`, `%.2f` | Fixed decimals (`%f` alone is six) | `"%.2f" % 3.14159` is `3.14` |
| `%x`, `%X` | A whole number in hex, with `-` before a negative one | `"%X" % 255` is `FF` |
| `%v`, `%.1v` | A vector's parts, as `%f` writes them | `"%.1v" % Vector2(1, 2.5)` is `(1.0, 2.5)` |
| A width, `0`, `-`, `+` | Spaces (or zeros after the sign) up to the width, on the right with `-`; `+` before a positive number | `"%05.1f" % -2.25` is `-02.3`; `"%+d" % 3` is `+3` |
| `%%` | A `%` | `"%d%%" % 40` is `40%` |
{% endtab %}

{% tab title="Three.js" %}
## Write a number into text

- `${x}`, `String(n)`, `n.toString()` and `+` with text write a number with its fewest digits.
- `x.toFixed(n)` writes `n` decimals, up to 9. Write `n` as a number in the call: `(1.005).toFixed(2)` is `1.01`.
{% endtab %}

{% tab title="Unreal" %}
## Write a number into text

Use an `FString`, with `+`, `+=`, `Len()` and `IsEmpty()`. A number goes into it in two ways:

- `FString::FromInt(N)` writes a whole number.
- `FString::Printf(TEXT("..."), ...)` fills each `%` of the format with the next value.

| Format | Writes |
|---|---|
| `%d` | A whole number |
| `%s` | Text (`*Name`, as in Unreal) |
| `%f`, `%.2f` | A `float`. `%.2f` writes two decimals |
| `%%` | A percent sign |

- Write the format right there in the call, as `TEXT("...")`.
- Give one value for each `%`.
- A width or padding, such as the `02` of `%02d`, isn't written. Add the padding yourself where you need it.
- A `bool` is written as `1` or `0`, as C++ passes it.
{% endtab %}
{% endtabs %}

## Show text on screen

Text you only show, such as a label, has none of this page's limits. Write it in local code (code that runs only on this machine) and use every format your engine has:

{% tabs %}
{% tab title="Unity" %}
```csharp
[View] void Show() => label.text = speed.ToString("E2");      // fine: plain C#
```
{% endtab %}

{% tab title="Godot" %}
```gdscript
func _process(_delta: float) -> void:
	$Label.text = String.num_scientific(speed)               # fine: this machine's
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
[View] void Show() => Label.Text = Speed.ToString("E2");      // fine: plain C#
```
{% endtab %}

{% tab title="Three.js" %}
```ts
@view show(model: Object3D) {
    label.textContent = this.speed.toExponential(2);          // fine: the page's
}
```
{% endtab %}

{% tab title="Unreal" %}
```cpp
void AHero::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Label->SetText(FText::FromString(FString::Printf(TEXT("%s%s  %d"), IsOwner() ? TEXT("you  ") : TEXT(""), ArenaLook::PlayerName(Number), Score)));
}
```

This is the label over each hero in the Arena sample. `Tick` is local code, so it can use all of Unreal's text.
{% endtab %}
{% endtabs %}

See [Showing the match on screen](views.md).

{% tabs %}
{% tab title="Godot" %}
## Use String methods

A `String` in the match has:

- `length`, `is_empty`, `contains`, `begins_with`, `ends_with`, `find`, `substr`
- `to_upper`, `to_lower`, `strip_edges`, `replace`, `split`
- `casecmp_to`, `nocasecmp_to`, `to_int`, `to_float`
- `+`, `in`, `<` and `>`. `<` and `>` compare each character's number in Unicode

Any other `String` method, such as `pad_decimals` or `num_scientific`, gives an error (`PGD0022`). The message says where to move it.
{% endtab %}

{% tab title="Three.js" %}
## Use string methods

A `string` in the match has:

- `length`, `includes`, `startsWith`, `endsWith`, `indexOf`
- `slice`, `charAt`, `replaceAll`, `trim`
- `+`, `<`, `<=`, `>` and `>=`. The last four compare each character's number in Unicode

Any other method, such as `toUpperCase`, `split` or `padStart`, gives an error (`PTS0002`). Call it in a `@view` instead.
{% endtab %}
{% endtabs %}

## Details

Left to each machine, the same number can come out as different text: `0.13` on one, `0,13` on another. In the match, these rules hold everywhere:

- **The decimal point is always `.`**, whatever language the machine is set to.
- **A number with no format** gets the fewest digits that read back as the same number: `0.1`, `2.5`, `3`.
- **A half rounds away from zero** when a format cuts decimals: `0.125` with two decimals is `0.13`.
- **A value that rounds to zero has no minus sign**: `-0.001` with two decimals is `0.00`.

{% tabs %}
{% tab title="Unity / Godot C#" %}
- **Thousands** are always separated by `,`.
- **A bool** is written `true` or `false`, where C# writes `True` or `False`. So a comparison with `"True"` is never equal.
- **`AppendLine`** adds `"\n"` on every machine.
- **`CultureInfo.InvariantCulture`** is allowed and changes nothing.
{% endtab %}

{% tab title="Godot" %}
- **A whole float** is written without `.0`: `str(3.0)` and `"%s" % 3.0` are `3` in the match. Godot writes `3.0`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Rounding

The match rounds as Unity's C# does. It takes a double's first 15 digits (a float's first 7), then rounds a half away from zero. `0.125f.ToString("F2")` is `0.13`, as in the Editor. A .NET 8 program writes `0.12`.

One thing differs from Unity. Without a culture, C# in Unity writes a number in the machine's language: in Unity set to German, `0.125.ToString("F2")` is `0,13`. In the match it is `0.13` everywhere.
{% endtab %}

{% tab title="Godot C#" %}
### Rounding

The match takes a double's first 15 digits (a float's first 7), then rounds a half away from zero. `0.125f.ToString("F2")` is `0.13` in the match. .NET 8 writes `0.12`.

Without a culture, .NET writes a number in the machine's language (`0,13` on a machine set to German). The match writes `0.13` everywhere.
{% endtab %}

{% tab title="Godot" %}
### Rounding

The match takes a float's first 7 digits, then rounds a half away from zero:

- `"%.2f" % 1.005` is `1.01` in the match. Godot keeps a float in 64 bits and writes `1.00`.
- `"%.2f" % -0.001` is `0.00` in the match. Godot writes `-0.00`.
{% endtab %}
{% endtabs %}

## If you get an error

Some formats and methods can't give the same text everywhere, so they give an error in simulated code. The message names the line and says what to write.

{% tabs %}
{% tab title="Unity / Godot C#" %}
| You write | Why | Write instead |
|---|---|---|
| `price.ToString("C")` | Money is written the way the machine's country writes it | `$"${price:N2}"` |
| `x.ToString("E2")`, `x.ToString("G3")` | Text in the match has no exponents | `F2`, or a pattern such as `0.###` |
| `x.ToString("0.0 m")`, `x.ToString("0%")` | Text or a percent sign inside the pattern | `$"{x:0.0} m"`, `P0` or `$"{x * 100:0}%"` |
| `x.ToString("#;(#)")` | Sections for negative numbers | `x < 0 ? ... : ...` |
| `x.ToString("F12")` of a float | A float only has 9 meaningful decimals | `F9` or fewer |
| `x.ToString("N0", new CultureInfo("de-DE"))`, `CultureInfo.CurrentCulture` | Another machine would write other text | No culture, or `CultureInfo.InvariantCulture` |
{% endtab %}

{% tab title="Godot" %}
| You write | Why | Write instead |
|---|---|---|
| `fmt % x`, with the format in a variable; `text %= x` | Its places must be known when the game is built | The format written there: `"%.2f" % x` |
| `"%.12f" % x` | A float only has 9 meaningful decimals | `%.9f` or fewer |
| `"%*d" % [width, x]`, `"%.*f" % [n, x]` | A width or precision given as a value | The number in the format: `%5d`, `%.2f` |
| `"%c" % code`, `"%o" % x` | The match writes no character from its number, and no octal | The character in the format; `%d` or `%x` |
| `"%8v" % v` | A width on a whole vector | Each part: `"(%6.2f, %6.2f)" % [v.x, v.y]` |
| `"%d %d" % hp`, `"%d" % "hp"` | A place with no value, a value with no place, or text given for a number's place | One value of the right kind for each place |
{% endtab %}

{% tab title="Three.js" %}
| You write | Why | Write instead |
|---|---|---|
| `x.toFixed(12)`, `x.toFixed(n)` | A float only has 9 meaningful decimals, and the count must be a constant | `toFixed(9)` or fewer, written there |
| `` `at ${this.position}` `` | A template shows text, numbers and booleans | Its parts: `` `at ${p.x}, ${p.y}, ${p.z}` `` |
| `a.localeCompare(b)` | The order of the machine's language differs between machines | `a < b`, or `names.sort()` |
| A control character other than `\n`, `\r`, `\t` in text | It isn't the same text everywhere | Leave it out |
{% endtab %}

{% tab title="Unreal" %}
| You write | Why | Write instead |
|---|---|---|
| `FString::Printf(Format, X)`, with the format in a variable | Its places must be known when the game is built | The format written there: `FString::Printf(TEXT("%d left"), Hp)` |
| `FString::Printf(TEXT("%d %d"), Hp)` | A place with no value, or a value with no place | One value for each place |
| `FString Text = Hp;` | A number doesn't turn into text by itself | `FString::FromInt(Hp)` or `FString::Printf(TEXT("%d"), Hp)` |
| Another `FString` method (`ToUpper`, `Split`, `SanitizeFloat`) | Simulated code doesn't have it | Call it in `Tick` or a local handler |
{% endtab %}
{% endtabs %}

## Next

- [Lists, maps and sets](collections.md): also how text is sorted.
- [Showing the match on screen](views.md): labels, HUDs and other things that only show.
