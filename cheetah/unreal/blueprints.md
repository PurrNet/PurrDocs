---
description: Write simulated code in Unreal Blueprints - the simulated event nodes, the Match Command node, Delay, and what a simulated graph can and can't have.
---

# Blueprints

A Blueprint can be part of the match, the same way a C++ class can. Its simulated graphs run once a tick or when the match says an event, on every machine, and its other graphs (Event Tick, Begin Play, a widget's buttons) are this machine's, as always. You can mix the two freely: a Blueprint of a C++ simulated class, a C++ class that spawns a Blueprint, a graph that calls a C++ class's simulated functions.

You don't learn a second way to write the match. When you press Play, the editor writes each simulated graph as the simulated C++ it means, and builds it with the rest of your code, so the same rules hold, and an error is shown on the node that caused it.

## A simulated Blueprint

Make a Blueprint Class whose parent is **Simulated Actor**, or any C++ class that derives from `ASimulatedActor`. For a part several Actors share, such as health, make one whose parent is **Simulated Component**, and add it to an Actor with **Add**.

What's the match's and what's this machine's follows the same idea as in C++:

* **Its variables are the match's.** They start as the Details panel says, and they are the same on every machine, rolled back and checked. A variable you tick **Transient** in its Details is this machine's, and so is one of a type the match can't hold (a mesh, a material, a widget).
* **A graph that begins at a simulated event node is the match's.** Those nodes are listed below.
* **Event Tick, Begin Play and every other event are this machine's.** They read the variables and change nothing in the match: play a sound, set a material, update the HUD.
* **Functions and Custom Events are the match's where a simulated graph calls them**, and this machine's where another graph does.

## The simulated events

Right-click in the Event Graph and look under **Cheetah**:

| Event node | Runs | As C++ has it |
|---|---|---|
| **Simulated Tick** | Each tick, on every machine | `SIMULATE()` |
| **Simulated Tick (With Owner)** | Each tick, with the input of the player who owns the Actor | `SIMULATE(WithOwner)` |
| **On Spawned (Simulated)** | As the Actor comes to be in the match | `ON(Spawned)` |
| **On Destroyed (Simulated)** | As it leaves the match | `ON(Destroyed)` |
| **On Player Joined (Simulated)**, **On Player Left (Simulated)** | When a player joins or leaves, with the player | `ON(PlayerJoined)`, `ON(PlayerLeft)` |
| **On Damage (Simulated)**, for each event of yours | When the match says the event | `ON(Damage)` |
| **On Damage (Local)**, **On Player Joined (Local)**, **On Player Left (Local)** | On this machine, when the match says it | `ON(Damage, Local)` |
| **Simulated Tick (Aim)**, for your own input struct | Each tick, with the input the player's machine set | `SIMULATE(WithOwner) void Tick(const FAim& Input)` |

Here is a graph that fires a bullet when the owner presses Space:

```
Simulated Tick (With Owner) > Branch (Match Was Key Just Pressed: Space Bar)
    True > Match Spawn (Class: Bullet, Location: Get Actor Location) > Set Shooter
```

A child Blueprint's simulated event runs after its parent's, with no call to the parent. Several nodes in one Blueprint that hear the same event run from the topmost down.

## The match's nodes

A simulated graph has variables, math, flow (Branch, Sequence, Select, Switch, loops, Cast), calls to simulated functions, and the match's own nodes:

* **Cheetah > Match**: **Match Delta Time**, **Match Time**, **Match Tick**, **Match Random Integer**, **Match Random Float**, **Match Spawn**, **Match Find All**, **Match Line Trace**, **Match Sphere Trace**, **Match Sphere Overlap Actors** and **Match Box Overlap Actors**. On the Actor itself: **Give Ownership**, **Remove Ownership**, **Is Owner** and **Owner Id**.
* **Cheetah > Input**: **Match Is Key Down**, **Match Was Key Just Pressed**, **Match Was Key Just Released**, **Match Input Axis**, **Match Input Axis 2D**, and for Enhanced Input actions **Match Action Started**, **Match Action Triggered**, **Match Action Completed**, **Match Action Axis**, **Match Action Axis 2D** and **Match Action Axis 3D** ([Input](input.md)).
* **Cheetah > Events**: **Match Send**, **Match Send To** and **Match Command**.
* A **Purr Body**'s own functions, such as **Add Impulse** and **Set Physics Linear Velocity** ([Physics](physics.md)).

**Print String** in a simulated graph logs on each machine.

These nodes are for simulated graphs: called from any other graph, each gives a default value (0, false, nothing) and an error in the Output Log that says it's for simulated code.

## Events

An event of the match is a C++ struct: a `USTRUCT(BlueprintType)` that derives from `FMatchEvent`. Each one gets its own nodes in every Blueprint. For an `FDamage`, those are **On Damage (Simulated)** and **On Damage (Local)**.

```
Match Send To (Target: Other, Event: Make Damage (Amount: 5))
On Damage (Simulated) > Set Health (Health - Amount)
On Damage (Local)     > Play Sound at Location
```

* **Match Send** says an event to every Actor that hears it, and **Match Send To** to one Actor. Wire a **Make** node of the event into either.
* **With Owner** and **Verified** are ticks in the event node's Details. With Owner leaves out Actors no player owns. Verified, on a Local node, waits until the server has confirmed the event, for a score or a kill feed.
* A Local node is this machine's, in Unreal, so it can use every node Unreal has. It changes nothing in the match.

[Events](../simulated-code/events.md) explains events for every engine.

## Commands: the Match Command node

A command is how this machine asks the match for a change: a button press, a menu choice. In a Blueprint, a command is a Custom Event with a **Match Command** node right after it:

```
Custom Event: Restart (Health: Integer) > Match Command > Set Health
On Clicked (Restart Button) > Restart (Target: Hero, Health: 5)
```

* Calling the Custom Event, from any graph or from a widget, only sends it. The nodes after **Match Command** run in the match, on every machine. The node's output pin says **In the match**.
* **Sender** is the node's output: the player who sent it.
* Tick **With Ownership** in the node's Details so that only the Actor's owner may send it. The server drops it from anyone else.
* The Custom Event keeps its parameters in its own Details, and is called as any Custom Event is.
* Calling a C++ class's `COMMAND(WithSender) UFUNCTION(BlueprintCallable)` from a Blueprint sends it too.

A command takes numbers, booleans, enums, text, vectors, rotators, players, simulated Actors, C++ structs of those (except text and arrays), and arrays of all of those except text. Anything else is an error on the node that names the parameter.

### Development commands

Tick **Dev** on the **Match Command** node to include the command only in development matches, and list it in the [console](console.md).

Tick **Dev** and **Local** for a tool that changes only this machine, such as a camera's field of view. The node becomes **Match Command (Dev, Local)**, and its output says **On this machine**: the console runs the Custom Event at once, and nothing is sent to the match. For a local command:

* use a Custom Event that isn't replicated,
* leave **With Ownership** off,
* leave **Sender** disconnected,
* give it only numbers, booleans, enums, strings, vectors or rotations.

Otherwise the node says what to change.

## Waiting: Delay

**Delay**, **Delay Until Next Tick** and **Retriggerable Delay** wait in the match's time, in any simulated graph that an event begins.

* As in Unreal, only what comes after the Delay waits. A Sequence's next pin, a loop's next turn and the rest of the tick go on at once.
* A Delay reached again while it's counting is passed by. A Retriggerable Delay starts over.
* A wire may go back from after a Delay to before it. That's how a graph repeats something, since the match has no timers.
* What nodes before the Delay gave is kept as it was when the Delay was reached.

[Waiting in the match's time](../simulated-code/waiting-and-timers.md) has the rules every engine shares.

## Arrays, maps and sets

A variable that's an Array, a Map or a Set is the match's, and starts as its Details say.

* **Arrays**: Add, Add Unique, Insert, Append Array, Remove Index, Remove Item, Clear, Resize, Swap, Reverse, Shuffle, Set Array Elem, Length, Contains, Find Item, Get, Is Valid Index, Is Empty, Last Index, Make Array and For Each Loop. Shuffle uses the match's random, the same on every machine.
* **Maps**: Add, Remove, Clear, Find, Contains, Keys, Values, Length, Is Empty, Make Map and For Each Loop.
* **Sets**: Add, Add Items, Remove, Remove Items, Clear, Contains Item, To Array, Union, Intersection, Difference, Length, Is Empty, Make Set and For Each Loop.

Maps and sets go in the order their keys were added. They have no places by number, so Get Key Value By Index and Get Last Index are refused: go through one with For Each Loop, or take an array of it with Keys, Values or To Array.

A loop's **Break** (For Loop with Break, For Each Loop with Break) finishes the turn that came to it, starts no other, and runs Completed, as in Unreal.

A function's local array, map or set can start with items when they are numbers, text or enums. For others, fill it with Add or a Make node.

## What a simulated graph can't have

A node the match can't run stops the build. The node shows the error until the next build, and the Output Log names the Blueprint, the graph and the node. Each says what to use instead:

* **Spawn Actor**: use **Match Spawn**, so every machine has the Actor.
* **Timers** (Set Timer by Event and the rest): use Delay, and wire back to it to repeat.
* **Unreal's own random nodes**: each machine would roll its own. Use **Match Random Integer** or **Match Random Float**.
* **Set Input**: it belongs in Event Tick. A simulated graph reads the input from its **Simulated Tick** node.
* **Any function only this machine has** (playing a sound, a widget): set a variable in the simulated graph, and act on it in Event Tick.
* **A call to the parent's event**: the parent's runs by itself, just before.
* **Macros** other than For Loop, For Each Loop (with a Break and without), While Loop and Is Valid, and a graph that leads back to itself. Use a loop node.
* **Equal (Vector)** and **Not Equal (Vector)**, which compare with a tolerance.
* **Random Array Item**, **Identical**, **Filter Array** and **Shuffle** from a stream.
* A **Select** by a number whose Index is wired to a random node, since it would read the Index once for each option. Set a variable first, and wire that.
* A **Cast** to a class that isn't a simulated Actor or one of their simulated components.

{% hint style="info" %}
Not available in Blueprints yet:

* Timelines and timers.
* A Blueprint's own view call, a function of the Blueprint that its simulated graph asks this machine to play. A simulated graph can call a C++ `VIEW_CALL() UFUNCTION(BlueprintCallable)` method instead ([What only this machine shows](../simulated-code/views.md)).
* A graph that overrides a C++ virtual method.
* Enums and structs made in the editor: use C++ ones. An event, too, is a C++ struct.
* A command that takes an array of text, or a struct with text or an array in it.
* A function's local container that starts with vectors, structs or Actors, and a Select that gives a struct other than a vector or a rotator.
* A Blueprint's function called from C++, as C++ doesn't know the Blueprint.
* A Blueprint version of the Arena sample.
{% endhint %}

## Good to know

* Calling a C++ command from a Blueprint before any match has run calls the method on this machine, and changes nothing in the match.
* A Blueprint that doesn't compile stops Play. Open it, fix what its Compiler Results say, and press Play again.
* Compile a Blueprint while Play runs and the match goes on in the new graph, with its Actors and values as they were.
* Two Blueprints with the same name in different folders are fine: each is kept apart by its path.

## Next

* [Input](input.md): the player's keys and Enhanced Input actions in a simulated graph.
* [Commands and ownership](../simulated-code/commands.md): who may send a command, and what happens to one that's refused.
* [The console and dev commands](console.md): running Dev commands from Unreal's console.
