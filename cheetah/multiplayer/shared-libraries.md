---
description: Write rules once as a library, and use them in several games, even in different engines.
---

# Share simulation code between games

Put rules that several games use, such as a damage formula, in one library. Each game calls it from its simulated code, in its usual language. The games can even use different engines.

## Write a library

A library is a folder of `.purr` files. They are written in [Purr](../purr-language.md), Cheetah's own language, which looks like C#. Make a folder named `combat` beside your game projects, with these two files:

{% code title="purr.packages" %}
```text
package Combat
```
{% endcode %}

{% code title="combat.purr" %}
```c
namespace Combat;

struct Stats
{
    int health;
    int armor;
}

Stats CreateStats(int health)
{
    return Stats { health = health, armor = 2 };
}

int CalculateDamage(int amount, int armor)
{
    return Math.Max(1, amount - armor);
}
```
{% endcode %}

## Add it to your game

The game has a `purr.packages` file too. Add a line with the path to the library:

{% tabs %}
{% tab title="Unity" %}
{% code title="Assets/purr.packages" %}
```text
../../combat
```
{% endcode %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
{% code title="res://purr.packages" %}
```text
../combat
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="purr.packages, at the project's root" %}
```text
../combat
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="purr.packages, beside your .uproject" %}
```text
../combat
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Only add libraries you trust. They can include native code.
{% endhint %}

## Use it

Call the library's functions from simulated code:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah.Game.Combat;

public class Fighter : SimulatedIdentity
{
    public Stats stats;

    [On<Events.EarlySpawned>]
    void Begin() => stats = Combat.CreateStats(100);

    public void Hit(int amount) =>
        stats.health -= Combat.CalculateDamage(amount, stats.armor);
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
class_name Fighter
extends SimulatedIdentity

var stats: Combat.Stats


#@on(early_spawned)
func begin() -> void:
	stats = Combat.create_stats(100)


func hit(amount: int) -> void:
	stats.health -= Combat.calculate_damage(amount, stats.armor)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
using PurrNet.Cheetah.Game.Combat;

public partial class Fighter : SimulatedIdentity
{
    public Stats Stats;

    [On<Events.EarlySpawned>]
    void Begin() => Stats = Combat.CreateStats(100);

    public void Hit(int amount) =>
        Stats.health -= Combat.CalculateDamage(amount, Stats.armor);
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
export class Fighter extends Simulated {
    stats: Combat.Stats = Combat.createStats(100);

    hit(amount: i32) {
        this.stats.health -=
            Combat.calculateDamage(amount, this.stats.armor);
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
#include "Combat.purr.h"

// In a simulated method
FCombatStats Stats = Combat::CreateStats(100);
Stats.health -= Combat::CalculateDamage(10, Stats.armor);
```

In a Blueprint, the library's structs and enums are ordinary types. Each function is a node under the library's name.
{% endtab %}
{% endtabs %}

Your editor offers the library's names after you save it. If a name is missing, see [More about libraries](shared-libraries/details.md#if-a-name-is-missing).

## Good to know

* **Keep the library independent of any one game.** It can't use a game's own classes.
* **Views can read the results,** but only simulated code can call the functions.
* **You can also keep `.purr` files inside one game,** with no library. See [where they can be](shared-libraries/details.md#keep-the-files-in-one-game).

## Next

* [More about libraries](shared-libraries/details.md): missing names, build machines and what a library can have.
* [Call native functions](../simulated-code/native-functions.md): process a large array fast.
