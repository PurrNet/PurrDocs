---
description: Write simulated code in Unreal Blueprints - the simulated event nodes, commands, Delay, and what a simulated graph can't have.
---

# Blueprints

A Blueprint can be part of the match, the same way a C++ class can. You write the match's rules as graphs.

## Make a simulated Blueprint

1. Make a Blueprint Class whose parent is **Simulated Actor**, or any C++ class that derives from `ASimulatedActor`.
2. Right-click in the Event Graph and look under **Cheetah** for a simulated event, such as **Simulated Tick (With Owner)**.
3. Build the graph from that node, and press Play.

This graph fires a bullet when the owner presses Space. The *owner* is the player whose input moves this Actor:

```
Simulated Tick (With Owner) > Branch (Match Was Key Just Pressed: Space Bar)
    True > Match Spawn (Class: Bullet, Location: Get Actor Location) > Set Shooter
```

For a part several Actors share, such as health, choose **Simulated Component** as the parent. Add it to an Actor with **Add**.

## What is shared and what is local

A graph's first node decides where it runs. *Simulated* means part of the match, the same on every machine. *Local* means only on this machine.

| In your Blueprint | Simulated or local |
|---|---|
| A graph that begins at a simulated event | Simulated |
| Event Tick, Begin Play and every other event | Local. It reads the variables and changes nothing in the match: play a sound, set a material, update the HUD |
| A variable | Simulated. It starts as the Details panel says |
| A variable you tick **Transient** in its Details | Local |
| A variable the match can't hold (a mesh, a material, a widget) | Local |
| A function or Custom Event | Simulated where a simulated graph calls it, local where another graph does |

Simulated variables are rolled back with the match and checked.

You can mix Blueprints and C++: a Blueprint of a simulated C++ class, a C++ class that spawns a Blueprint, or a graph that calls a C++ class's simulated functions.

## The simulated events

| Event node | Runs | In C++ |
|---|---|---|
| **Simulated Tick** | Each tick (a fixed step of the match's time), on every machine | `SIMULATE()` |
| **Simulated Tick (With Owner)** | Each tick, with the input of the player who owns the Actor | `SIMULATE(WithOwner)` |
| **On Spawned (Simulated)** | As the Actor enters the match | `ON(Spawned)` |
| **On Destroyed (Simulated)** | As it leaves the match | `ON(Destroyed)` |
| **On Player Joined (Simulated)**, **On Player Left (Simulated)** | When a player joins or leaves, with the player | `ON(PlayerJoined)`, `ON(PlayerLeft)` |
| **On Damage (Simulated)**, for each event of yours | When the event is sent in the match | `ON(Damage)` |
| **On Damage (Local)**, **On Player Joined (Local)**, **On Player Left (Local)** | On this machine, when the event is sent | `ON(Damage, Local)` |
| **Simulated Tick (Aim)**, for your own input struct | Each tick, with the input the player's machine set | `SIMULATE(WithOwner) void Tick(const FAim& Input)` |

## The nodes you can use

A simulated graph has variables, math, flow (Branch, Sequence, Select, Switch, loops, Cast), calls to simulated functions, and Cheetah's own nodes:

* **Cheetah > Match**
  * Time and random: **Match Delta Time**, **Match Time**, **Match Tick**, **Match Random Integer**, **Match Random Float**.
  * Actors: **Match Spawn**, **Match Find All**.
  * Collision: **Match Line Trace By Channel**, **Match Sphere Overlap Actors**, **Match Box Overlap Actors**.
* **On the Actor itself**: **Give Ownership**, **Remove Ownership**, **Is Owner** and **Owner Id**.
* **Cheetah > Input** ([Input in Unreal](input.md))
  * Keys: **Match Is Key Down**, **Match Was Key Just Pressed**, **Match Was Key Just Released**, **Match Input Axis**, **Match Input Axis 2D**.
  * Enhanced Input actions: **Match Action Started**, **Match Action Triggered**, **Match Action Completed**, **Match Action Axis**, **Match Action Axis 2D**, **Match Action Axis 3D**.
* **Cheetah > Events**: **Match Send**, **Match Send To** and **Match Command**.
* **A Purr Body's functions**, such as **Add Impulse** and **Set Physics Linear Velocity** ([Physics in Unreal](physics.md)).

**Print String** in a simulated graph logs on each machine.

These nodes work only in simulated graphs. In any other graph, each gives a default value (0, false, nothing) and an error in the Output Log.

## Send and hear events

An event is a C++ struct: a `USTRUCT(BlueprintType)` that derives from `FMatchEvent`. Each one gets its own nodes in every Blueprint. An `FDamage` gives you **On Damage (Simulated)** and **On Damage (Local)**:

```
Match Send To (Target: Other, Event: Make Damage (Amount: 5))
On Damage (Simulated) > Set Health (Health - Amount)
On Damage (Local)     > Play Sound at Location
```

* **Match Send** sends an event to every Actor that hears it. **Match Send To** sends it to one Actor. Wire a **Make** node of the event into either.
* A Local node can use every node Unreal has. It changes nothing in the match.

The event node's Details have two ticks:

* **With Owner** leaves out Actors that no player owns.
* **Verified**, on a Local node, waits until the server has confirmed the event. Use it for a score or a kill feed.

With no C++, make a Structure in the Content Browser. Wire its Make node to **Match Send To**, and hear it with **On S_Struck (Simulated)** or **(Local)**, where `S_Struck` is your Structure's name.

[Events](../simulated-code/events.md) explains events for every engine.

## Play an effect once

To play a sound or an effect from a simulated graph, make a Custom Event with a **Match View Call** node right after it. Call the event from the simulated graph. The nodes after **Match View Call** run once on each machine, and can use every node Unreal has.

To run a graph when a variable changes, use its event: **On Health Changed (Simulated)** or **(Local)**, for a variable called Health.

## Change the match from a button

A *command* is how local code asks the match for a change. In a Blueprint, it is a Custom Event with a **Match Command** node right after it:

```
Custom Event: Restart (Health: Integer) > Match Command > Set Health
On Clicked (Restart Button) > Restart (Target: Hero, Health: 5)
```

* Calling the Custom Event, from any graph or a widget, only sends it. The nodes after **Match Command** run in the match, on every machine. The node's output pin says **In the match**.
* **Sender** is the player who sent it.
* Tick **With Ownership** in the node's Details so that only the Actor's owner may send it. The server drops it from anyone else.

A command takes numbers, booleans, enums, text, vectors, rotators, players and simulated Actors. It also takes C++ structs of those (except text and arrays), and arrays of all of those except text. For anything else, the node shows an error that names the parameter.

You can also send a C++ class's `COMMAND(WithSender) UFUNCTION(BlueprintCallable)` by calling it from a Blueprint.

### Development commands

Tick **Dev** on the **Match Command** node to include the command only in development matches, and list it in the [console](console.md).

Tick **Dev** and **Local** for a tool that changes only this machine, such as a camera's field of view. The node becomes **Match Command (Dev, Local)**, and its output says **On this machine**. The console runs the Custom Event at once, and nothing is sent to the match.

For a local command:

* use a Custom Event that isn't replicated,
* leave **With Ownership** off,
* leave **Sender** disconnected,
* give it only numbers, booleans, enums, strings, vectors or rotations.

Otherwise the node says what to change.

## Wait with Delay

**Delay**, **Delay Until Next Tick** and **Retriggerable Delay** wait in the match's time. They work in any simulated graph that an event begins.

* As in Unreal, only what comes after the Delay waits. A Sequence's next pin, a loop's next turn and the rest of the tick go on at once.
* To repeat something, wire back from after a Delay to before it, or use **Set Timer by Event**.
* **Timers and Timelines** count the match's time too. Leave a Timeline's **AutoPlay** off.
* A Delay reached again while it's counting is ignored. A Retriggerable Delay starts over.
* Values from nodes before the Delay stay as they were when the Delay was reached.

[Timers and waiting](../simulated-code/waiting-and-timers.md) has the rules every engine shares.

## Use arrays, maps and sets

A variable that is an Array, a Map or a Set is simulated, and starts as its Details say.

* **Arrays**: Add, Add Unique, Insert, Append Array, Remove Index, Remove Item, Clear, Resize, Swap, Reverse, Shuffle, Set Array Elem, Length, Contains, Find Item, Get, Is Valid Index, Is Empty, Last Index, Make Array and For Each Loop. Shuffle uses the match's random, the same on every machine.
* **Maps**: Add, Remove, Clear, Find, Contains, Keys, Values, Length, Is Empty, Make Map and For Each Loop.
* **Sets**: Add, Add Items, Remove, Remove Items, Clear, Contains Item, To Array, Union, Intersection, Difference, Length, Is Empty, Make Set and For Each Loop.

Maps and sets go in the order their keys were added. They have no places by number, so Get Key Value By Index and Get Last Index give an error. Use For Each Loop, or take an array with Keys, Values or To Array.

A loop's **Break** works as in Unreal: it finishes the current turn, starts no other, and runs Completed.

A function's local array, map or set can start with items when they are numbers, text or enums. For others, fill it with Add or a Make node.

## If a node gives an error

A node the match can't run stops the build. The node shows the error until the next build. The Output Log names the Blueprint, the graph and the node, and says what to use instead.

| Instead of | Use |
|---|---|
| **Spawn Actor** | **Match Spawn**, so every machine has the Actor |
| **Unreal's own random nodes**, which would roll differently on each machine | **Match Random Integer** or **Match Random Float** |
| **Set Input** | Set it in Event Tick. A simulated graph reads the input from its **Simulated Tick** node |
| **A local function** (playing a sound, a widget) | Set a variable in the simulated graph, and act on it in Event Tick |
| **A call to the parent's event** | Nothing. The parent's event runs first without a call |
| **Other macros**, and a graph that leads back to itself | A loop node. For Loop, For Each Loop (with a Break and without), While Loop and Is Valid work |
| A **Select** by a number whose Index is wired to a random node, which would read the Index once for each option | Set a variable first, and wire that |

These don't work in a simulated graph either:

* **Equal (Vector)** and **Not Equal (Vector)**, which compare with a tolerance.
* **Random Array Item**, **Identical**, **Filter Array** and **Shuffle** from a stream.
* A **Cast** to a class that isn't a simulated Actor or one of their simulated components.

## Details

* When you press Play, the editor turns each simulated graph into simulated C++ and builds it with the rest of your code. The same rules hold for both.
* A child Blueprint's simulated event runs after its parent's. Several nodes in one Blueprint that hear the same event run from the topmost down.
* Calling a C++ command from a Blueprint before any match has run calls the method on this machine, and changes nothing in the match.
* A Blueprint that doesn't compile stops Play. Open it, fix what its Compiler Results say, and press Play again.
* You can compile a Blueprint while Play runs. The match goes on in the new graph, with its Actors and values as they were.
* Two Blueprints with the same name in different folders are fine.

{% hint style="info" %}
Not available in Blueprints yet:

* A command that takes an array of text, or a struct with text or an array in it.
* A function's local container that starts with vectors, structs or Actors, and a Select that gives a struct other than a vector or a rotator.
* A Blueprint version of the Arena sample.

To let C++ call a Blueprint's graph, declare the method in C++ as a `BlueprintNativeEvent` or a `BlueprintImplementableEvent`.
{% endhint %}

## Next

* [Input in Unreal](input.md): the player's keys and Enhanced Input actions in a simulated graph.
* [Commands: changing the match from UI](../simulated-code/commands.md): who may send a command, and what happens to one that's refused.
* [The console and dev commands](console.md): running Dev commands from Unreal's console.
