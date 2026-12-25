---
description: Write simulation rules once as a library, and use them in several games or engines.
---

# Share simulation code between games

Put rules that several games share, such as a combat formula or a scoring system, in one *simulation library*. Every game that adds the library can use them, even games made in different engines.

You call the library from your simulated code, in your usual language. The game compiles it together with your code, so you write no binding scripts. Libraries are `.purr` files.

## Add a library

This example shares a folder named `combat`, which sits beside your game projects.

1. In the `combat` folder, make a file named `purr.packages` that starts with `package Combat`. The library's `.purr` files are in the same folder.
2. In each game, open its own `purr.packages` and add the path to the `combat` folder on a line of its own. Paths start at the folder that contains the file:

{% tabs %}
{% tab title="Unity" %}
In `Assets/purr.packages`, write `../../combat`.
{% endtab %}

{% tab title="Godot" %}
In `res://purr.packages`, write `../combat`.
{% endtab %}

{% tab title="Godot C#" %}
In `res://purr.packages`, write `../combat`.
{% endtab %}

{% tab title="Three.js" %}
In `purr.packages` at the project root, write `../combat`.
{% endtab %}
{% tab title="Unreal" %}
In `purr.packages`, beside your `.uproject`, write `../combat`.
{% endtab %}
{% endtabs %}

You only list the libraries your game uses directly. A library can list dependencies of its own.

{% hint style="warning" %}
Only include packages you trust. Packages can include native code.
{% endhint %}

### Keep the files inside one game

You can also put loose `.purr` files in the game's own project:

{% tabs %}
{% tab title="Unity" %}
Put them anywhere under `Assets`. Unity also finds named packages under `Assets` without a list.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Put them under `res://`, outside hidden folders, `addons`, `bin` and `obj`. A folder with its own `purr.packages` is a separate package, so list it in `res://purr.packages`.
{% endtab %}

{% tab title="Three.js" %}
Put them under the Vite project root, outside hidden folders, `node_modules`, `dist`, `build` and the configured output. A folder with its own `purr.packages` is a separate package, so list it in the root's `purr.packages`.
{% endtab %}
{% tab title="Unreal" %}
Put them beside your C++, anywhere in a module's folder under `Source`.
{% endtab %}
{% endtabs %}

## Use the shared rules

Suppose `Combat` provides three things:

* a `Stats` value with `health` and `armor` fields
* a `CreateStats` function
* a `CalculateDamage` function

A simulated method creates a fighter's stats and applies a hit like this:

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
{% tab title="Unreal" %}
```cpp
// At the top of the file
#include "Combat.purr.h"

// In a simulated method
FCombatStats Stats = Combat::CreateStats(100);
Stats.health -= Combat::CalculateDamage(10, Stats.armor);
```

In a Blueprint, the library's structs and enums are types like any other, and each function is a node under the library's name.
{% endtab %}
{% endtabs %}

Call these functions from simulated code. Views can read the results.

## Get completions and errors

Your code editor learns the library's names from declarations that are generated from it.

{% tabs %}
{% tab title="Unity" %}
Let Unity generate the declarations before you add calls to the library. Keep **Build while editing** enabled for saves made outside Unity.
{% endtab %}

{% tab title="Godot" %}
Open the project with the Cheetah plugin enabled and the compiler available. Keep the editor open while you edit libraries.

On a build machine, import the project first with `godot --headless --import`.
{% endtab %}

{% tab title="Godot C#" %}
Open the project with the Cheetah plugin enabled and the compiler available. Keep the editor open while you edit libraries.

On a build machine, import the project first with `godot --headless --import`. Complete that import before the first `dotnet build`, so the project has `PurrShared.g.cs`.
{% endtab %}

{% tab title="Three.js" %}
Keep the Vite dev server running while you edit. It updates `src/purr.generated.d.ts` for your editor. Run Vite or the dedicated server builder before you run `tsc` on its own.
{% endtab %}
{% tab title="Unreal" %}
The plugin writes a header for each namespace, such as `Combat.purr.h`. It does this when you save the library, when you open the editor, and before Unreal's own build.

* Commit these headers with your project.
* New types reach your C++ by Live Coding or a build, as with any new header.
* On a machine with no editor, run `purr unreal --shared <project folder>` before you build.
{% endtab %}
{% endtabs %}

Save the library to refresh the names your editor offers.

## If names are missing or old

* **A new name doesn't show.** Allow time for compiling and indexing. If a completion list is already open, typing another character can refresh it.
* **The library has an error.** Fix that first. Your editor may keep showing the last valid declarations until the library compiles again.
* **You renamed a function.** The old calls stay in place, so you can see which lines need updating.

{% tabs %}
{% tab title="Unity" %}
* **A clean checkout has calls to the library but no generated package.** Before opening Unity, run `purr unity Assets -o Library/Purr --assets Assets --once --dev` from the project folder.
{% endtab %}
{% endtabs %}

## Write a library that works in every engine

* Use named namespaces, structs with plain fields, enums, and free functions that take values.
* Give functions names that stay unique when their casing changes. Each engine spells names its own way: `CalculateDamage`, `calculate_damage`, `calculateDamage`.
* Keep the library independent of any one game, so its declarations can be generated before the game compiles.
