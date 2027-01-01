---
description: Write simulated code in Unreal Blueprints with simulated events, commands and effects.
---

# Blueprints

A Blueprint can be part of the match, like a C++ class. You can write a whole game in Blueprints, or mix them with C++.

## Make a simulated Blueprint

1. Create a Blueprint Class with **Simulated Actor** as its parent, or your own C++ class that derives from `ASimulatedActor`.
2. Right-click in the Event Graph, and pick an event under **Cheetah**, such as **Simulated Tick (With Owner)**.
3. Build your graph from that event, and press Play.

This graph fires a bullet when the Actor's owner presses Space:

```
Simulated Tick (With Owner)
    > Branch (Match Was Key Just Pressed: Space Bar)
        True > Match Spawn (Class: Bullet, Location: Get Actor Location)
```

For something that several Actors share, such as health, use **Simulated Component** as the parent. Then add it to each Actor in the Components panel.

## Pick the event to start from

The first node of a graph decides where it runs. From a simulated event, the graph is part of the match and runs the same on every machine. From any other event, it only runs on this machine.

| Event | When it runs |
|---|---|
| **Simulated Tick** | Every tick |
| **Simulated Tick (With Owner)** | Every tick, for Actors a player owns. Read [their input](input.md#read-input-in-a-blueprint) here |
| **On Spawned (Simulated)** | When the Actor has spawned |
| **On Destroyed (Simulated)** | When the Actor is destroyed |
| **On Player Joined (Simulated)**, **On Player Left (Simulated)** | When a player joins or leaves |
| **On Health Changed (Simulated)** | When your variable Health changes |
| Event Tick, Begin Play and the others | Unreal's own. They can read the match, not change it. Use them for the HUD, sounds and materials |

Your variables are shared with everyone too. To keep one on this machine only, tick **Transient** in its Details, under Advanced.

A function or a Custom Event runs in the match when a simulated graph calls it.

## Change the match from a button

A widget can't change the match directly. It sends a *command*: a Custom Event with a **Match Command** node right after it.

```
In your Actor:
Custom Event: Restart (Health: Integer) > Match Command > Set Health

In your widget:
On Clicked (Restart Button) > Restart (Target: Hero, Health: 5)
```

* Calling the Custom Event sends it. The nodes after **Match Command** then run in the match, on every machine.
* Tick **With Ownership** in the node's Details if only the Actor's owner may send it.
* The **Sender** pin is the player who sent it.

See [Commands](../simulated-code/commands.md) for more.

## Send an event

An event tells other Actors that something happened. Create a Structure in the Content Browser, such as `S_Damage` with an Amount, or a C++ struct that derives from `FMatchEvent`. Wire its **Make** node into **Match Send To**:

```
Match Send To (Target: Other, Event: Make S_Damage (Amount: 5))
```

The Actor that it reaches reacts with these two events:

```
On S_Damage (Simulated) > Set Health (Health - Amount)
On S_Damage (Local)     > Play Sound at Location
```

**Match Send** sends it to every Actor instead. See [Events](../simulated-code/events.md) for more.

## Play a sound or an effect

From a simulated graph, call a Custom Event that has a **Match View Call** node right after it. The nodes after it run once on each machine, and can use every node Unreal has:

```
Custom Event: Show Hit > Match View Call > Spawn Emitter at Location
```

## Good to know

* **If a node can't run in the match,** Play stops, and the node shows an error with what to use instead. See the [list of common ones](blueprints/details.md#if-a-node-gives-an-error).
* **C++ can call a graph.** Declare the method as a `BlueprintNativeEvent` or a `BlueprintImplementableEvent`.
* **You can compile a Blueprint while you play.** The match goes on with the new graph.
* **A child Blueprint's simulated event** runs after its parent's. You don't have to call the parent.

## Next

* [More about Blueprints](blueprints/details.md): the nodes you can use, waiting, lists and errors.
* [Input in Unreal](input.md): keys and Enhanced Input actions.
* [Physics in Unreal](physics.md): bodies and characters.
