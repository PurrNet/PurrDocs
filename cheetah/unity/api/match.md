---
description: "API reference of Cheetah for Unity. The match, what lives in it, and how it runs."
---

# Match, entities and settings

To learn how to use this, read [What every simulated object has](../../simulated-code/simulated-scripts/members.md), [Spawning objects](../../simulated-code/spawning.md) or [Match settings](../../multiplayer/settings.md).

## Match

`static class Match`

The match: spawn entities, send events, find objects and read its clock. With `using static PurrNet.Cheetah.Match;` you can leave out `Match.`.

| Property | What it is |
|---|---|
| `float deltaTime` | The tick's length in seconds, scaled by `Match.timeScale`. In `FixedUpdate`, the fixed step's length. |
| `float fixedDeltaTime` | The length of a tick in seconds, not scaled by `Match.timeScale`. |
| `float time` | Seconds since the match started, scaled by `Match.timeScale`. |
| `float timeSinceLevelLoad` | Seconds since the match last loaded a scene alone (`SceneManager.LoadScene`), scaled by `Match.timeScale`: Unity's [`Time.timeSinceLevelLoad`](#time), in the match's time. |
| `float fixedTime` | The match's time at the last fixed step, in seconds. |
| `float unscaledDeltaTime` | The tick's length in seconds, not scaled. |
| `float unscaledTime` | Seconds since the match started, not scaled. |
| `float timeScale` | The match's speed: 0 pauses it, 1 is normal speed. |
| `int tick` | The current tick, counting from 0. |
| `float dt` | The length of a tick in seconds. |
| `float t` | Seconds since the match started. |

| Method | What it does |
|---|---|
| `Entity Spawn<T1>(T1 a)`<br>`Entity Spawn<T1, T2>(T1 a, T2 b)`<br>`Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`Entity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`Entity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)`<br>`Entity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`Entity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components at the end of the tick: `Spawn(new Body { radius = 2 }, new Ball())`. Simulated code only. |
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
| `Found<T> FindAll<T>()` | Every entity with `T`, for a `foreach`: `foreach (var enemy in FindAll<Enemy>())`. In plain C# it finds this frame's component structs, read-only. |

## SimulatedIdentity

`class SimulatedIdentity : MonoBehaviour`

The base of a script that runs in the match. Its fields are kept the same on every machine, and its `[Simulate]`, `[On<T>]` and `[Command]` methods run in the match. Its `[View]` methods show it on this machine.

| Property | What it is |
|---|---|
| `Entity entity` | The entity this object shows, or none if it shows none. |
| `PlayerID owner` | The player who owns this entity, or `default` if nobody does. |
| `bool isOwner` | Whether this machine's player owns this entity. Can't be used in simulated code, because it differs between machines. |

| Method | What it does |
|---|---|
| `void Subscribe<T>(Action<T> handler, bool verified = false)` | Calls `handler` for each `T` sent to this entity, as predicted, or with `verified: true`, once the server confirms it. It is unsubscribed when the object stops showing the entity. |
| `void Unsubscribe<T>(Action<T> handler, bool verified = false)`<br>`void Unsubscribe<T>(Action handler, bool verified = false)` | Stops calling `handler` for `T` on this entity. |
| `void Subscribe<T>(Action handler, bool verified = false)` | Calls `handler` for each `T` sent to this entity. |
| `void GiveOwnership(PlayerID player)` | Makes `player` the owner of this entity. The code that gives it reads the new owner at once, and the rest of the match from the end of the tick. Its children get the same owner, unless the game's settings have `propagateOwnership = false`. |
| `void RemoveOwnership()` | Removes this entity's owner at the end of the tick, and that of its children with the same owner. |
| `bool HasComponent<T>()` | Whether the entity has the component. Start a simulated method with `if (!HasComponent<T>()) return;` to run it only for entities that have it. |
| `T AddComponent<T>()` | Adds the component with default values. The code that adds it can use it at once, and the rest of the match has it from the end of the tick. If the entity already has it, its values are reset. |
| `void AddComponent<T>(T component)` | Adds the component with these values. The code that adds it can use it at once, and the rest of the match has it from the end of the tick. |
| `void RemoveComponent<T>()` | Removes the component at the end of the tick. Does nothing if the entity doesn't have it. |
| `static void Destroy(Entity entity)` | Destroys an entity at the end of the tick. `Destroy(this)` removes only this component. |
| `void Send<T>(T value)` | Sends an event to this entity, handled at the end of the tick. To send it to the whole match, use `Match.Send(value)`. |
| `void View(Action view)` | Runs plain C# once on each machine from simulated code, like `View(() => hitSound.Play());`. It can use the engine's objects but can't change the match. It runs as predicted and isn't undone if the prediction was wrong. |
| `void View(bool verified, Action view)` | Same as `View(() => ...)`, but with `verified: true` it waits until the server confirms the tick. |
| `static Found<T> FindAll<T>()` | Every entity with `T`, for a `foreach`: `foreach (var enemy in FindAll<Enemy>())`. Add `.Parallel()` to run the loop on several threads. In plain C# it finds this frame's component structs, read-only. |
| `static Entity Spawn<T1>(T1 a)`<br>`static Entity Spawn<T1, T2>(T1 a, T2 b)`<br>`static Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`static Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`static Entity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`static Entity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components at the end of the tick: `Spawn(new Body { radius = 2 }, new Ball())`. |
| `static Entity Spawn<T1>(T1 a, Chunk inChunk)`<br>`static Entity Spawn<T1, T2>(T1 a, T2 b, Chunk inChunk)`<br>`static Entity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c, Chunk inChunk)`<br>`static Entity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d, Chunk inChunk)` | Spawns an entity with these components at the end of the tick, and sends it only to players who can see `inChunk`. |
| `static Entity Spawn(GameObject prefab, Vector3 position, Chunk inChunk)`<br>`static Entity Spawn(GameObject prefab, Vector3 position, Quaternion rotation, Chunk inChunk)` | Spawns the prefab at the end of the tick, and sends it only to players who can see `inChunk`. |

{% version range=">=0.58.0" %}
## SimulatedPlayerIdentity

`class SimulatedPlayerIdentity<T> : SimulatedIdentity`

The base of the class on each player's object: `public class Player : SimulatedPlayerIdentity<Player>`. Give the object an owner with `GiveOwnership`, then find it with `Player.TryGetPlayer(id, out var player)`, or take it in a command: `[Command] void Buy([Sender] Player buyer = null)`.

It has everything [`SimulatedIdentity`](#simulatedidentity) has, and:

| Property | What it is |
|---|---|
| `static T[] allPlayers` | Each player's object, the oldest first, in simulated code and in plain C#. One for each player, and none for objects nobody owns. |

| Method | What it does |
|---|---|
| `static bool TryGetPlayer(PlayerID id, out T player)` | The object that `id` owns, in simulated code and in plain C#. If they own several, the oldest. `false` and `null` if they own none. |
| `static bool TryGetLocal(out T player)` | The object that this machine's player owns, in `[View]` methods and plain C#. Can't be used in simulated code, because it differs between machines: take `[Sender]` in a `[Command]`. |
{% endversion %}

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
| `PlayerID(PackedULong id, bool isBot)` | The player with this number. |

| Property | What it is |
|---|---|
| `bool isBot` | Whether it's a bot instead of a person. |
| `PackedULong id` | The player's number. |
| `static PlayerID Server` | The server, which is also what an object without an owner has. |
| `bool isServer` | Whether it's the server instead of a player. |

| Method | What it does |
|---|---|
| `static PlayerID? GetDefaultNullable()` | No player, as a nullable. |
| `static PlayerID? GetNullable(PlayerID player)` | The player, as a nullable. |
| `bool Equals(PlayerID other)` | Whether both are the same player. |

## Owner

`struct Owner`

The player who owns an entity. Add `[With<Owner>]` to a system to run it only for owned entities.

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
| `string title` | The game's title, also in [`Application.title`](#application). `--title` and CMake's `TITLE` override it. Default: the game's name. |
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
| `bool ticksAlongsideViews` | Runs the host's ticks on job threads while views run, so frames take less time. Views then show the match one frame later. C code that both the match and views call must be thread safe. `--ticks-alongside` also turns it on. Default: false. |
| `Type authenticator` | Checks who can join, like with a Steam ticket or a login token. Set it to a [`MatchAuthenticator<T>`](session.md#matchauthenticator): `authenticator = typeof(SteamAuth)`. Without it, anyone can join. |

## Prediction

`enum Prediction`

How clients keep up with the match: the `prediction` setting.

| Value | What it means |
|---|---|
| `Rollback` | Little or no input delay: clients guess other players' inputs, and run ticks again when a guess was wrong. |
| `Delay` | Never guesses, but delays input until it can reach the server in time. |
| `Owned` | Predicts only what this machine's player owns. Everything else shows the host's confirmed ticks. |

## Asset

`struct Asset<T>`

A reference to a named model asset. Read the model through `Value`.

| Property | What it is |
|---|---|
| `T Value` | The model the asset names. |

## EditBlock

`delegate void EditBlock<T>(ref T value)`

The code that `world.Edit` runs on the component.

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

What `FindAll<T>()` gives: every entity that has a `T`. In plain C# it holds this frame's values, read-only, so don't keep it for the next frame.

| Property | What it is |
|---|---|
| `int Count` | How many entities have a `T` this frame. |
| `T this[int i]` | The `T` of row `i`. |

| Method | What it does |
|---|---|
| `Found<T> Indexed()` | Requires the loop to use an index: a `foreach` over it is an error where it can't. |
| `IEnumerable<T> Parallel()` | Runs the `foreach` on several threads. It's an error if one row's code changes something another row's could use. Simulated code only. |
| `Entity Entity(int i)` | The entity of row `i`. |
| `void Read(Found<T>.ReadAction visit)` | Visit this frame's rows once. Finish reading them before returning, including any jobs. |
| `int CopyTo(Span<T> destination)` | Copy into the first Count elements. Pass a slice to start at an offset. |
| `int CopyTo<U>(U[] destination, Func<T, U> select)` | Writes what `select` picks from each row to the array, in order. Returns how many it wrote. |
| `int CopyTo<U>(Span<U> destination, Func<T, U> select)` | Project into caller-owned storage in row order. Returns the number of elements written. |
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
| `void For<T>(Grid2<T> cells, Action<int2> step, int2 by = default(int2), int2 offset = default(int2))`<br>`void For<T>(Grid3<T> cells, Action<int3> step, int3 by = default(int3), int3 offset = default(int3))` | Runs `step` for each cell's place in the grid, on several threads. `by` skips ahead that many on each axis, starting at `offset`. |

## ParallelLoops

`static class ParallelLoops`

Runs a `foreach` on several threads: add `.Parallel()` to what it loops over.

| Method | What it does |
|---|---|
| `Query<TRow> Parallel<TRow>(this Query<TRow> rows)` | Runs the `foreach` over these rows on several threads: `foreach (var f in fighters.Parallel())`. It's an error if a row's code changes something another row's could use. |
| `IEnumerable<int> Parallel<T>(this List<T> items, int by = 1, int offset = 0)` | Loops over the list's indices on several threads: `foreach (var i in items.Parallel(by: 2))`. `by` skips ahead that many each time, starting at `offset`. |
| `IEnumerable<int2> Parallel<T>(this Grid2<T> cells, int2 by = default(int2), int2 offset = default(int2))`<br>`IEnumerable<int3> Parallel<T>(this Grid3<T> cells, int3 by = default(int3), int3 offset = default(int3))` | Loops over the places of the grid's cells on several threads. `by` skips ahead that many on each axis, starting at `offset`. |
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

| Method | What it does |
|---|---|
| `float4x4 ParentToWorld(Entity entity)` | The matrix from the entity's parent space to world space. |
| `float4x4 LocalToWorld(Entity entity)` | The entity's transform in world space. |
| `bool Exists(Entity entity)` | Whether the entity exists: false for the null handle and for a destroyed entity, true for one spawned this tick. It never makes the system wait. |
| `Entity Parent(Entity entity)` | The entity's parent, or the null handle if it has none. |
| `int ChildCount(Entity entity)` | How many children the entity has. |
| `Entity Child(Entity entity, int index)` | The entity's child at `index`, or the null handle if there is none. Children are in the order they were added. |
| `Entity FirstChild(Entity entity)` | The entity's first child, or the null handle if it has none. |
| `Entity NextSibling(Entity entity)` | The next child of the same parent, or the null handle for the last one. |
| `T Get<T>(Entity entity)` | A copy of the entity's component, or default if it has none. A system that calls it waits for every system that writes that component. |
| `bool Has<T>(Entity entity)` | Whether the entity has the component. |
| `bool TryGet<T>(Entity entity, out T value)` | Whether the entity has the component, with a copy of it in the `out` parameter. |
| `T GetPrevious<T>(Entity entity)` | A copy of the entity's component from the start of this tick. It doesn't make a system wait. |
| `bool HasPrevious<T>(Entity entity)` | Whether the entity had the component at the start of this tick. |
| `bool TryGetPrevious<T>(Entity entity, out T value)` | Whether the entity had the component at the start of this tick, with a copy of it in the `out` parameter. |
| `void Set<T>(Entity entity, T value)` | Changes the entity's component at once. It needs `ref World` and keeps the system on one thread. |
| `void Edit<T>(Entity entity, EditBlock<T> block)` | Changes the entity's component in place: `world.Edit(target, (ref Health health) => { ... })`. Skips the block if the entity doesn't have it. Needs `ref World`. |

## Application

`static class Application`

The running program.

| Property | What it is |
|---|---|
| `string title` | The game's title, from its settings. |
| `string persistentDataPath` | The folder for files to keep, like options and saves. Local code only. |
| `string temporaryCachePath` | The folder for files the game can make again. The system may delete them. Local code only. |

| Method | What it does |
|---|---|
| `void Quit()` | Quits the program after this frame. Only views and local handlers can call it. |

## Commands

`static class Commands`

Sends commands from plain C#. The generated `PurrCommands` calls it.

| Property | What it is |
|---|---|
| `Action<string, Entity?, object[]> Sink` | Where commands go. The running game sets it. |

| Method | What it does |
|---|---|
| `void Submit(string command, Entity? entity, object[] values)` | Sends the command with this name to an entity, or to the match with none. |

## Frame

`static class Frame`

This machine's current frame. Local code only.

| Property | What it is |
|---|---|
| `float dt` | Seconds since this machine's last frame. Use it to move things outside the match, like particles and menus. Local code only. In match code, use [`Time.dt`](#time). |

## Local

`static class Local`

Spawns entities that exist only on this machine, like particles. They are never sent, and the match can't see them.

| Method | What it does |
|---|---|
| `LocalEntity Spawn<T1>(T1 a)`<br>`LocalEntity Spawn<T1, T2>(T1 a, T2 b)`<br>`LocalEntity Spawn<T1, T2, T3>(T1 a, T2 b, T3 c)`<br>`LocalEntity Spawn<T1, T2, T3, T4>(T1 a, T2 b, T3 c, T4 d)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5>(T1 a, T2 b, T3 c, T4 d, T5 e)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6, T7>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g)`<br>`LocalEntity Spawn<T1, T2, T3, T4, T5, T6, T7, T8>(T1 a, T2 b, T3 c, T4 d, T5 e, T6 f, T7 g, T8 h)` | Spawns an entity with these components on this machine only. Local code only. |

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

| Method | What it does |
|---|---|
| `void Destroy()` | Destroys the entity and its children at the end of the frame. |
| `void Send<T>(T value)` | Sends an event to the entity. |
| `bool Equals(LocalEntity other)` | Whether both are the same entity. |

## Scene

`static class Scene`

Loads and unloads scenes at the end of the tick.

| Method | What it does |
|---|---|
| `Entity Load<TScene>(TScene scene)` | Loads a scene at the end of the tick and returns its root entity. Components you pass are on the root before its `EarlySpawned` handlers run. |
| `Entity Load<TScene, T1>(TScene scene, T1 a)` | Loads a scene at the end of the tick and returns its root entity, which has this component before its `EarlySpawned` handlers run. |
| `Entity Load<TScene, T1, T2>(TScene scene, T1 a, T2 b)` | Loads a scene at the end of the tick and returns its root entity, which has these components before its `EarlySpawned` handlers run. |
| `Entity Switch<TScene>(TScene scene)` | Unloads every loaded scene, then loads this one at the end of the tick and returns its root entity. Entities outside scenes stay. |
| `Entity Switch<TScene, T1>(TScene scene, T1 a)` | Unloads every loaded scene, then loads this one at the end of the tick and returns its root entity, which has this component. Entities outside scenes stay. |
| `Entity Switch<TScene, T1, T2>(TScene scene, T1 a, T2 b)` | Unloads every loaded scene, then loads this one at the end of the tick and returns its root entity, which has these components. Entities outside scenes stay. |
| `void Unload(Entity scene)` | Unloads a scene and destroys its entities at the end of the tick. |
| `bool IsPrepared<TScene>(TScene scene)` | Whether this machine has finished loading the scene. |
| `bool IsPrepared<TScene>(TScene scene, PlayerID player)` | Whether a player has finished loading the scene, as the server knows it. |

## SnapOperations

`static class SnapOperations`

Shows a jump, like a teleport or a camera cut, right away instead of blending to it.

| Method | What it does |
|---|---|
| `void Snap(this Entity entity)` | Views show the entity's new values right away instead of blending from the old ones: call it after a teleport. |
| `void Snap<T>(this ref T value)` | Views show this new value right away instead of blending from the old one. Works on a singleton or one field: `door.angle.Snap()`. |

## Time

`struct Time`

The match's clock, the same on every machine.

| Property | What it is |
|---|---|
| `float dt` | The length of a tick in seconds. |
| `int tick` | The current tick, counting from 0. |
| `float t` | Seconds since the match started. Views see it move smoothly between ticks. To compare exact times, use `tick`. |
| `int tickRate` | Ticks per second. |
| `float maxRewind` | The `maxRewind` setting: how many seconds back physics queries can look. |
| `int seed` | The match's random seed, from 0 to 2147483647. It is different in each match and the same for every player. |

{% version range=">=0.52.0" %}
## TrackedTransform

`struct TrackedTransform`

Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`IInput`](input.md#iinput) struct. It's sent in small steps, a tenth of a millimetre unless `[Precision]` says coarser. On a bad connection it stays where it was last known, and other players' follow their motion for a moment. Set it from the tracked object's local position and rotation, so it's relative to the play area.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `TrackedTransform(Vector3 position, Quaternion rotation)` | A tracked place and rotation, relative to the play area. |

| Property | What it is |
|---|---|
| `Vector3 position` | Where it is, to a tenth of a millimetre unless `[Precision]` says coarser. |
| `Quaternion rotation` | How it's turned, to about a hundredth of a degree. |
{% endversion %}

## Transform

`struct Transform`

An entity's position, rotation and scale relative to its parent, or to the world if it has none.

| Property | What it is |
|---|---|
| `float3 localPosition` | Where it is, relative to its parent. |
| `quaternion localRotation` | Its rotation, relative to its parent. Default: `quaternion.identity`. |
| `float3 localScale` | Its size, relative to its parent. Default: `float3(1)`. |
| `float3 position` | Where it is in the world. |

## ViewTime

`struct ViewTime`

The moment a player's screen shows, between two ticks.

| Property | What it is |
|---|---|
| `int tick` | The later of the two ticks. |
| `float alpha` | How far the screen is from the tick before to `tick`, from 0 to 1. |
| `bool valid` | Whether the moment is known. |

## IComponent

`interface IComponent`

Marks a struct as a component: data an entity can have. The match keeps it the same on every machine.

## IScene

`interface IScene`

Marks a struct as a scene that [`Scene.Load`](#scene) can load. It becomes a component of the scene's root entity.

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
| `PurrTask Frames(int frames)` | Waits `frames` frames. Local code only. |
| `PurrTask Seconds(float seconds)` | Waits `seconds`. In match code it rounds to whole ticks; in local code it uses this machine's time. |

## WorkerPriority

`enum WorkerPriority`

The order in which waiting worker calls get a free thread.

| Value | What it means |
|---|---|
| `Normal` | In the order the calls came. |
| `Urgent` | Before the others. |
| `Background` | Once nothing more urgent waits. |
