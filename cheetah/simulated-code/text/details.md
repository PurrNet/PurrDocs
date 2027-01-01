---
description: Look up which text methods work in simulated code, what is different, and what to write instead when you get an error.
---

# What works on text

Look up a method, or an error you got. [Text and numbers](../text.md) has the first examples and the number formats.

## Methods

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Write | Good to know |
|---|---|
| `Contains`, `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf`, `Replace`, `Substring`, `Trim`, `TrimStart`, `TrimEnd` | They compare the exact characters |
| `PadLeft`, `PadRight`, `Insert`, `Remove`, `ToCharArray`, `Split` | `Split` takes no count |
| `string.Join(", ", names)`, `string.Concat(...)` | For an array, a list or a LINQ chain |
| `text[0]`, `text[1..4]`, `text[..^1]`, `new string('-', 5)` | Nothing throws past the end |
| `Equals`, `string.Compare` | With `Ordinal` or `OrdinalIgnoreCase` |
| `ToUpper`, `ToLower` | Only for A to Z: `"é".ToUpper()` stays `"é"` |
| `char.IsDigit`, `IsLetter`, `IsLetterOrDigit`, `IsUpper`, `IsLower`, `IsWhiteSpace` | For every character |
| `int.TryParse`, `float.TryParse`, `Enum.TryParse` | `Parse` gives an error, because nothing can throw in a match |
| `Enum.IsDefined`, `GetName`, `GetNames`, `GetValues` | `GetName` of a number without a name is `""` |
{% endtab %}
{% tab title="Godot" %}
* `length`, `is_empty`, `contains`, `begins_with`, `ends_with`, `find`, `substr`
* `to_upper` and `to_lower`, only for A to Z: `"José".to_upper()` is `JOSé`
* `strip_edges`, `replace`, `split`, `casecmp_to`, `nocasecmp_to`, `to_int`, `to_float`
* `+`, `in`, `<` and `>`

Any other `String` method gives an error (PGD0022). Call it in `_process`.
{% endtab %}
{% tab title="Three.js" %}
* `length`, `includes`, `startsWith`, `endsWith`, `indexOf`
* `slice`, `charAt`, `replaceAll`, `trim`
* `+`, `<`, `<=`, `>` and `>=`

Any other method gives an error (PTS0002). Call it in a `@view`.
{% endtab %}
{% tab title="Unreal" %}
* `Len`, `Contains`, `StartsWith`, `EndsWith`, `Find`, `IsNumeric`, `IsEmpty`
* `Left`, `Right`, `Mid`, `Replace`, `TrimStartAndEnd`, `LeftPad`, `ToUpper`, `ToLower`
* `Split`, `ParseIntoArray`, `Join`, `Appendf`, `+`, `+=`, `FCString::Atoi`

As in Unreal, `==` and the methods that search ignore case unless you pass `ESearchCase::CaseSensitive`.

An `FName` works too: compare it, use it as a `TMap`'s key or send it in a command.
{% endtab %}
{% endtabs %}

## What is different

{% tabs %}
{% tab title="Unity" %}
| You write | In plain C# | In the match |
|---|---|---|
| `0.125.ToString("F2")` on a German machine | `0,13` | `0.13` |
| `$"{alive}"` | `True` | `true` |
| `$"{1e20f}"` | `1E+20` | `100000000000000000000` |
| `$"{color}"` | `RGBA(0.250, 0.500, 1.000, 1.000)` | `RGBA(0.25, 0.5, 1, 1)` |
| `AppendLine` on Windows | Adds `\r\n` | Adds `\n` |
{% endtab %}
{% tab title="Godot C#" %}
| You write | In plain C# | In the match |
|---|---|---|
| `0.125f.ToString("F2")` | `0.12`, or `0,12` on a German machine | `0.13` |
| `$"{alive}"` | `True` | `true` |
| `$"{1e20f}"` | `1E+20` | `100000000000000000000` |
| `$"{color}"` | `(0.25, 0.5, 1, 1)` | `RGBA(0.25, 0.5, 1, 1)` |
| `AppendLine` on Windows | Adds `\r\n` | Adds `\n` |
{% endtab %}
{% tab title="Godot" %}
| You write | In a view | In the match |
|---|---|---|
| `str(3.0)` | `3.0` | `3` |
| `str(Vector2(1, 2.5))` | `(1.0, 2.5)` | `(1, 2.5)` |
| `"%.2f" % 1.005` | `1.00` | `1.01` |
| `"%.2f" % -0.001` | `-0.00` | `0.00` |
{% endtab %}
{% tab title="Three.js" %}
| You write | On the page | In the match |
|---|---|---|
| `(1.45).toFixed(1)` | `1.4` | `1.5` |
| `String(0.00000005)` | `5e-8` | `5E-8` |
| `"🐱".length` | `2` | `1` |
{% endtab %}
{% tab title="Unreal" %}
| You write | In `Tick` | In the match |
|---|---|---|
| `Printf(TEXT("%.1f"), 0.25)` | `0.2` | `0.3` |
| `Printf(TEXT("%.2f"), -0.001)` | `-0.00` | `0.00` |
| `Len()` of an emoji | `2` | `1` |
{% endtab %}
{% endtabs %}

## If you get an error

{% tabs %}
{% tab title="Unity / Godot C#" %}
| You wrote | Write instead |
|---|---|
| `price.ToString("C")` | `$"${price:N2}"` |
| `x.ToString("E2")`, `x.ToString("G3")` | `F2`, or a pattern such as `0.###` |
| `x.ToString("0.0 m")` | `$"{x:0.0} m"` |
| `x.ToString("0%")` | `P0` |
| `x.ToString("#;(#)")` | `x < 0 ? ... : ...` |
| `x.ToString("F12")` for a `float` | `F9` or fewer |
| `new CultureInfo("de-DE")`, `CultureInfo.CurrentCulture` | No culture, or `CultureInfo.InvariantCulture` |
{% endtab %}
{% tab title="Godot" %}
| You wrote | Write instead |
|---|---|
| `format % x`, or `text %= x` | `"%.2f" % x` |
| `"%.12f" % x` | `%.9f` or fewer |
| `"%*d" % [width, x]`, `"%.*f" % [n, x]` | `%5d`, `%.2f` |
| `"%c" % code`, `"%o" % x` | The character itself, `%d` or `%x` |
| `"%8v" % v` | `"(%6.2f, %6.2f)" % [v.x, v.y]` |
| `"%d %d" % hp` | One value for each place |
| `"%s" % cards` for an array | `"%s" % [cards]` |
| A control character other than `\n`, `\r` and `\t` (PGD0029) | Text without it |
{% endtab %}
{% tab title="Three.js" %}
| You wrote | Write instead |
|---|---|
| `x.toFixed(12)`, `x.toFixed(n)` | A number of 9 or less: `x.toFixed(9)` |
| `` `at ${this.position}` `` | `` `at ${p.x}, ${p.y}, ${p.z}` `` |
| `a.localeCompare(b)` | `a < b`, or `names.sort()` |
| `text.replaceAll("-", "[$&]")` | The new text itself. For the characters `$&`, write `$$&` |
| A control character other than `\n`, `\r` and `\t` | Text without it |
{% endtab %}
{% tab title="Unreal" %}
| You wrote | Write instead |
|---|---|
| `FString::Printf(*Format, X)` | `FString::Printf(TEXT("%.2f"), X)` |
| `%e`, `%g`, `%*d` | `%.2f`, `%5d`, `LeftPad(Width)` |
| `%d` for a `float` | `FMath::RoundToInt(X)`, or `%.1f` |
| `FText::AsNumber(X)`, `FText::AsPercent(X)` | `FString::FormatAsNumber(X)`, `FString::Printf(TEXT("%.0f%%"), X * 100)` |
| `Text[0] = 'x'` | `Text = TEXT("x") + Text.Mid(1)` |
{% endtab %}
{% endtabs %}

## Next

* [Text and numbers](../text.md): the number formats, and text on screen.
* [Lists, maps and sets](../collections.md): keep many texts, and sort them.
