---
description: "API reference of Cheetah for Godot C#. The match, what lives in it, and how it runs."
---

# Match, entities and settings

To learn how to use this, read [What every simulated object has](../../simulated-code/simulated-scripts/members.md), [Spawning objects](../../simulated-code/spawning.md) or [Match settings](../../multiplayer/settings.md).

## Match

`static class Match`

The match's clock. With `using static PurrNet.Cheetah.Match;` you can leave out `Match.`.

The match: spawn entities, send events, find objects and read its clock. With `using static PurrNet.Cheetah.Match;` you can leave out `Match.`.

| Property | What it is |
|---|---|
| `float DeltaTime` | The tick's length in seconds, scaled by `Match.TimeScale`. In fixed-step code, the fixed step's full length. |
| `float FixedDeltaTime` | The length of a tick and fixed step in seconds, without `Match.TimeScale`. |
| `float Time` | Seconds since the match started, scaled by `Match.TimeScale`. |
| `float TimeSinceLevelLoad` | The match's time in seconds since it last changed scene (`ChangeSceneToFile`, `ChangeSceneToPacked`, `ReloadCurrentScene` in simulated code), and since it started before the first change. Unity's `Time.timeSinceLevelLoad`, in the match's time. |
| `float FixedTime` | The match's time at the last fixed step in seconds. |
| `float UnscaledDeltaTime` | The tick's length in seconds, not scaled. |
| `float UnscaledTime` | Seconds since the match started, not scaled. |
| `float TimeScale` | The match's time scale: 0 pauses, 1 is full speed. Only simulated code can set it. |
| `int Tick` | The current tick number, counting from 0. |
| `float Dt` | The length of a tick in seconds. |
| `float T` | Seconds since the match started. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `List<PackedScene> Scenes<T>()` | Every scene of the project whose root is a `T`, in the order of their paths, the same on every machine: `foreach (var scene in Match.Scenes<Item>())`. The build finds them. Plain C# can call it too, where simulated code calls it or loads a scene by a path worked out as the game runs. |
{% endversion %}

| Method | What it does |
|---|---|
| `Entity Spawn<T1>(T1 a)`<br>`Entity Spawn<T1, T2>(T1 a, T2 b)`<br>`Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`Entity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`Entity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)` | Spawns an entity with these components at the end of the tick: `Spawn(new Body { radius = 2 }, new Ball())`. Simulated code only. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `Entity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`Entity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components at the end of the tick: `Spawn(new Body { radius = 2 }, new Ball())`. Simulated code only. |
{% endversion %}

| Method | What it does |
|---|---|
| `Entity Spawn<T1>(T1 a, Chunk inChunk)`<br>`Entity Spawn<T1, T2>(T1 a, T2 b, Chunk inChunk)`<br>`Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c, Chunk inChunk)`<br>`Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d, Chunk inChunk)` | Spawns an entity with these components at the end of the tick, and sends it only to players who can see `inChunk`. Simulated code only. |
| `void Send<T>(T value)` | Sends an event to the whole match, handled at the end of the tick. To send it to one entity, use `entity.Send(value)`. Simulated code only. |
| `void Finish()` | Mark this simulation tick as the last one. The rest of the tick runs, and a prediction can still roll back. Keep the outcome in game state. |

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `bool TryGetPlayer<T>(PlayerID id, out T player)` | The `T` that `id` owns, in simulated code and in plain C#. If they own several, the oldest. `false` and `null` if they own none. |
| `bool TryGetLocalPlayer<T>(out T player)` | The `T` that this machine's player owns, in `[View]` methods and plain C#. Can't be used in simulated code, because it differs between machines: take `[Sender]` in a `[Command]`. |
| `T[] AllPlayers<T>()` | Each player's `T`, the oldest first, in simulated code and in plain C#. One for each player, and none for objects nobody owns. |
{% endversion %}

| Method | What it does |
|---|---|
| `Found<T> FindAll<T>()` | Every entity with `T`, for a `foreach`: `foreach (var enemy in FindAll<Enemy>())`. In plain C# it finds what this frame shows, read-only. |

## ISimulatedNode

`interface ISimulatedNode`

Implemented by every simulated node base class.

| Property | What it is |
|---|---|
| `Entity Entity` | The entity this node is in the match. |
| `bool Alive` | Whether the entity is in the match. |
| `PlayerID OwnerId` | The player who owns it. The default is nobody. |
| `bool IsOwner` | Whether this machine's player owns it. |

| Method | What it does |
|---|---|
| `void GiveOwnership(PlayerID player)` | Gives it to a player. Simulated code only. |
| `void RemoveOwnership()` | Takes it from its owner, so nobody owns it. Simulated code only. |
| `void Send<T>(T value)` | Sends an event to it, handled at the end of the tick. |

## Simulated

`static class Simulated`

Asks the match's physics as a player saw it.

| Method | What it does |
|---|---|
| `PhysicsDirectSpaceState3D Rewind3D()` | The 3D physics as this object's owner saw it, for checking whether they hit. Only nodes with `Rewind` on are moved back. Where that is too long ago, rays hit nothing. |
| `PhysicsDirectSpaceState2D Rewind2D()` | The 2D physics as this object's owner saw it, for checking whether they hit. Only nodes with `Rewind` on are moved back. Where that is too long ago, rays hit nothing. |

## SimulatedComponent

`class SimulatedComponent : Node`

A `Node` that adds a script to the simulated node above it. Its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`ISimulatedNode`](#isimulatednode) has, and:

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `bool HasComponent<T>()` | Whether the entity has the component. Start a simulated method with `if (!HasComponent<T>()) return;` to run it only for entities that have it. |
| `T GetComponent<T>()` | The entity's component: the node of a simulated class, or a struct's value. In plain C# it is what this frame shows, and `null` or the default if the entity has none. |
| `bool TryGetComponent<T>(out T component)` | Whether the entity has the component, with it in `component`. |
| `T AddComponent<T>()` | Adds the component with default values. The code that adds it can use it at once, and the rest of the match has it from the end of the tick. If the entity already has it, its values are reset. |
| `void AddComponent<T>(T component)` | Adds the component with these values. The code that adds it can use it at once, and the rest of the match has it from the end of the tick. |
| `void RemoveComponent<T>()` | Removes the component at the end of the tick. Does nothing if the entity doesn't have it. |
| `static void Destroy(Entity entity)` | Destroys an entity at the end of the tick. |
{% endversion %}

| Method | What it does |
|---|---|
| `void View(Action view)` | Runs plain C# once on each machine from simulated code, like `View(() => hitSound.Play());`. It can use the engine's objects but can't change the match. It runs as predicted and isn't undone if the prediction was wrong. |
| `void View(bool verified, Action view)` | Same as `View(() => ...)`, but with `verified: true` it waits until the server confirms the tick. |
| `static Found<T> FindAll<T>()` | Every entity with `T`, for a `foreach`: `foreach (var enemy in FindAll<Enemy>())`. Add `.Parallel()` to run the loop on several threads. In plain C# it finds this frame's component structs, read-only. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `static Entity Spawn<T1>(T1 a)`<br>`static Entity Spawn<T1, T2>(T1 a, T2 b)`<br>`static Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`static Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`static Entity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components at the end of the tick: `Spawn(new Body { radius = 2 }, new Ball())`. |
| `static Entity Spawn<T1>(T1 a, Chunk inChunk)`<br>`static Entity Spawn<T1, T2>(T1 a, T2 b, Chunk inChunk)`<br>`static Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c, Chunk inChunk)`<br>`static Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d, Chunk inChunk)` | Spawns an entity with these components at the end of the tick, and sends it only to players who can see `inChunk`. |
{% endversion %}

| Method | What it does |
|---|---|
| `void Subscribe<T>(Action<T> handler, bool verified = false)` | Calls `handler` on this machine each time this entity is sent a `T`. With `verified: true` it waits until the server confirms the tick. Remove it with `Unsubscribe`. |
| `void Subscribe<T>(Action handler, bool verified = false)` | Calls `handler` on this machine each time this entity is sent a `T`, without the event's values. Remove it with `Unsubscribe`. |
| `void Unsubscribe<T>(Action<T> handler, bool verified = false)`<br>`void Unsubscribe<T>(Action handler, bool verified = false)` | Stops calling `handler` for this entity's `T`. Give `verified` as you gave it to `Subscribe`. |

## SimulatedIdentity

`class SimulatedIdentity : Node3D`

A `Node3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedComponent`](#simulatedcomponent) has.

## SimulatedIdentity2D

`class SimulatedIdentity2D : Node2D`

A `Node2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedComponent`](#simulatedcomponent) has.

## Entity

`struct Entity`

An entity of the match, the same on every machine. Keep one in a field to remember a target. The default is no entity.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Entity(ulong birth, ulong lineage)` | An entity from its two halves, like one you saved. |

| Property | What it is |
|---|---|
| `ulong birth` | Half of what tells it from every other one. Compare the whole with `==`. |
| `ulong lineage` | The other half of what tells it from every other one. Compare the whole with `==`. |

| Method | What it does |
|---|---|
| `void Destroy()` | Destroys the entity at the end of the tick. Simulated code only. |
| `void Send<T>(T value)` | Sends an event to this entity, handled at the end of the tick. Simulated code only. |
| `bool Equals(Entity other)` | Whether both are the same entity. |

## PlayerID

`struct PlayerID`

A player of the match. The default is nobody.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `PlayerID(ulong id)` | The player with this number. |

| Property | What it is |
|---|---|
| `ulong Id` | The player's number. |

| Method | What it does |
|---|---|
| `bool Equals(PlayerID other)` | Whether both are the same player. |

## Owner

`struct Owner`

The player who owns an entity. Add `[With<Owner>]` to run a method only for owned entities.

| Property | What it is |
|---|---|
| `PlayerID player` | The player who owns the entity. |

## Settings

`[Settings]`

The game's settings: `[assembly: Settings(title = "Asteroids", maxPlayers = 8)]`.

| Property | What it is |
|---|---|
| `Type startScene` | The prefab or scene the game starts in, like Levels.Start. `--scene` overrides it. Default: Main. |
| `float maxRewind` | How many seconds back physics queries can look, for lag compensation. 0 turns it off and keeps no collider history. Default: 0. |
| `string title` | The game's title, also in `Application.title`. `--title` and CMake's `TITLE` override it. Default: the game's name. |
| `int tickRate` | Ticks per second, from 1 to 1000. The host's value is used for every player. A change takes effect in the next match. Default: 60. |
| `int maxPlayers` | The most players in a match, from 1 to 65536. Network traffic grows with the square of it. Players need builds with the same value to play together. Default: 16. |

{% version range=">=0.48.0" %}
| Property | What it is |
|---|---|
| `int timeout` | How many seconds a player's machine can go silent before it's dropped from the match, and how long players wait for a silent host, from 2 to 3600. Doesn't apply on a network that reports lost connections itself, like PurrNet's transports: their own timeout does. Each machine uses its own value. Default: 5. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `LateJoiners lateJoiners` | How a player who joins a Consensus match under way gets its state. With [`LateJoiners.Checked`](session.md#latejoiners) their machine plays every tick since the start itself, so a cheater can't give them a false one. If that would take longer than `lateJoinLimit`, they take a player's copy instead. [`LateJoiners.AlwaysChecked`](session.md#latejoiners) never takes a copy, however long the join takes. [`LateJoiners.NeverChecked`](session.md#latejoiners) takes one right away, for the fastest joins. Each machine uses its own value. Default: LateJoiners.Checked. |
| `int lateJoinLimit` | With [`LateJoiners.Checked`](session.md#latejoiners), how many seconds a joining player's machine may take to play the match from its start, from 1 to 3600. If it would take longer, they take a player's copy of the match instead. Default: 20. |
{% endversion %}

| Property | What it is |
|---|---|
| `string appId` | The app ID for Android and iOS, like `com.studio.game`. Keep it the same for every version. Android release builds need one. Default: dev.purrnet.&lt;the game's name>. |
| `string version` | The version players see, like `1.2.0`: one to three numbers separated by dots. The version code for app stores goes up by itself. Default: 1.0. |
| `bool hostMigration` | When the host leaves or stops responding, another player's machine takes over the match. It can only restore what that player could see, so don't use it in games that hide state from players. Default: false. |

{% version range=">=0.52.0" %}
| Property | What it is |
|---|---|
| `bool propagateOwnership` | Whether giving an entity an owner, or taking it away, does the same for its children. Set it to false to give each child its own. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `Prediction prediction` | How clients keep up with the match. [`Prediction.Rollback`](#prediction) has little or no input delay: clients guess other players' inputs and run ticks again when a guess was wrong. [`Prediction.Delay`](#prediction) never guesses, but delays input until it can reach the server in time. Default: Prediction.Rollback. |
| `float predictionRange` | With [`Prediction.Rollback`](#prediction), how far from this player's entities a client predicts, in world units. Entities farther away show their last confirmed state. Needs a `[Position]` field or a [`Transform`](#transform). Without it, everything is predicted. Default: none. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `bool earlyInputs` | With [`Prediction.Rollback`](#prediction), players hear each other's inputs as they reach the host or the relay, a little before the tick they're for. Clients then guess less and other players look more up to date. Set it to false in a game where a changed client that sees an input a moment early would be unfair. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool stats` | Asks the host program to show stats, like the frame rate and ping. The standard host shows none. Default: false. |
| `bool shards` | Splits the world between several servers by position, for worlds too big for one. Game code stays the same. Needs `reach`, and a `[Position]` field or [`Transform`](#transform) on entities. Default: false. |
| `float reach` | With `shards`, how far anything in the game can see or act, in world units. Regions are at least twice this wide. Default: none. |
| `bool debugViews` | Asks the host program to show its debug views. The standard host shows none. Default: false. |
| `Type authenticator` | Checks who can join, like with a Steam ticket or a login token. Set it to a [`MatchAuthenticator<T>`](session.md#matchauthenticator): `authenticator = typeof(SteamAuth)`. Without it, anyone can join. |

## Prediction

`enum Prediction`

How clients keep up with the match: the `prediction` setting.

| Value | What it means |
|---|---|
| `Rollback` | Little or no input delay: clients guess other players' inputs, and run ticks again when a guess was wrong. |
| `Delay` | Never guesses, but delays input until it can reach the server in time. |

{% version range=">=0.47.0" %}
| Value | What it means |
|---|---|
| `Owned` | Predicts only what this machine's player owns. Everything else shows the host's confirmed ticks. |
{% endversion %}

{% version range=">=0.47.0" %}
## EditBlock

`delegate void EditBlock<T>(ref T value)`

The code that `world.Edit` runs on the component.
{% endversion %}

## EntityOperations

`static class EntityOperations`

Adds components to entities and removes them.

| Method | What it does |
|---|---|
| `void Add<T>(this Entity entity, T component)` | Adds a component to the entity. The code that adds it can use it right away, and the rest of the match has it from the end of the tick. Simulated code only. |
| `void Remove<T>(this Entity entity)` | Removes a component from the entity at the end of the tick. Simulated code only. |
| `void Add<T>(this LocalEntity entity, T component)` | Adds a component to an entity of this machine's own. Local code only. |
| `void Remove<T>(this LocalEntity entity)` | Removes a component from an entity of this machine's own. Local code only. |

## Found

`struct Found<T>`

What `FindAll<T>()` gives: every node or entity that has a `T`. In plain C# it holds this frame's, so don't keep it for the next frame.

| Property | What it is |
|---|---|
| `int Count` | How many there are. |
| `T this[int i]` | The `T` of row `i`. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `Entity Entity(int i)` | The entity of row `i`. Ask in the frame `FindAll` ran in. |
{% endversion %}

| Method | What it does |
|---|---|
| `Found<T> Indexed()` | Requires the loop to use an index: a `foreach` over it is an error where it can't. |
| `IEnumerable<T> Parallel()` | Runs the `foreach` on several threads. It's an error if one row's code changes something another row's could use. Simulated code only. |
| `void Read(Found<T>.ReadAction visit)` | Gives `visit` every row in one block of memory, without copying. Use it only inside the call. |
| `int CopyTo(Span<T> destination)` | Copies every row. Returns how many there are. It's an error if there is no room for them. |
| `int CopyTo<U>(U[] destination, Func<T, U> select)`<br>`int CopyTo<U>(Span<U> destination, Func<T, U> select)` | Writes what `select` picks from each row, in order. Returns how many it wrote. |
| `Found<T>.Enumerator GetEnumerator()` | Loops over the rows. It allocates nothing. |

## IRow

`interface IRow`

Marks a struct as a query's row. Each field is a component to read, and `entity` is the row's entity. Filters like `[With<T>]` go on the struct.

## Parallel

`static class Parallel`

Loops that run on several threads.

| Method | What it does |
|---|---|
| `void ForEach<TRow>(Query<TRow> rows, Action<TRow> step)`<br>`void ForEach<TRow>(Query<TRow> rows, RefAction<TRow> step)` | Runs `step` for each row, on several threads. It's an error if a step changes something another one could use. |
| `void For<T>(List<T> items, Action<int> step, int by = 1, int offset = 0)` | Runs `step` for each index of the list, on several threads. `by` skips ahead that many each time, starting at `offset`. |

## ParallelLoops

`static class ParallelLoops`

Runs a `foreach` on several threads: add `.Parallel()` to what it loops over.

| Method | What it does |
|---|---|
| `Query<TRow> Parallel<TRow>(this Query<TRow> rows)` | Runs the `foreach` over these rows on several threads: `foreach (var f in fighters.Parallel())`. It's an error if a row's code changes something another row's could use. |
| `IEnumerable<int> Parallel<T>(this List<T> items, int by = 1, int offset = 0)` | Loops over the list's indices on several threads: `foreach (var i in items.Parallel(by: 2))`. `by` skips ahead that many each time, starting at `offset`. |
| `List<T> Indexed<T>(this List<T> items)` | Requires the loop to use an index: `foreach (var item in items.Indexed())` is an error where it can't. |

## Query

`struct Query<TRow>`

Every entity that has a row's components: loop over it with `foreach`. Take one as a method's parameter: `[Simulate] static void Fight(Query<Fighter> fighters)`.

| Method | What it does |
|---|---|
| `Query<TRow> Indexed()` | Requires the loop to use an index: `foreach (var f in fighters.Indexed())` is an error where it can't. |
| `Query<TRow>.Enumerator GetEnumerator()` | Loops over the rows. With `foreach (ref var f in fighters)`, local code can also change a row's `[Local]` fields. |

## RefAction

`delegate void RefAction<T>(ref T value)`

A step of a parallel loop that can change its row, like its `[Local]` fields in a `[View, Native]` method.

## World

`struct World`

Reads components of any entity. With `ref World world` it can also change them.

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `bool Exists(Entity entity)` | Whether the entity exists: false for the null handle and for a destroyed entity, true for one spawned this tick. It never makes the system wait. |
| `Entity Parent(Entity entity)` | The entity's parent, or the null handle if it has none. |
| `int ChildCount(Entity entity)` | How many children the entity has. |
| `Entity Child(Entity entity, int index)` | The entity's child at `index`, or the null handle if there is none. Children are in the order they were added. |
| `Entity FirstChild(Entity entity)` | The entity's first child, or the null handle if it has none. |
| `Entity NextSibling(Entity entity)` | The next child of the same parent, or the null handle for the last one. |
{% endversion %}

| Method | What it does |
|---|---|
| `T Get<T>(Entity entity)` | A copy of the entity's component, or default if it has none. A system that calls it waits for every system that writes that component. |
| `bool Has<T>(Entity entity)` | Whether the entity has the component. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `bool TryGet<T>(Entity entity, out T value)` | Whether the entity has the component, with a copy of it in the `out` parameter. |
| `T GetPrevious<T>(Entity entity)` | A copy of the entity's component from the start of this tick. It doesn't make a system wait. |
| `bool HasPrevious<T>(Entity entity)` | Whether the entity had the component at the start of this tick. |
| `bool TryGetPrevious<T>(Entity entity, out T value)` | Whether the entity had the component at the start of this tick, with a copy of it in the `out` parameter. |
{% endversion %}

| Method | What it does |
|---|---|
| `void Set<T>(Entity entity, T value)` | Changes the entity's component at once. It needs `ref World` and keeps the system on one thread. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void Edit<T>(Entity entity, EditBlock<T> block)` | Changes the entity's component in place: `world.Edit(target, (ref Health health) => { ... })`. Skips the block if the entity doesn't have it. Needs `ref World`. |
{% endversion %}

## SimulatedAnimatableBody2D

`class SimulatedAnimatableBody2D : AnimatableBody2D`

An `AnimatableBody2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedComponent`](#simulatedcomponent) has, and:

| Property | What it is |
|---|---|
| `bool Rewind` | Lets [`Simulated.Rewind2D()`](#simulated) find this body where a player saw it, for checking hits. Needs the `maxRewind` setting. |

## SimulatedAnimatableBody3D

`class SimulatedAnimatableBody3D : AnimatableBody3D`

An `AnimatableBody3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedArea2D

`class SimulatedArea2D : Area2D`

An `Area2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedComponent`](#simulatedcomponent) has.

## SimulatedArea3D

`class SimulatedArea3D : Area3D`

An `Area3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedComponent`](#simulatedcomponent) has.

## SimulatedCharacterBody2D

`class SimulatedCharacterBody2D : CharacterBody2D`

A `CharacterBody2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedCharacterBody3D

`class SimulatedCharacterBody3D : CharacterBody3D`

A `CharacterBody3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedRigidBody2D

`class SimulatedRigidBody2D : RigidBody2D`

A `RigidBody2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedRigidBody3D

`class SimulatedRigidBody3D : RigidBody3D`

A `RigidBody3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedStaticBody2D

`class SimulatedStaticBody2D : StaticBody2D`

A `StaticBody2D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedStaticBody3D

`class SimulatedStaticBody3D : StaticBody3D`

A `StaticBody3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## SimulatedVehicleBody3D

`class SimulatedVehicleBody3D : VehicleBody3D`

A `VehicleBody3D` that is part of the match. Derive your script from it: its fields are the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has.

## Commands

`static class Commands`

Sends commands from plain C#. The generated `PurrCommands` calls it.

| Property | What it is |
|---|---|
| `Action<string, Entity?, object[]> Sink` | Where commands go. The running game sets it. |

| Method | What it does |
|---|---|
| `void Submit(string command, Entity? entity, object[] values)` | Sends the command with this name to an entity, or to the match with none. |

## Local

`static class Local`

Spawns entities that exist only on this machine, like particles. They are never sent, and the match can't see them.

| Method | What it does |
|---|---|
| `LocalEntity Spawn<T1>(T1 a)`<br>`LocalEntity Spawn<T1, T2>(T1 a, T2 b)` | Spawns an entity with these components on this machine only. Local code only. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `LocalEntity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`LocalEntity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components on this machine only. Local code only. |
{% endversion %}

## LocalEntity

`struct LocalEntity`

An entity of the local world. Only local code can store it.

An entity that exists only on this machine, made with [`Local.Spawn`](attributes.md#local). The default is no entity.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `LocalEntity(ulong birth, ulong lineage)` | An entity from its two halves. |

| Property | What it is |
|---|---|
| `ulong birth` | Half of what tells it from every other one. Compare the whole with `==`. |
| `ulong lineage` | The other half of what tells it from every other one. Compare the whole with `==`. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void Destroy()` | Destroys the entity and its children at the end of the frame. |
| `void Send<T>(T value)` | Sends an event to the entity. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Equals(LocalEntity other)` | Whether both are the same entity. |

## SnapOperations

`static class SnapOperations`

Shows a jump, like a teleport or a camera cut, right away instead of blending to it.

| Method | What it does |
|---|---|
| `void Snap(this Entity entity)` | Views show the entity's new values right away instead of blending from the old ones: call it after a teleport. |
| `void Snap<T>(this ref T value)` | Views show this new value right away instead of blending from the old one. Works on a singleton or one field: `door.angle.Snap()`. |

{% version range=">=0.52.0" %}
## TrackedTransform

`struct TrackedTransform`

Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`IInput`](input.md#iinput) struct. It's sent in small steps, a tenth of a millimetre unless `[Precision]` says coarser. On a bad connection it stays where it was last known, and other players' follow their motion for a moment. Set it from the tracked node's own Position and Quaternion, so it's relative to the play area.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `TrackedTransform(Vector3 position, Quaternion rotation)` | A tracked place and rotation, relative to the play area. |

| Property | What it is |
|---|---|
| `Vector3 Position` | Where it is, to a tenth of a millimetre unless `[Precision]` says coarser. |
| `Quaternion Rotation` | How it's turned, to about a hundredth of a degree. |
{% endversion %}

## Transform

`struct Transform`

An entity's position, rotation and scale.

| Property | What it is |
|---|---|
| `Vector3 localPosition` | Where it is, relative to its parent. |
| `Quaternion localRotation` | Its rotation, relative to its parent. |
| `Vector3 localScale` | Its size, relative to its parent. |
| `Vector3 position` | Where it is in the world. |

## IComponent

`interface IComponent`

Marks a struct as a component: data an entity can have. The match keeps it the same on every machine.

## IScene

`interface IScene`

Marks a struct as a scene that `Scene.Load` can load. It becomes a component of the scene's root entity.

## ISingleton

`interface ISingleton`

Marks a struct as a singleton: data the match has one of, like the score or the round.

## PurrTask

`struct PurrTask`

What an `async` method returns when it gives no value.

| Method | What it does |
|---|---|
| `void Cancel()` | Stops it: the method doesn't go on after the `await` it waits at, and what awaits it never goes on. |

`struct PurrTask<T>`

What an `async` method returns when it gives a value, and what a `[Worker]` method returns.

| Method | What it does |
|---|---|
| `PurrTask<T> With(WorkerPriority priority)` | Gives a worker's call another priority than its `[Worker(...)]` says: `BuildMesh(input).With(WorkerPriority.Urgent)`. One that waits for a thread joins the end of that priority's queue. |
| `void Cancel()` | Stops it. A worker that waits for a thread never starts, and one that runs stops at its next safe point; what awaits the task never goes on. |

## Wait

`static class Wait`

Waits for ticks, frames or seconds in async code, with `await`.

| Method | What it does |
|---|---|
| `PurrTask Ticks(int ticks)` | Waits `ticks` ticks. Match code only. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `PurrTask Frames(int frames)` | Waits `frames` frames. Local code only. |
{% endversion %}

| Method | What it does |
|---|---|
| `PurrTask Seconds(float seconds)` | Waits `seconds`. In match code it rounds to whole ticks; in local code it uses this machine's time. |
| `PurrTask NextTick()` | Waits until the next tick. |

## WorkerPriority

`enum WorkerPriority`

The order in which waiting worker calls get a free thread.

| Value | What it means |
|---|---|
| `Normal` | In the order the calls came. |
| `Urgent` | Before the others. |
| `Background` | Once nothing more urgent waits. |
