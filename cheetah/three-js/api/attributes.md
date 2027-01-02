---
description: "API reference of Cheetah for the web. What marks a method or a field for the match."
---

# Decorators and helpers

To learn how to use this, read [Simulated scripts](../../simulated-code/simulated-scripts.md), [Commands: changing the match from UI](../../simulated-code/commands.md) or [Showing the match on screen](../../simulated-code/views.md).

## absolute

`@absolute`

On an input's field: while another player's input is late and guessed, the guess keeps this field as it was last, however long it goes on. For where something is or which one (an aim, a weapon chosen): `@absolute at = Vec3.zero`.

{% version range=">=0.57.0" %}
## accumulate

`@accumulate`

On an input's field: each `sim.setInput` adds to it, and the next tick takes the whole sum. For what happened rather than how something is: how far the mouse moved, `@accumulate look = Vec2.zero`, or a tap, `@accumulate jump = false`, which is true if any was. After `setInput` the field is zero (or false) in your object, so add to it in your event handlers and never reset it. A tick whose input is late has zero, and a later one has what it missed, so each is in one tick.
{% endversion %}

## after

`@after`

Runs this method after others in the tick. Give it a method (`Wolf.prototype.move`), a class for all its @simulate methods (`Sheep`), or [`Stages.Tick`](events.md#stages) for every other one. An `@on(X)` method can only be ordered against others for X. Without it, methods run in the order they're written.

## before

`@before`

Runs this method before others in the tick. Takes the same targets as [`@after`](#after).

## command

`@command`

An action the page calls on an entity, like `runner.goTo(at)`. It's sent to the server and runs in the match on every machine. Needs `sender: Sender`, `sender?: Sender` or [`@withOwnership`](#withownership).

## dev

`@dev`

Include this command in development builds and list it in the console.

## dontExtrapolate

`@dontExtrapolate`

On an input's field: while another player's input is late and guessed, the guess has this field at its default from the first tick, so a jump isn't held down for others: `@dontExtrapolate jump = false`.

## local

`@local`

Only on this machine. A `@local` field is never sent, rolled back or hashed. With `@on(...)`, the method runs on this machine when it hears the event: `@on(Hit) @local flash(hit: Hit)`.

## matchResult

`@matchResult`

What the match came to, on one static of a type of your own: who won, the scores, the places. `@matchResult static result: RaceResult = { winner: noPlayer, placements: [] }`

Set or change it on any tick. What it holds when the match finishes is the result, and a replay of the match gives the same one.

## native

`@native`

Compile a synchronous static method, callable without starting a simulation.

## on

`@on`

Runs when the match hears `event`. Static methods can pick entities with component parameters.

## onChanged

`@onChanged`

Runs when `field` changes. Takes `()`, `(newValue)` or `(oldValue, newValue)`. Add [`@local`](#local) to run on this machine only, and [`@verified`](#verified) to wait for the server.

## position

`@position`

Smooths prediction corrections on a number, Vec2 or Vec3 in views. Simulated code still reads the exact value.

{% version range=">=0.52.0" %}
## precision

`@precision`

On an input's [`TrackedTransform`](match.md#trackedtransform): how finely its place is sent, in metres from 0.0001 (what it has without this) to 0.1. Coarser takes less to send, and its turn is rounded more too: `@precision(0.001) leftHand: TrackedTransform = ...`.
{% endversion %}

## rotation

`@rotation`

Smooths corrections on a Quat or an angle in radians in views, turning the short way.

## secret

`@secret`

With [`@command`](#command): keeps it on the server. No other player gets what it was called with, even one who sees its entity. They get its results, of what they can see. In a game that hides nothing it changes nothing.

## simulate

`@simulate`

Runs every tick on every machine, for each matching entity. A static method without component parameters runs once.

## verified

`@verified`

With `@on(...) @local`: waits until the server confirms the event, so it never runs for a wrong prediction. `@on(Died) @local @verified showDeath(d: Died)`

## view

`@view`

Runs every frame on this machine. Instance methods get the entity's model. Static methods get matching components.

## viewCall

`@viewCall`

A View with a name: page code simulated code calls. `@viewCall playHit(amount: i32) { hitSound.play(); }`, called as `this.playHit(3)`, `rival.playHit(1)` or, a static one, `Hud.flash(2)`, runs on each machine after the tick, on that entity's object, with the arguments as that line had them. Page code that calls it runs it at once. `@viewCall({ verified: true })` waits until the server confirms the tick.

## withOwnership

`@withOwnership`

With [`@command`](#command): only the entity's owner may send it.

## worker

`@worker`

Long work off the page's thread, as building a terrain's heights: a `static async` method that returns what it made. Its body is simulated code that has only what it is passed. Calling it starts it in the running game, and a [`@view`](#view) or the page's own code awaits it: `const heights = await Terrain.buildHeights(seed, 32)`. Never part of the match. `@worker({ priority: "background" })` is the priority of every call of it that doesn't say its own.

## defineEntity

`defineEntity<const D extends EntityDefinition>(components: D): DefinedEntity<D>`

Declares an entity made of components: [`Simulated`](match.md#simulated) classes and physics components like [`Physics3D.Body`](physics.md#physics3dbody). Declare it at the top level of a module:

```ts
export const Crate = defineEntity({
    crate: CrateBehavior,
    body: new Physics3D.Body({ type: "dynamic" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(1, 1, 1) }),
});
```

`Crate.spawn({ ... })`, `new CrateBehavior()` and `CrateBehavior.spawn({ ... })` make one in simulated code. Where two or more entities have the class, spawn the one you mean by its name.

## noPlayer

`constant noPlayer`

No player. The owner of an entity that belongs to the server.

## Sender

`type Sender = PlayerID`

The player who sent a command, as its last parameter: `sender: Sender`, or `sender?: Sender` when the page calls it. A command needs either this or [`@withOwnership`](#withownership).
