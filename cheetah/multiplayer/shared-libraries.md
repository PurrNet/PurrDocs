---
description: Write a piece of simulation once as a library, and use it from several games or engines.
---

# Sharing simulation libraries

Sometimes several games share the same rules: a combat formula, an economy, a scoring system. A simulation library
holds those rules once, and every game that adds it gets them, even games made in different engines.

You add the library once, then use its types and functions in your simulated code. The game compiles the library
together with your code, so you don't write any binding scripts, and you keep writing the whole game in your usual
language. Libraries are `.purr` files.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet. Shared simulation libraries haven't been started for Unreal.
{% endhint %}
{% endtab %}
{% endtabs %}

## Add a library

{% tabs %}
{% tab title="Unity" %}
Put loose `.purr` files anywhere under `Assets`. For a library in its own folder, list the folder in
`Assets/purr.packages`. Unity also finds named packages under `Assets` by itself.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Put loose `.purr` files under `res://`, outside hidden folders, `addons`, `bin` and `obj`. List separate packages in
`res://purr.packages`. A folder with its own `purr.packages` is a separate package.
{% endtab %}

{% tab title="Three.js" %}
Put loose `.purr` files under the Vite project root, outside hidden folders, `node_modules`, `dist`, `build` and the
configured output. List separate packages in `purr.packages` at the project root. A folder with its own
`purr.packages` is a separate package.
{% endtab %}
{% endtabs %}

For example, keep a `combat` folder beside your game projects. Its own `purr.packages` starts with `package Combat`.
In each game's manifest, add the path to that folder on a line by itself. Paths start at the folder that contains the
manifest:

{% tabs %}
{% tab title="Unity" %}
From `Assets/purr.packages`, use `../../combat`.
{% endtab %}

{% tab title="Godot / Godot C# / Three.js" %}
From the project root, use `../combat`.
{% endtab %}
{% endtabs %}

A library can list dependencies of its own. You only need to list the libraries your game uses directly.

{% hint style="warning" %}
Only include packages you trust. Packages can include native code.
{% endhint %}

## Use the shared rules

Suppose `Combat` provides a `Stats` value with `health` and `armor` fields, a `CreateStats` function and a
`CalculateDamage` function. A simulated method can create a fighter's stats and apply a hit like this:

{% tabs %}
{% tab title="Unity" %}
```csharp
// At the top of the file
using PurrNet.Cheetah.Game.Combat;

// In a simulated method
Stats stats = Combat.CreateStats(100);
stats.health -= Combat.CalculateDamage(10, stats.armor);
```
{% endtab %}

{% tab title="Godot" %}
```gdscript
var stats: Combat.Stats

func _ready() -> void:
    Simulated.on(tick, _tick)

func _tick(_delta: float) -> void:
    stats = Combat.create_stats(100)
    stats.health -= Combat.calculate_damage(10, stats.armor)
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
// At the top of the file
using PurrNet.Cheetah.Game.Combat;

// In a simulated method
Stats stats = Combat.CreateStats(100);
stats.health -= Combat.CalculateDamage(10, stats.armor);
```
{% endtab %}

{% tab title="Three.js" %}
```ts
stats: Combat.Stats = new Combat.Stats();

@simulate tick() {
    this.stats = Combat.createStats(100);
    this.stats.health -= Combat.calculateDamage(10, this.stats.armor);
}
```
{% endtab %}
{% endtabs %}

Call these helpers from simulated code. Views can read the results.

## Writing a library that travels between engines

* Use named namespaces, structs with plain fields, enums, and free functions that take values.
* Give functions names that stay unique even after their casing changes, since each engine spells names its own way
  (`CalculateDamage`, `calculate_damage`, `calculateDamage`).
* Keep the library independent of any one game, so its declarations can be generated before the game compiles.

## Get completions and errors

Your code editor learns the library's names from declarations generated from it.

{% tabs %}
{% tab title="Unity" %}
Let Unity generate the declarations before you add calls to the library. Keep **Build while editing** enabled for
saves made outside Unity.

If a clean checkout already has calls to the library but lacks the generated package, run
`purr unity Assets -o Library/Purr --assets Assets --once --dev` from the project folder before opening Unity.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Open the project with the Cheetah plugin enabled and the compiler available, and keep the editor open while you edit
libraries. On a build machine, import the project first with `godot --headless --import`.
{% endtab %}

{% tab title="Three.js" %}
Run Vite or the dedicated server builder before you run `tsc` on its own. Keep the Vite dev server running while you
edit: it updates `src/purr.generated.d.ts` for your editor.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
Complete that import before the first `dotnet build`, so the project has `PurrShared.g.cs`.
{% endtab %}
{% endtabs %}

Save the library to refresh the names your editor offers. Allow time for compiling and indexing. If a completion list
is already open, typing another character can refresh it.

Renaming a function leaves the old calls in place, so you can see which lines need updating. If the library has an
error, fix that first: your editor may keep showing the last valid declarations until the library compiles again.
