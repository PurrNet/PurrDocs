---
description: What simulated code is, and the order to read this section's pages in.
---

# Simulated code

Simulated code is the part of your game that belongs to the match. You write it in your engine's own language, as a
simulated class, and every machine runs it the same way: on the same ticks, with the same values. Cheetah predicts it,
rolls it back when a correction arrives, and checks every tick that each machine got the same result. Health, scores,
movement, who owns what, and anything else the players have to agree on lives here.

Everything else stays your ordinary code and runs on this machine alone: the HUD, the camera, sounds, particles,
animation that only looks nice. That code reads the match to show it, and asks the match for changes by sending a
command. The pages of this section explain where that line runs and how the two sides talk to each other.

## Where to start

Read the first four pages in order. Together they cover most of what a small game needs.

1. [Simulated scripts](simulated-scripts.md): which class to extend, what is the match's and what is this machine's,
   what runs each tick, and the types a field may have.
2. [Spawning, owners and finding objects](spawning.md): an object for each player, removing it when they leave,
   owners, finding other objects, parents and teleporting.
3. [Commands and ownership](commands.md): buttons and menus that change the match, and who may send them.
4. [Events](events.md): objects telling each other what happened, the built-in events, and handlers that run on this
   machine.

## Showing the match

5. [What only this machine shows](views.md): animation, sound and UI beside the match, never in it.
6. [Effects](effects.md): particles and sounds made on each machine once the tick has run.

## Time and chance

7. [The match clock, pausing and slow motion](time-scale.md): the match's time, and pausing it on every machine.
8. [Waiting in the match's time](waiting-and-timers.md): waits and timers that agree on every machine.
9. [Random numbers](random.md): random numbers every machine draws alike.

## Data in the match

10. [Lists, maps and sets](collections.md): collections in the match, and what each engine takes.
11. [Text and numbers](text.md): text and numbers written the same on every machine.
12. [Simulated classes under other classes](inheritance.md): abstract and virtual classes, overrides, and finding
    every object of a base class.

{% tabs %}
{% tab title="Unity" %}
[LINQ](../unity/linq.md) covers LINQ over the match's collections.
{% endtab %}
{% tab title="Godot C#" %}
[LINQ](../godot-csharp/linq.md) covers LINQ over the match's collections.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, simulated code is C++ or Blueprint graphs. [Blueprints](../unreal/blueprints.md) covers simulated graphs,
and [Cheetah for Unreal](../unreal/README.md) says what is built for Unreal so far.
{% endtab %}
{% endtabs %}

## Going further

13. [Calling native functions](native-functions.md): calling your own native code from the match.
14. [Long work on another thread](workers.md): starting long work away from the tick and waiting for its result.
15. [Cheats and developer tools](developer-tools.md): inspecting a match and sending development commands from the
    console.
16. [What this machine saved](saved-data.md): a high score or a setting, kept on this machine and out of the match.
