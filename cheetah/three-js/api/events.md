---
description: "API reference of Cheetah for the web. What a match can tell your code, and how to hear it."
---

# Events

To learn how to use this, read [Events](../../simulated-code/events.md).

## Events

`namespace Events`

Built-in events to hear with `@on(Events.X)`.

### Events.Destroyed

`class Events.Destroyed`

The entity is being destroyed.

### Events.EarlySpawned

`class Events.EarlySpawned`

The entity spawned. Others spawned with it may not be ready yet.

### Events.Hidden

`class Events.Hidden`

This machine stopped showing the entity, which wasn't destroyed: a rollback took it back, say. One that is destroyed has [`Events.Destroyed`](#eventsdestroyed) instead, so free in both what [`Events.Shown`](#eventsshown) made. Use it with [`@local`](attributes.md#local).

### Events.PlayerJoined

`class Events.PlayerJoined`

A player joined the match.

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `rejoined: boolean` | Whether they were in this match before. False for somebody new, even one given the number of a player who left. |
{% endversion %}

### Events.PlayerLeft

`class Events.PlayerLeft`

A player left the match.

### Events.Shown

`class Events.Shown`

This machine started showing the entity, because it spawned, this machine joined late or a rollback brought it back. Use it with [`@local`](attributes.md#local): `@on(Events.Shown) @local shown()`.

### Events.Spawned

`class Events.Spawned`

The entity spawned, after `EarlySpawned` ran on everything spawned with it.

### Events.Started

`class Events.Started`

The match started, before any player joined. Needs a static method: `@on(Events.Started) static start()`.

## EventValues

`type EventValues<E> = Partial<{ -readonly [K in keyof E as E[K] extends Function ? never : K]: E[K] }>`

The values to send an event with.

## MatchEvent

`class MatchEvent`

An event in the match. Extend it and add fields for its values. Simulated code sends it with `target.send(Hit, { damage: 2 })` or `Match.send(Hit, { ... })`. Handle it with `@on(Hit)` in the match, or `@on(Hit) @local` to show it on each machine.

## OrderTarget

`type OrderTarget = Function | Stage | (() => Function | Stage)`

A method (`Wolf.prototype.move`), a simulated class (`Sheep`), a stage ([`Stages.Tick`](#stages)), or an arrow that returns one (`() => Ball.prototype.first`). Use an arrow for the same class or one declared later in the file.

## Stage

`interface Stage`

A part of the tick to use with [`@before`](attributes.md#before) and [`@after`](attributes.md#after), like [`Stages.Tick`](#stages).

## Stages

`namespace Stages`

Parts of the tick to use with [`@before`](attributes.md#before) and [`@after`](attributes.md#after).

| Property | What it is |
|---|---|
| `Tick: Stage` | All @simulate methods. `@before(Stages.Tick)` runs before them and `@after(Stages.Tick)` after. |
| `Physics: Stage` | The physics step. `@before(Stages.Physics)` runs before it and `@after(Stages.Physics)` after. |

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `Animation: Stage` | The animators' step, before the physics. `@after(Stages.Animation)` runs once this tick's animation has played. |
{% endversion %}
