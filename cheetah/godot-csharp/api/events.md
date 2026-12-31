---
description: "API reference of Cheetah for Godot C#. What a match can tell your code, and how to hear it."
---

# Events

To learn how to use this, read [Events](../../simulated-code/events.md).

## Events

`static class Events`

Built-in events of the match, handled with `[On<Events.Spawned>]`.

### Events.Destroyed

`struct Events.Destroyed`

Sent to each entity when it is destroyed.

### Events.Disconnected

`struct Events.Disconnected`

This machine left a match, was removed from it, or couldn't join it. Only sent on this machine.

| Property | What it is |
|---|---|
| `DisconnectReason Reason` | Why it left. |
| `string Message` | Why, in words to show the player. "" if there is nothing to add. |

### Events.EarlySpawned

`struct Events.EarlySpawned`

Sent to each entity when it is spawned or its scene loads, before `Spawned`.

### Events.Hidden

`struct Events.Hidden`

Sent when an entity is no longer visible to this machine.

{% version range=">=0.47.0" %}
### Events.Hit

`struct Events.Hit`

Two bodies hit each other faster than 1 meter per second. Sent to both every tick they keep hitting that fast.

| Property | What it is |
|---|---|
| `Node3D Other` | The other body. |
| `Vector3 Point` | Where they hit, in the world. |
| `Vector3 Normal` | The direction this body was pushed. |
| `float Speed` | How fast they approached each other, in meters per second. |
{% endversion %}

{% version range=">=0.47.0" %}
### Events.Hit2D

`struct Events.Hit2D`

Two bodies hit each other faster than 100 pixels per second. Sent to both every tick they keep hitting that fast.

| Property | What it is |
|---|---|
| `Node2D Other` | The other body. |
| `Vector2 Point` | Where they hit, in the world. |
| `Vector2 Normal` | The direction from this body to the other. |
| `float Speed` | How fast they approached each other, in pixels per second. |
{% endversion %}

### Events.JointBroke

`struct Events.JointBroke`

A joint broke, because it was pulled or turned too hard. Sent to both bodies it held together.

| Property | What it is |
|---|---|
| `Joint3D Joint` | The joint. |
| `Node3D Other` | The other body. |
| `Vector3 Force` | The force it held this body with when it broke. |
| `Vector3 Torque` | The torque it held this body with when it broke. |

{% version range=">0.58.0" %}
### Events.LinkReached

`struct Events.LinkReached`

This node's [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) came to where a `NavigationLink3D` on its path begins, and goes over it from here. Its own code may take it across another way, such as by a leap. Like `link_reached`, in the match.

| Property | What it is |
|---|---|
| `Vector3 Position` | Where it is on its path: where the link begins, on the ground. |
| `NavigationPathQueryResult3D.PathSegmentType Type` | Always `Link`. |
| `Node3D Owner` | The link, or the node that [`Navigation.SetLinks`](navigation.md#navigation) gave it. |
| `Vector3 LinkEntryPosition` | Where it goes onto the link: its start, or its end for who goes over it backwards. |
| `Vector3 LinkExitPosition` | Where it leaves the link: its other end. |
{% endversion %}

{% version range=">=0.58.0" %}
### Events.NavigationFinished

`struct Events.NavigationFinished`

This node came to the target of its [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d), or as near as can be walked. Like `navigation_finished`, in the match.
{% endversion %}

### Events.Parted

`struct Events.Parted`

Two bodies stopped touching, or one left an area. Like `body_exited`, in the match.

| Property | What it is |
|---|---|
| `Node3D Other` | The other body or area, or null if it was destroyed. |
| `bool Trigger` | Whether one of the two is an area. |

### Events.Parted2D

`struct Events.Parted2D`

Two bodies stopped touching, or one left an area. Like `body_exited`, in the match.

| Property | What it is |
|---|---|
| `Node2D Other` | The other body or area, or null if it was destroyed. |
| `bool Trigger` | Whether one of the two is an area. |

{% version range=">=0.58.0" %}
### Events.PathChanged

`struct Events.PathChanged`

The path of this node's [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) changed: it was given somewhere to go, or strayed from the way there. Like `path_changed`, in the match.
{% endversion %}

### Events.PlayerJoined

`struct Events.PlayerJoined`

Sent to the match when a player joins.

| Property | What it is |
|---|---|
| `PlayerID Player` | Who joined. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `bool Rejoined` | Whether they were in this match before. False for somebody new, even one given the number of a player who left. |
{% endversion %}

### Events.PlayerLeft

`struct Events.PlayerLeft`

Sent to the match when a player leaves. `Player` is who left.

### Events.Shown

`struct Events.Shown`

Sent when an entity becomes visible to this machine.

### Events.Spawned

`struct Events.Spawned`

Sent to each entity after every `EarlySpawned` handler of the entities spawned with it has run.

{% version range=">=0.58.0" %}
### Events.TargetReached

`struct Events.TargetReached`

This node came as near to the target of its [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) as `TargetDesiredDistance`. Like `target_reached`, in the match.
{% endversion %}

### Events.Touched

`struct Events.Touched`

Two bodies started touching, or one entered an area. Sent to both, once for each pair of their shapes. Like `body_entered`, in the match.

| Property | What it is |
|---|---|
| `Node3D Other` | The other body or area. |
| `bool Trigger` | Whether one of the two is an area. |

### Events.Touched2D

`struct Events.Touched2D`

Two bodies started touching, or one entered an area. Sent to both, once for each pair of their shapes. Like `body_entered`, in the match.

| Property | What it is |
|---|---|
| `Node2D Other` | The other body or area. |
| `bool Trigger` | Whether one of the two is an area. |

{% version range=">0.58.0" %}
### Events.VelocityComputed

`struct Events.VelocityComputed`

How the node of a [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) is to go this tick to hit no other agent, once code has set the agent's `Velocity`. What hears it moves the node, in the same tick. Like `velocity_computed`, in the match.

| Property | What it is |
|---|---|
| `Vector3 SafeVelocity` | The velocity to move by. With `AvoidanceEnabled` off, the one that was set. |
{% endversion %}

{% version range=">=0.58.0" %}
### Events.WaypointReached

`struct Events.WaypointReached`

This node's [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) came near enough to a corner of its path to go for the next. Like `waypoint_reached`, in the match.

| Property | What it is |
|---|---|
| `Vector3 Position` | The corner, on the ground. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `NavigationPathQueryResult3D.PathSegmentType Type` | Whether a `NavigationLink3D` begins there. |
| `Node3D Owner` | That link, or the node that [`Navigation.SetLinks`](navigation.md#navigation) gave it. Null where none begins. |
| `Vector3 LinkEntryPosition` | Where it goes onto that link. Only there where one begins. |
| `Vector3 LinkExitPosition` | Where it leaves the link: its other end. |
{% endversion %}
{% endversion %}

## PurrEvents

`static class PurrEvents`

Hears the match's events in plain C#, for whichever entity they are sent to.

| Method | What it does |
|---|---|
| `void Subscribe<T>(Action<T> handler, bool verified = false)` | Calls `handler` on this machine for each `T` sent. With `verified`, only once it's certain to have happened. Remove it with `Unsubscribe`. |
| `void Unsubscribe<T>(Action<T> handler, bool verified = false)`<br>`void Unsubscribe<T>(Action handler, bool verified = false)` | Stops calling `handler`. Give `verified` as you gave it to `Subscribe`. |
| `void Subscribe<T>(Action handler, bool verified = false)` | Calls `handler` on this machine for each `T` sent, without the event's values. With `verified`, only once it's certain to have happened. |

## IEvent

`interface IEvent`

Marks a struct as an event. Send it with `Send`, and handle it with `[On<T>]`.

## Stages

`enum Stages`

Points in the tick for [`BeforeAttribute`](attributes.md#before) and [`AfterAttribute`](attributes.md#after), like `[Simulate, After(Stages.Physics)]`.

| Value | What it means |
|---|---|
| `Tick` | Every normal `[Simulate]` method. `After(Stages.Tick)` replaces `LateUpdate`. |
| `Physics` | The tick's 3D and 2D physics steps. |

{% version range=">=0.57.0" %}
| Value | What it means |
|---|---|
| `Animation` | The animators' step, before the physics. After it, bones are where this tick's animation has them, and a bone you move there stays moved for the tick. |
{% endversion %}
