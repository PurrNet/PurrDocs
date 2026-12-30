---
description: The few ideas behind Cheetah in plain words - the match, ticks, prediction and rollback - and why simulated code has rules.
---

# How Cheetah works

You can make a game without reading this page. But a few ideas explain almost everything else in these docs, and each takes a minute.

This video goes through the same ideas. It's made in Unity, but they work the same in every engine:

{% embed url="https://youtu.be/K68FaBjMdlc" when="available" %}

## The match is your shared game

A **match** is one running game: its objects, their fields and its players. Every machine that plays runs its own copy of the same match.

You choose what is in it. A class is **simulated**, which means part of the match, when it extends Cheetah's base class instead of your engine's:

{% tabs %}
{% tab title="Unity" %}
A class that derives from `SimulatedIdentity` instead of `MonoBehaviour`, on a prefab or a scene's object as usual.
{% endtab %}
{% tab title="Godot" %}
A script that extends `SimulatedIdentity` (or one of the simulated bodies) instead of `Node3D`.
{% endtab %}
{% tab title="Godot C#" %}
A class that derives from `SimulatedIdentity` (or one of the simulated Godot body base classes) instead of `Node3D`.
{% endtab %}
{% tab title="Three.js" %}
A class that extends `Simulated`. The page has no scene editor, so your code spawns these entities.
{% endtab %}
{% tab title="Unreal" %}
A C++ class that derives from `ASimulatedActor` instead of `AActor`, or a Blueprint of one, placed in a level or spawned by the match. A part that several Actors share derives from `USimulatedComponent`.
{% endtab %}
{% endtabs %}

Everything else is **local**: it runs only on its own machine, as ordinary code does. The camera, the HUD, menus, sounds and particles are local.

## The match moves in ticks

A **tick** is one fixed step of the match's time. A game often has 30 or 60 ticks a second. On each tick, your simulated code runs once for every object, in the same order on every machine.

Frames are separate. Your engine draws as many as it can, and each frame shows the match blended between its last two ticks. Movement looks smooth even with few ticks a second.

You can change the tick rate in the [match settings](multiplayer/settings.md).

## Same inputs, same result

If two machines start from the same match and get the same inputs, they get exactly the same result. This is called *determinism*, and it's why you never write code to sync a field.

1. Each player's machine reads that player's keys, buttons and sticks once a tick, and sends them.
2. Every machine puts the same inputs into the same code.
3. Every machine arrives at the same world.

Something has to decide the official order of the inputs. That is the **server**, and there are three kinds:

| Server | Who runs it |
|---|---|
| **A host** | One player's machine runs the server and plays at the same time |
| **A dedicated server** | A machine with no player on it |
| **A [Consensus](multiplayer/consensus.md) room** | No player at all. PurrNet's relay runs the clock and gives everyone the same inputs for each tick. This is the default on the relay |

[Ways to connect players](multiplayer/README.md) helps you choose.

## Prediction: your moves show at once

If your machine waited for the server before showing each move, every key press would feel late. So it doesn't wait. It runs the match a little ahead with your own input.

It doesn't have the other players' inputs yet, so it guesses them. Usually the guess is that they keep doing what they were doing.

This is **prediction**. Cheetah does it for the whole match, with the code you already wrote.

## Rollback: fixing a wrong guess

A moment later, the real inputs arrive. If the guess was right, nothing changes. If it was wrong, your machine **rolls back**:

1. It returns to the last tick the server confirmed.
2. It runs the ticks since then again, with the real inputs.

This happens between two frames, so nobody sees the rewind. Cheetah also smooths the correction, so an object slides to its new place and doesn't jump.

Rollback has two effects on the code you write:

* **A tick can run more than once.** That is safe for simulated code, because the match is put back first.
* **Sounds and particles don't belong in simulated code.** They would play again each time a tick is rerun. Put them in a *view*, which [Showing the match on screen](simulated-code/views.md) explains.

## Verified ticks: what really happened

A tick the server has confirmed is **verified**. Nothing can undo it.

This matters when you show something. A hit sound should play at once, even if the hit is sometimes taken back a moment later. A "You win" banner should wait until the tick is verified, because taking it back would look wrong. You can choose for each effect: see [Showing the match on screen](simulated-code/views.md) and [Events](simulated-code/events.md).

## Who can change what

* **Simulated code** changes the match.
* **Local code** can read the match and show it, but can't change it.
* **A command** is how local code asks for a change. When a player clicks a button, it sends a command, and every machine runs that command on the same tick.

Here is how you write each one:

{% tabs %}
{% tab title="Unity" %}
| Concept | How you write it |
|---|---|
| A simulated class | Derives from `SimulatedIdentity` |
| Code that runs every tick | A `[Simulate]` method |
| A local field | A `[Local]` field. A field of one of Unity's objects (an `Animator`, an `AudioSource`) is this machine's too |
| A view | A `[View]` method |
| A view call | `View(() => ...)`, or `View(verified: true, () => ...)` once the tick is verified |
| A command | A `[Command]` method |
{% endtab %}
{% tab title="Godot" %}
| Concept | How you write it |
|---|---|
| A simulated class | A script that extends `SimulatedIdentity` (or a simulated body) |
| Code that runs every tick | A function with `#@simulate` above it |
| A local field | A field whose name starts with `_` |
| A view | `_process` |
| A view call | `Simulated.view(func(): ...)`, or `Simulated.view_verified(func(): ...)` once the tick is verified |
| A command | A function with `#@command @with_ownership` or `#@command @sender` above it |
{% endtab %}
{% tab title="Godot C#" %}
| Concept | How you write it |
|---|---|
| A simulated class | Derives from `SimulatedIdentity` (or a simulated Godot body base class) |
| Code that runs every tick | A `[Simulate]` method |
| A local field | A `[Local]` field. A field of one of Godot's nodes that isn't simulated is this machine's too |
| A view | A `[View]` method (or an unmarked `_Process`) |
| A view call | `View(() => ...)`, or `View(verified: true, () => ...)` once the tick is verified |
| A command | A `[Command]` method |
{% endtab %}
{% tab title="Three.js" %}
| Concept | How you write it |
|---|---|
| A simulated class | Extends `Simulated` |
| Code that runs every tick | A `@simulate` method |
| A local field | A `@local` field |
| A view | A `@view` method |
| A view call | `View(() => ...)`, or `View({ verified: true }, () => ...)` once the tick is verified |
| A command | A `@command` method |
{% endtab %}
{% tab title="Unreal" %}
| Concept | How you write it |
|---|---|
| A simulated class | Derives from `ASimulatedActor` (or is a Blueprint of one) |
| A field of the match | A `UPROPERTY` |
| Code that runs every tick | A `SIMULATE()` method, or a Blueprint graph that begins at **Simulated Tick** |
| A local field | A member without `UPROPERTY`. A `UPROPERTY` of a type the match can't hold, such as a mesh component, is this machine's too |
| A view | `Tick` and `BeginPlay`, which read the match and change nothing of it |
| A view call | A `VIEW_CALL() UFUNCTION()` method that simulated code calls, or `VIEW_CALL(Verified)` once the tick is verified. There is no `View(...)` lambda in C++ |
| A command | A `COMMAND(WithOwnership)` or `COMMAND(WithSender)` method, sent from this machine's code with `SendCommand` |
{% endtab %}
{% endtabs %}

[Simulated scripts](simulated-code/simulated-scripts.md) and [Commands](simulated-code/commands.md) have the details.

## Why simulated code has rules

Simulated code must give the same result on every machine, so it can only read the match and its inputs. These differ between machines, so simulated code can't use them:

* the clock, or the time since the last frame;
* your engine's or language's random numbers (use the [match's own](simulated-code/random.md));
* files, or [data saved on this machine](simulated-code/saved-data.md);
* static or global variables that aren't part of the match;
* engine objects that aren't part of the match, such as an animator or a UI panel;
* the order in which threads finish.

You don't need to memorize this. If you use something the match can't, you get an error at that line before the game starts, with what to write instead. In Unity and Godot C#, your IDE also underlines many of these as you type.

## Good to know

**Joining late.** A player who joins in the middle gets the match as it is now. Events from before they joined don't run on their machine. So show anything that lasts, such as an open door or a score, from a field and not only from the event that changed it.

**Checking for differences.** Every tick, the machines check that their worlds match the server's. If one doesn't, the server sends it the whole world again. This is called a *resync*, and you shouldn't see any. If you do, some simulated code gave two different results: [Find a desync](testing/desync-check.md) shows you the tick and the fields.

**Hiding information.** A game can keep parts of the match from some players, so they can't read them from the game's memory. See [Hide information from players](multiplayer/hiding-state.md).

**Other ways to keep up.** Rollback is the default. You can also delay input and never guess, or predict only what this machine's player owns. See [Prediction](multiplayer/settings.md#prediction).

## Next

* [Your first game](getting-started/your-first-game.md), if you haven't made it yet.
* [Simulated scripts](simulated-code/simulated-scripts.md): what you can write in one.
* [Player input](world/input/README.md): how each player's keys reach the match.
