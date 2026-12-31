---
description: "API reference of Cheetah for Unity. What marks a method or a field for the match."
---

# Attributes

To learn how to use this, read [Simulated scripts](../../simulated-code/simulated-scripts.md), [Commands: changing the match from UI](../../simulated-code/commands.md) or [Showing the match on screen](../../simulated-code/views.md).

## Absolute

`[Absolute]`

On an input's field: keeps its last value for as long as another player's input is late. Use it for where something is or which one is picked, like an aim or a chosen weapon. Without it, the field goes back to its default after a moment, as if the player let go.

{% version range=">=0.57.0" %}
## Accumulate

`[Accumulate]`

An input's field that adds up what each `SetInput` gives it, until a tick takes it: `[Accumulate] public Vector2 recoil;` or `[Accumulate] public bool jump;`. The next tick has the whole sum, or true where any said so, and the tick after it has 0 or false again. So give `SetInput` what is new in this frame, and keep no sum of your own. A tick whose input is late has 0, and a later one has what it missed: each is in one tick.
{% endversion %}

## After

`[After(object what)]`

Runs this method after the named one, like `[After(nameof(Move))]`.

`[After<T>]`

Runs this method after the `[Simulate]` methods of `T`.

## Asset

`[Asset(string path)]`

Loads a file of the game as a static field: `[Asset("art/hero.png")] public static readonly Grid2<Color> hero;`.

## Before

`[Before(object what)]`

Runs this method before the named one, like `[Before(nameof(Move))]`.

`[Before<T>]`

Runs this method before the `[Simulate]` methods of `T`.

## Channel

`[Channel(object channel)]`

Sends this `[Command]` in a channel of its own, named by an enum's member: `[Channel(Channels.Uploads)]`. A player's commands run in the order they were sent within a channel, but not across channels, so a chat message never waits for an upload.

## Clamp

`[Clamp(float min, float max)]`

Keeps an input's field or a `[Command]`'s parameter from `min` to `max`: `[Clamp(-1, 1)] public Vector2 move;` limits each axis. Every machine applies it before your code reads the value, so a changed client can't send more.

## Command

`[Command]`

Something a player asks of the match, like buying an item. Calling the method sends it to the server, and it runs in the match on every machine.

Say who may send it: add `[WithOwnership]` for the object's owner only, or take `[Sender] PlayerID sender` and check it.

`[Dev, Command]` also lists it in the console. `[Dev, Command, Local]` is a console command that runs only on this machine.

## Default

`[Default(float value)]`<br>`[Default(int value)]`<br>`[Default(bool value)]`<br>`[Default(params float[] components)]`<br>`[Default(string value)]`<br>`[Default(object member)]`<br>`[Default(int[] items)]`<br>`[Default(string[] items)]`

Gives a struct's field a default: `[Default(100)] public int health;` is 100 wherever a value is made without setting it. It can be a number, a bool, text, an enum's member, a vector (`[Default(0f, 1f, 0f)]`) or a list's elements (`[Default(new[] { 0, 1, 2 })]`).

## Dev

`[Dev]`

Only in development builds: the editor, and a player built with development on. Release builds have none of its code, so nobody can send them a `[Dev, Command]`. Code that isn't `[Dev]` can't use it.

## DontExtrapolate

`[DontExtrapolate]`

On an input's field: goes back to its default as soon as another player's input is late, so a jump isn't held down for them.

## Length

`[Length(int length)]`

Gives an array field a fixed size: `[Length(8)] public int[] lanes;` always has 8 elements.

## Local

`[Local]`

Only on this machine.

On a field, component, singleton or event: it is never sent or rolled back, and views and other local code use it.

On an `[On<T>]` or `[OnChanged]` method: it runs on this machine as plain C#, for sounds, effects and UI. It can use the engine's objects, but can't change the match.

{% version range=">=0.47.0" %}
## MatchResult

`[MatchResult]`

What the match came to, like `[MatchResult] static RaceResult result;`: a static of a struct of yours, one for the game. Set it or change it in any tick. A finished match's result is what it was when the match ended, and a replay of the match reads the same one back.
{% endversion %}

## Max

`[Max(float max)]`

Keeps an input's field or a `[Command]`'s parameter at `max` or less. Every machine applies it before your code reads the value, so a changed client can't send more.

## Min

`[Min(float min)]`

Keeps an input's field or a `[Command]`'s parameter at `min` or more. Every machine applies it before your code reads the value, so a changed client can't send less.

## Name

`[Name(string name)]`

The exact name in the model file, where the field's name differs: `[Name("Right Hand")] public Bone hand;`. On an [`Animation`](animation.md#animation) asset, picks one clip of a file that has several: `[Name("Root|Run")]`.

## Native

`[Native]`

On a standalone static method, runs compiled code synchronously on the caller's values and borrows arrays for the duration of the call. Requires no runner. Compiles a `[View]` to native code that runs before the frame's other views. It can read the match and write `[Local]` fields, but can't use the engine's objects.

## NativeName

`[NativeName(string name)]`

The name of the C function an `extern` method calls, where it isn't the method's own name. `DllImport`'s `EntryPoint` does the same.

## On

`[On<T>]`

Runs this method when `T` happens.

Built-in events are in [`Events`](events.md#events), like `EarlySpawned` (Unity's `Awake`), `Spawned` (`Start`) and `Destroyed` (`OnDestroy`). Your own events are structs that implement [`IEvent`](events.md#ievent): `[On<Damage>] void Hurt(Damage d)`. You can leave out the parameter if you don't read it.

Methods for the same event run in script path order, then from top to bottom in each script. A handler can wait if it returns `IEnumerator` or `async PurrTask`.

## OnChanged

`[OnChanged(string field)]`

Runs this method when the named field changes: `[OnChanged(nameof(health))] void Hurt(int before, int now)`. It can take nothing, the new value, or the old and the new one. Add `[Local]` to run it on this machine instead of in the match, for a sound or a health bar, and `[Verified]` to wait until the server confirms the change.

| Property | What it is |
|---|---|
| `string Field` | The name of the field. |

## Position

`[Position]`

A place: a number or a vector. Views move it smoothly between ticks, and ease it to its right place after a wrong prediction. Simulated code reads the exact value.

{% version range=">=0.52.0" %}
## Precision

`[Precision(float metres)]`

How fine a [`TrackedTransform`](match.md#trackedtransform) is sent, in metres: `[Precision(0.001f)] public TrackedTransform leftFoot;` is to the millimetre. From 0.0001 (a tenth of a millimetre, which it is without this) to 0.1. Its rotation is coarser with it, down to about a third of a degree.
{% endversion %}

## Previous

`[Previous]`

On a query row's field: the component as it was when the tick started, before any change made in this tick.

## Rotation

`[Rotation]`

A rotation: a quaternion, or an angle in radians. Views turn it smoothly the short way between ticks, and ease it to its right place after a wrong prediction. Simulated code reads the exact value.

## Secret

`[Secret]`

Keeps a \[Command\] on the server. No other player gets what it was called with, even one who sees its target. They get its results, of what they can see. In a game that hides nothing it changes nothing.

## Sender

`[Sender]`

On a `[Command]`'s parameter: the player who sent it, like `[Sender] PlayerID sender`. The server fills it in, so it can't be faked.

## Simulate

`[Simulate]`

Runs this method every simulation tick, once per matching entity, or once if it needs none.

Methods that touch the same data run in script path order, then from top to bottom in each script. Moving or renaming a script can change that order. To fix an order, use [`BeforeAttribute`](#before), [`AfterAttribute`](#after), [`BeforeAttribute`](#before), [`AfterAttribute`](#after) or [`StageAttribute`](#stage). The engine's own order, like Unity's Script Execution Order or Godot's process priority, has no effect.

[`Match`](match.md#match) has the tick's length. Don't name the method after one the engine calls, like Unity's `Update` or Godot's `_Process`.

## Snap

`[Snap]`

Views see this field as the latest tick has it, instead of blended between the last two. Use it for values that jump, like a timer that resets or an angle that wraps.

## Sparse

`[Sparse]`

Makes this component cheap to add and remove, for one that many entities gain and lose often, like a short stun. Code that looks for it is a little slower, as it has to check more entities.

## Stage

`[Stage(object phase, int offset = 0)]`

The part of the tick this method runs in.

## Unordered

`[Unordered]`

This `[Command]` has no order: it runs once, in whichever tick it arrives, before or after commands sent earlier.

## Verified

`[Verified]`

Waits for what the server confirmed, instead of what this machine predicts. On an `[On<T>, Local]`, `[OnChanged, Local]` or `[ViewCall]` method, it runs once the server confirms the tick, so never for a wrong prediction. On a component or singleton a view or a query row reads, it gives the last confirmed value.

## View

`[View]`

Runs this method every frame on the main thread: once per object for a simulated class, or once for a static method. It can read the match, write `[Local]` fields and use the engine's objects. Add [`NativeAttribute`](#native) to compile it with the simulation.

## ViewCall

`[ViewCall]`

Makes a call of this method from simulated code a view: `PlayHit(amount);` means `View(() => PlayHit(amount));`. The arguments are worked out at the call, and the method runs once on each machine after the tick, as plain C# that can use the engine's objects but can't change the match. It runs as predicted and isn't undone; add [`VerifiedAttribute`](#verified) to wait until the server confirms the tick. Called on another simulated object (`enemy.PlayHit(5)`) it runs on that object. A static one runs once on each machine. From a `[View]`, an `[On<T>, Local]` method or plain C#, it is an ordinary call.

## With

`[With<T>]`

Only entities that have `T`, like `[With<Owner>]` for those a player owns.

| Property | What it is |
|---|---|
| `bool Local` | Looks for a component of this machine's own: `[With<Sun>(Local = true)]`. |

## Without

`[Without<T>]`

Only entities that don't have `T`.

| Property | What it is |
|---|---|
| `bool Local` | Looks for a component of this machine's own: `[With<Sun>(Local = true)]`. |

## WithoutOwnership

`[WithoutOwnership]`

On a `[Command]`: only players who don't own the object can send it. On a `[View]` or an `[On<T>, Local]` method: runs only for objects this machine's player doesn't own.

## WithOwnership

`[WithOwnership]`

On a `[Command]`: only the player who owns the object can send it. On a `[View]` or an `[On<T>, Local]` method: runs only for objects this machine's player owns.

## Worker

`[Worker(WorkerPriority priority)]`

Marks a static method that does long work on a worker thread, such as building a chunk's mesh: `[Worker] static PurrTask<ChunkMesh> BuildMesh(ChunkInput input)`. Its call starts it, and `await BuildMesh(input)` in a `[View]` or an `[On<T>, Local]` method gives its result. It gets its own copy of what it is passed and has nothing else: none of the engine's objects, nothing of the match.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Worker(WorkerPriority priority)` | Its calls start before, or after, other waiting calls, unless one says its own with `.With(...)`. |

| Property | What it is |
|---|---|
| `WorkerPriority Priority` | The priority of its calls that say none. |
