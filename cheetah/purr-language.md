---
description: Learn Purr, the language of Cheetah's shared libraries and of matches in your own engine, with a small game and what differs from C#.
---

# The Purr language

Purr is Cheetah's own language. You need it for two things: a [library that several games share](multiplayer/shared-libraries.md), and a match in [your own engine](custom-engine.md). It looks like C#, and it compiles to native code.

{% hint style="info" %}
**You don't need Purr in Unity, Godot, Unreal or Three.js.** There you write your match in C#, GDScript, C++, Blueprints or TypeScript, and Cheetah translates it.
{% endhint %}

## A small game

In this game, players walk with A and D and shoot with Space:

{% code title="game/game.purr" %}
```c
component Player
{
    float speed = 5;
}

component Bullet
{
    float speed = 20;
    float life = 2;
}

scene Main { }

event(PlayerJoined joined) AddPlayer()
{
    Spawn(Player, Transform, Owner { player = joined.player });
}

system Walk(Player player, mut Transform transform, Devices devices,
    Time time)
{
    var keys = devices.keyboard;
    var x = (keys.d.pressed ? 1 : 0) - (keys.a.pressed ? 1 : 0);
    transform.localPosition.x += x * player.speed * time.dt;
}

system Shoot(with Player, Transform transform, Devices devices)
{
    if (devices.keyboard.space.down)
        Spawn(Bullet, transform);
}

system Fly(mut Bullet bullet, mut Transform transform, Time time)
{
    transform.localPosition.z += bullet.speed * time.dt;
    bullet.life -= time.dt;
    if (bullet.life <= 0) this.Destroy();
}
```
{% endcode %}

* **An entity** is an object in the match. It has no code, only components.
* **A component** holds data. `Transform` and `Owner` come with Cheetah.
* **A system** is your code. It runs every tick, once for each entity that has the components in its parameters. `mut` marks the ones it changes, and `this` is the entity.
* **`Devices`** is the input of the player who owns the entity.

Nothing here sends anything. Every machine runs the same systems, and Cheetah predicts and corrects the match for you.

## Check and run it

Download `purr` for your system from [Cheetah's releases](https://github.com/PurrNet/Cheetah/releases). This checks the game without building it:

```sh
purr schedule game
```

An error names the line and what to write instead:

```
game/game.purr:24:5: error: 'transform' is read-only
      = note: declare the parameter as 'mut Transform transform' to write to it
```

`purr run game --script keys.txt` plays it with no window. It presses the keys you list and prints the values you ask for, as in [Run your game without Unity](unity/run-without-unity.md). To see it on screen, build it for [your engine](custom-engine.md).

## What differs from C#

| In C# | In Purr |
| --- | --- |
| A class with fields and methods | A `component` for the data, a `system` for the code |
| `new Health { value = 50 }` | `Health { value = 50 }` |
| `var lives = 3; lives--;` | `mut var lives = 3; lives--;` You can only change what is `mut`, and that includes parameters |
| `ref Health health` | `mut Health health` |
| A reference to an object | An `Entity`. See [other entities](purr-language/details.md#reach-another-entity) |
| `static int score;` | `singleton Score { int points; }`, then `mut Score score` as a parameter |
| `(int)speed` | `int(speed)` |
| `list.Count` | `list.count` |

`if`, `for`, `foreach`, `switch`, `?:`, `$"text {value}"`, enums, structs and generic functions work as you know them.

## Next

* [More about Purr](purr-language/details.md): events, commands, lists, numbers, text, waiting and namespaces.
* [Share simulation code between games](multiplayer/shared-libraries.md): write a library and call it from any engine.
* [Use your own engine](custom-engine.md): run the match, draw it and release it.
