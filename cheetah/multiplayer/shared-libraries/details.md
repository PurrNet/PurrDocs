---
description: Keep a library's names up to date in your editor, build it on another computer, and see what it can have.
---

# More about libraries

The usual way is in [Share simulation code between games](../shared-libraries.md).

## Keep the names up to date

Your code editor learns the library's names from files that Cheetah writes when you save the library.

{% tabs %}
{% tab title="Unity" %}
* Let Unity import the library before you write code that calls it.
* To save libraries in another program, keep **Build while editing** on.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Keep the project open in Godot, with the Cheetah plugin on.
{% endtab %}
{% tab title="Three.js" %}
Keep the Vite dev server running. It writes `src/purr.generated.d.ts`.
{% endtab %}
{% tab title="Unreal" %}
The plugin writes a header for each namespace, such as `Combat.purr.h`. Commit these headers. A new type reaches your C++ with Live Coding or a build, like any new header.
{% endtab %}
{% endtabs %}

## Build on another computer

A new copy of the project doesn't have those files yet. Write them before you build:

{% tabs %}
{% tab title="Unity" %}
Run this in the project folder before you open Unity:

```sh
purr unity Assets -o Library/Purr --assets Assets --dev
```
{% endtab %}
{% tab title="Godot" %}
```sh
godot --headless --import
```
{% endtab %}
{% tab title="Godot C#" %}
Run this before the first `dotnet build`:

```sh
godot --headless --import
```
{% endtab %}
{% tab title="Three.js" %}
Run Vite, or the build of your dedicated server, before you run `tsc` alone.
{% endtab %}
{% tab title="Unreal" %}
Unreal's own build writes them. On a computer with no editor, run this first:

```sh
purr unreal --shared <project folder>
```
{% endtab %}
{% endtabs %}

## If a name is missing

* **Fix the library's errors first.** Until it compiles, your editor keeps the last names that worked.
* **Give it a moment.** If a list of names is already open, type one more letter to refresh it.
* **After you rename a function,** the calls to its old name show an error, so you can find and change them.

## Keep the files in one game

`.purr` files also work inside a game, without a library:

{% tabs %}
{% tab title="Unity" %}
Put them anywhere under `Assets`. Unity also finds libraries there, without a line in `purr.packages`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Put them under `res://`, but not in a hidden folder, `addons`, `bin` or `obj`.
{% endtab %}
{% tab title="Three.js" %}
Put them under the project's root, but not in a hidden folder, `node_modules`, `dist`, `build` or the folder your game is built into.
{% endtab %}
{% tab title="Unreal" %}
Put them beside your C++, in a module's folder under `Source`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
A folder with its own `purr.packages` is a library, so add a line for it in your game's file.
{% endtab %}
{% endtabs %}

## What a library can have

* **Structs, enums and functions,** in a namespace. A namespace can be inside another, such as `Combat.Rules`.
* **Fields and parameters** of these types: numbers, booleans, text, vectors, quaternions, players, your own structs and enums, and lists and maps of those.
* **Parameters with a default value,** which a call can leave out.
* **Other libraries.** List them in the library's own `purr.packages`. Your game only lists the ones it uses itself.

Each engine writes names its own way: `CalculateDamage`, `calculate_damage`, `calculateDamage`. So two functions can't have names that differ only in capital letters or underscores. If your language can't use something in a library, the error names it and says what to change.

## Next

* [Share simulation code between games](../shared-libraries.md): use the same code in several games.
