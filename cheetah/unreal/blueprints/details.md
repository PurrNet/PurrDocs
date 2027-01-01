---
description: The nodes of a simulated Blueprint graph, waiting, arrays and maps, development commands, and what to do about errors.
---

# More about Blueprints

Look things up here. [Blueprints](../blueprints.md) shows the basics.

## Cheetah's nodes

Unreal's own nodes for math, text, flow, Cast, macros, Blueprint Interfaces, Data Tables and Physics Constraints work in simulated graphs. Cheetah adds these:

| Under | Nodes |
|---|---|
| **Cheetah > Match** | **Match Spawn**, **Match Find All**, **Match Finish**, **Match Keep** (keeps an Actor when another level opens) |
| Time | **Match Delta Time**, **Match Time**, **Match Tick**, **Match Set Time Scale** |
| Random | **Match Random Integer**, **Match Random Float** |
| Collision | **Match Line Trace By Channel**, **Match Sphere Overlap Actors** and the other traces and overlaps |
| **Cheetah > Input** | See [Input in Unreal](../input.md#read-input-in-a-blueprint) |
| **Cheetah > Events** | **Match Send**, **Match Send To**, **Match Command**, **Match View Call** |
| On the Actor | **Give Ownership**, **Remove Ownership**, **Owner Id** |

They work only in simulated graphs. Elsewhere they return an empty value and log an error.

## Options of event nodes

Select an event node to see these in its Details:

* **With Owner** skips Actors that no player owns.
* **Verified**, on a Local event, waits until the server has confirmed it. Use it for a score or a kill feed. **Match View Call** has it too.

## Wait with Delay

**Delay**, **Delay Until Next Tick** and **Retriggerable Delay** wait in the match's time. As in Unreal, only the nodes after the Delay wait.

* **To repeat something,** use **Set Timer by Event**, or wire back from after a Delay to before it.
* **A Timeline** works when you wire a simulated event to its **Play**. Turn its **AutoPlay** off.
* **Values from before the Delay** stay as they were. To get the newest one, read a variable after the Delay.

[Timers and waiting](../../simulated-code/waiting-and-timers.md) has the rules for every engine.

## Use a state machine

Wire an enum variable to a **State Machine** node after Simulated Tick. The node has a pin for each state. Tick its **Enter** and **Exit** pins in the Details. See [State machines](../../world/state-machines.md).

## Use arrays, maps and sets

Use Unreal's own nodes:

| Type | Nodes that work |
|---|---|
| Array | All common ones, with For Each Loop, Shuffle, Sort and Filter Array |
| Map | Add, Remove, Clear, Find, Contains, Keys, Values, Length, Is Empty, For Each Loop |
| Set | Add, Remove, Clear, Contains Item, To Array, Length, Is Empty, Union, Intersection, Difference, For Each Loop |

Maps and sets have no item by number. Use For Each Loop, or take an array with Keys, Values or To Array.

## What a command can carry

A command takes numbers, booleans, enums, text, vectors, rotators, players, simulated Actors, structs of those, and arrays of those. An array can't hold text.

Tick **Secret** on the **Match Command** node to send the values only to the server. See [Commands](../../simulated-code/commands.md).

## Development commands

Tick **Dev** on the **Match Command** node to include the command only in development matches, and list it in the [console](../../simulated-code/developer-tools.md).

Tick **Dev** and **Local** for a tool that only changes this machine, such as a camera's field of view. The console then runs the Custom Event right away, and nothing is sent. For a local command:

* use a Custom Event that isn't replicated,
* leave **With Ownership** off and **Sender** unconnected,
* give it only numbers, booleans, enums, strings, vectors or rotations.

## If a node gives an error

The Output Log names the Blueprint, the graph and the node, and says what to use instead.

| Instead of | Use |
|---|---|
| **Spawn Actor** | **Match Spawn** |
| **Random Integer**, **Random Array Item** and Unreal's other random nodes | **Match Random Integer**, **Match Random Float** |
| **Set Global Time Dilation**, **Set Game Paused** | **Match Set Time Scale** |
| **Has Authority**, **Is Server** | Nothing. Every machine runs the graph, so remove the branch |
| **Set Input** in a simulated graph | **Set Input** in Event Tick |
| A sound, a widget or another node that only shows something | A Custom Event with **Match View Call** |
| A call to the parent's event | Nothing. The parent's event already runs first |
| A **Select** by number, wired to a random node | Set a variable first, and wire the variable |
| Reading **Input** after a Delay | Set a variable before the Delay |
| Setting a simulated Actor's variable from a widget, a controller or the level | A [command](../blueprints.md#change-the-match-from-a-button) in that Actor |

## Next

* [Blueprints](../blueprints.md): the basics.
* [Cheats and developer tools](../../simulated-code/developer-tools.md): run Dev commands while you play.
