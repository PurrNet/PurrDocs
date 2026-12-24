---
description: The ideas behind Cheetah - the match, ticks, determinism, prediction, rollback and verified ticks - and why simulated code has rules.
---

# How Cheetah works

You can make a game with Cheetah without knowing how it works inside. But a few ideas explain almost everything you will meet in these docs: why some code runs every tick and some every frame, why a field can be "the match's" or "this machine's", why a sound can play twice, and why the editor refuses certain lines. This page goes through them, without the details. Each section links to the page that has those.

## The match

A *match* is one running game: its objects, their fields, the players in it and the time it has run. Every machine that plays the game runs its own copy of the same match.

The match is made of your *simulated* classes. A class becomes simulated when it extends Cheetah's base class instead of your engine's usual one. Its fields are the match's state, and its simulated methods are the code that changes that state.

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

Everything else in your project is *this machine's* code: the camera, the HUD, menus, sounds, particles. It runs on each machine alone, as ordinary code does.

## Ticks

The match moves in fixed steps called *ticks*. A game might tick 30 or 60 times a second. On each tick, every simulated method marked to run every tick runs once, for every object of its class, in an order that is the same on every machine. The match's delta time is always one tick's length, never the length of the frame you happen to be rendering.

Frames are separate. Your engine still draws as many frames as it can, and this machine's code runs every frame as usual. A frame shows the match between its last two ticks, blended, so objects glide smoothly even at a low tick rate.

How fast the match ticks is one of [a game's settings](multiplayer/settings.md).

## Same inputs, same result

Cheetah's matches are *deterministic*: run the same match from the same start with the same inputs, and you get exactly the same result, on any machine.

That is what lets Cheetah send so little. Machines don't send each other the state of every object. Each player's machine reads that player's input (keys, buttons, sticks) once a tick and sends it. Every machine feeds the same inputs into the same code, and so arrives at the same world. You never write code to sync a field: if it is the match's, it is already the same everywhere.

Something has to decide the official order of inputs and ticks. That is the server:

* In most games one player's machine is the *host*: it runs the server and plays at the same time.
* A *dedicated server* runs the match with no player in it.
* A [Consensus](multiplayer/consensus.md) room, the default on the relay, has no player server at all. Every player is a client, and the relay runs the clock and closes each tick with the same set of inputs for everyone.

[Where a match is played](multiplayer/where-a-match-is-played.md) covers each of these.

## Prediction: your moves show at once

If your machine waited for the server to confirm each tick before showing it, every press would lag by a round trip. So it doesn't wait. Your machine runs the match a little ahead with your own input straight away. For the other players, whose inputs haven't arrived yet, it guesses (usually that they keep doing what they were doing).

This is *prediction*, and Cheetah does it for the whole match. You don't write predicted versions of your code: the simulated code you wrote is what gets predicted.

## Rollback: when a guess was wrong

A moment later the server's confirmed tick arrives, with everyone's real inputs. If the guesses were right, nothing changes. If one was wrong (another player turned when your machine guessed they'd go straight), your machine *rolls back*: it goes back to the last confirmed world, and runs the ticks since then again with the real inputs. This all happens between two frames, so you see the corrected result, not the rewind.

Cheetah smooths the correction on the position and rotation of simulated objects and physics bodies, so a corrected object slides to its new place rather than jumping.

Rollback has consequences for your code, and they are the reason for most of the rules in these docs:

* A tick can run more than once on a machine. Simulated code doesn't mind, because the match is put back before it runs again.
* Code that only shows things (a sound, a particle) must not be inside the match, or it would play again on every rerun. It goes in a *view*, which Cheetah calls once the tick has run on that machine.
* Something shown from a predicted tick can be taken back. A hit sound may play for a hit the server never confirms.

## Verified ticks

A tick the server has confirmed is *verified*. Rollback can't undo it: it is how the match really went.

For most effects, showing them as soon as this machine predicts the tick feels best: the hit sound plays the instant you hit. For something that must only happen once and for real (a death screen, a "you win" banner, an achievement), you can ask for it only once the tick is verified. It shows a little later, but it never has to be taken back. [What only this machine shows](simulated-code/views.md) and [Events](simulated-code/events.md) show both ways.

## Checking that every machine agrees

Every tick, the machines check that their worlds match the server's. If a machine's confirmed tick doesn't match, the server sends it the whole world again and it carries on from there, and the game counts it as a resync.

A resync means some simulated code gave a different result on two machines: something read a value the match doesn't hold. You shouldn't see any. If you do, the desync check runs each tick again on one machine and tells you the tick and the fields that came out differently ([Testing your game](testing/README.md)).

A game can also keep parts of the match from some players, so they can't be cheated out of the game's memory. Then a client holds only what it may see, and the server sends it what changed there ([Hiding state from players](multiplayer/hiding-state.md)).

## The match's and this machine's

Since the match is the same everywhere, each piece of your code is clearly one or the other.

* **The match's fields** are sent, rolled back with the match and checked every tick. Only the match's code changes them.
* **A local field** is this machine's own: never sent, rolled back or checked. Use it for things like an animation timer or a flash counter.
* **A view** runs on this machine every frame and reads the match to show it: a health bar, a model's wobble, a panel shown while something is true.
* **A view call** inside a simulated method runs something once on each machine, after the tick has run there (or once it is verified).
* **Plain scripts** (a HUD, a camera, a menu) read the match and change nothing of it. To change the match, a button sends a **command**: the server picks the tick, runs it with the player who sent it, and every machine runs it on that tick.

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
| Code that runs every tick | A function connected with `Simulated.on(tick, fn)` in `_ready` |
| A local field | A field whose name starts with `_` |
| A view | `_process` |
| A view call | `Simulated.view(func(): ...)`, or `Simulated.view_verified(func(): ...)` once the tick is verified |
| A command | A function connected with `Simulated.command` |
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

[Simulated scripts](simulated-code/simulated-scripts.md) has the whole list, and [Commands and ownership](simulated-code/commands.md) has who may send what.

## Joining late

A player who joins in the middle gets the match as it is at that moment, and plays on from there. Events that happened before they came don't run again on their machine. So anything that lasts (an open door, a score) should be shown from a field, not only from the event that changed it.

## Why simulated code has rules

Determinism holds only if simulated code reads nothing but the match and its inputs. A few things in ordinary code would break that, because they differ from machine to machine:

* the clock, or the frame's delta time;
* random numbers from the engine or the language (the match has [random numbers](simulated-code/random.md) every machine draws alike);
* a static or global variable that isn't the match's, a file, or [something this machine saved](simulated-code/saved-data.md);
* your engine's own objects that the match doesn't hold, such as an animator or a UI panel;
* the order in which threads finish.

Plain code changing the match would break it too, since the other machines would never hear of the change.

You don't need to keep these in your head. Cheetah reads your simulated code when it builds the game, and a line it can't run the same everywhere is refused before Play, at its line, with what to write instead. In Unity and Godot C#, your IDE underlines many of them as you type.

## What you can tune

A game's settings decide how fast the match ticks, how many can play, and how far back physics queries can look. They also decide how clients keep up: by default with rollback, as described above, and in some engines you can choose to delay input until it reaches the server in time and never guess, or to predict only near this player's objects. See [A game's settings](multiplayer/settings.md).

## Read next

* [Your first game](getting-started/your-first-game.md), to see all of this working in about ten minutes.
* [Simulated scripts](simulated-code/simulated-scripts.md): what a simulated class may hold and do.
* [What only this machine shows](simulated-code/views.md): views, view calls and verified effects.
* [Input](world/input/README.md): how each player's input reaches the match, and what late input does.
