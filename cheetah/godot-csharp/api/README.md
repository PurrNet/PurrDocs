---
description: "Every public type of Cheetah for Godot C#, and what each of its members does."
---

# API reference

These pages are made from the comments in the code of Cheetah 0.59.0. Your editor shows the same text when you hover over a name.

## [Attributes](attributes.md)

What marks a method or a field for the match.

| Name | What it is |
|---|---|
| [`Absolute`](attributes.md#absolute) | On an input's field: keeps its last value for as long as another player's input is late. |

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`Accumulate`](attributes.md#accumulate) | An input's field that adds up what each `SetInput` gives it, until a tick takes it: `[Accumulate] public Vector2 recoil;` or `[Accumulate] public bool jump;`. |
{% endversion %}

| Name | What it is |
|---|---|
| [`After`](attributes.md#after) | Runs this method after the named one, like `[After(nameof(Move))]`. |
| [`Asset`](attributes.md#asset) | Loads a file of the game as a static field: `[Asset("art/hero.png")] public static readonly Grid2<Color> hero;`. |
| [`Before`](attributes.md#before) | Runs this method before the named one, like `[Before(nameof(Move))]`. |
| [`Channel`](attributes.md#channel) | Sends this `[Command]` in a channel of its own, named by an enum's member: `[Channel(Channels.Uploads)]`. |
| [`Clamp`](attributes.md#clamp) | Keeps an input's field or a `[Command]`'s parameter from `min` to `max`: `[Clamp(-1, 1)] public Vector2 move;` limits each axis. |
| [`Command`](attributes.md#command) | Something a player asks of the match, like buying an item. |
| [`Default`](attributes.md#default) | Gives a struct's field a default: `[Default(100)] public int health;` is 100 wherever a value is made without setting it. |
| [`Dev`](attributes.md#dev) | Only in development builds: the editor, and a player built with development on. |
| [`DontExtrapolate`](attributes.md#dontextrapolate) | On an input's field: goes back to its default as soon as another player's input is late, so a jump isn't held down for them. |
| [`Length`](attributes.md#length) | Gives an array field a fixed size: `[Length(8)] public int[] lanes;` always has 8 elements. |
| [`Local`](attributes.md#local) | Only on this machine. |
| [`MatchResult`](attributes.md#matchresult) | What the match came to, like `[MatchResult] static RaceResult result;`: a static of a struct of yours, one for the game. |
| [`Max`](attributes.md#max) | Keeps an input's field or a `[Command]`'s parameter at `max` or less. |
| [`Min`](attributes.md#min) | Keeps an input's field or a `[Command]`'s parameter at `min` or more. |
| [`Name`](attributes.md#name) | The exact name in the model file, where the field's name differs: `[Name("Right Hand")] public Bone hand;`. |
| [`Native`](attributes.md#native) | On a standalone static method, runs compiled code synchronously on the caller's values and borrows arrays for the duration of the call. |
| [`NativeName`](attributes.md#nativename) | The name of the C function an `extern` method calls, where it isn't the method's own name. |
| [`On`](attributes.md#on) | Runs this method when `T` happens. |
| [`OnChanged`](attributes.md#onchanged) | Runs this method when the named field changes: `[OnChanged(nameof(health))] void Hurt(int before, int now)`. |
| [`Position`](attributes.md#position) | A place: a number or a vector. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`Precision`](attributes.md#precision) | How fine a [`TrackedTransform`](match.md#trackedtransform) is sent, in metres: `[Precision(0.001f)] public TrackedTransform leftFoot;` is to the millimetre. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Previous`](attributes.md#previous) | On a query row's field: the component as it was when the tick started, before any change made in this tick. |
| [`Rotation`](attributes.md#rotation) | A rotation: a quaternion, or an angle in radians. |
| [`Secret`](attributes.md#secret) | Keeps a \[Command\] on the server. |
| [`Sender`](attributes.md#sender) | On a `[Command]`'s parameter: the player who sent it, like `[Sender] PlayerID sender`. |
| [`Simulate`](attributes.md#simulate) | Runs this method every simulation tick, once per matching entity, or once if it needs none. |
| [`Snap`](attributes.md#snap) | Views see this field as the latest tick has it, instead of blended between the last two. |
| [`Sparse`](attributes.md#sparse) | Makes this component cheap to add and remove, for one that many entities gain and lose often, like a short stun. |
| [`Stage`](attributes.md#stage) | The part of the tick this method runs in. |
| [`Unordered`](attributes.md#unordered) | This `[Command]` has no order: it runs once, in whichever tick it arrives, before or after commands sent earlier. |
| [`Verified`](attributes.md#verified) | Waits for what the server confirmed, instead of what this machine predicts. |
| [`View`](attributes.md#view) | Runs this method every frame on the main thread: once per object for a simulated class, or once for a static method. |
| [`ViewCall`](attributes.md#viewcall) | Makes a call of this method from simulated code a view: `PlayHit(amount);` means `View(() => PlayHit(amount));`. |
| [`With`](attributes.md#with) | Only entities that have `T`, like `[With<Owner>]` for those a player owns. |
| [`Without`](attributes.md#without) | Only entities that don't have `T`. |
| [`WithoutOwnership`](attributes.md#withoutownership) | On a `[Command]`: only players who don't own the object can send it. |
| [`WithOwnership`](attributes.md#withownership) | On a `[Command]`: only the player who owns the object can send it. |
| [`Worker`](attributes.md#worker) | Marks a static method that does long work on a worker thread, such as building a chunk's mesh: `[Worker] static PurrTask<ChunkMesh> BuildMesh(ChunkInput input)`. |

## [Match, entities and settings](match.md)

The match, what lives in it, and how it runs.

| Name | What it is |
|---|---|
| [`Match`](match.md#match) | The match's clock. |
| [`ISimulatedNode`](match.md#isimulatednode) | Implemented by every simulated node base class. |
| [`Simulated`](match.md#simulated) | Asks the match's physics as a player saw it. |
| [`SimulatedComponent`](match.md#simulatedcomponent) | A `Node` that adds a script to the simulated node above it. |
| [`SimulatedIdentity`](match.md#simulatedidentity) | A `Node3D` that is part of the match. |
| [`SimulatedIdentity2D`](match.md#simulatedidentity2d) | A `Node2D` that is part of the match. |
| [`Entity`](match.md#entity) | An entity of the match, the same on every machine. |
| [`PlayerID`](match.md#playerid) | A player of the match. |
| [`Owner`](match.md#owner) | The player who owns an entity. |
| [`Settings`](match.md#settings) | The game's settings: `[assembly: Settings(title = "Asteroids", maxPlayers = 8)]`. |
| [`Prediction`](match.md#prediction) | How clients keep up with the match: the `prediction` setting. |
| [`EditBlock`](match.md#editblock) | The code that `world.Edit` runs on the component. |
| [`EntityOperations`](match.md#entityoperations) | Adds components to entities and removes them. |
| [`Found`](match.md#found) | What `FindAll<T>()` gives: every node or entity that has a `T`. |
| [`IRow`](match.md#irow) | Marks a struct as a query's row. |
| [`Parallel`](match.md#parallel) | Loops that run on several threads. |
| [`ParallelLoops`](match.md#parallelloops) | Runs a `foreach` on several threads: add `.Parallel()` to what it loops over. |
| [`Query`](match.md#query) | Every entity that has a row's components: loop over it with `foreach`. |
| [`RefAction`](match.md#refaction) | A step of a parallel loop that can change its row, like its `[Local]` fields in a `[View, Native]` method. |
| [`World`](match.md#world) | Reads components of any entity. |
| [`SimulatedAnimatableBody2D`](match.md#simulatedanimatablebody2d) | An `AnimatableBody2D` that is part of the match. |
| [`SimulatedAnimatableBody3D`](match.md#simulatedanimatablebody3d) | An `AnimatableBody3D` that is part of the match. |
| [`SimulatedArea2D`](match.md#simulatedarea2d) | An `Area2D` that is part of the match. |
| [`SimulatedArea3D`](match.md#simulatedarea3d) | An `Area3D` that is part of the match. |
| [`SimulatedCharacterBody2D`](match.md#simulatedcharacterbody2d) | A `CharacterBody2D` that is part of the match. |
| [`SimulatedCharacterBody3D`](match.md#simulatedcharacterbody3d) | A `CharacterBody3D` that is part of the match. |
| [`SimulatedRigidBody2D`](match.md#simulatedrigidbody2d) | A `RigidBody2D` that is part of the match. |
| [`SimulatedRigidBody3D`](match.md#simulatedrigidbody3d) | A `RigidBody3D` that is part of the match. |
| [`SimulatedStaticBody2D`](match.md#simulatedstaticbody2d) | A `StaticBody2D` that is part of the match. |
| [`SimulatedStaticBody3D`](match.md#simulatedstaticbody3d) | A `StaticBody3D` that is part of the match. |
| [`SimulatedVehicleBody3D`](match.md#simulatedvehiclebody3d) | A `VehicleBody3D` that is part of the match. |
| [`Commands`](match.md#commands) | Sends commands from plain C#. |
| [`Local`](match.md#local) | Spawns entities that exist only on this machine, like particles. |
| [`LocalEntity`](match.md#localentity) | An entity of the local world. |
| [`SnapOperations`](match.md#snapoperations) | Shows a jump, like a teleport or a camera cut, right away instead of blending to it. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`TrackedTransform`](match.md#trackedtransform) | Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`IInput`](input.md#iinput) struct. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Transform`](match.md#transform) | An entity's position, rotation and scale. |
| [`IComponent`](match.md#icomponent) | Marks a struct as a component: data an entity can have. |
| [`IScene`](match.md#iscene) | Marks a struct as a scene that `Scene.Load` can load. |
| [`ISingleton`](match.md#isingleton) | Marks a struct as a singleton: data the match has one of, like the score or the round. |
| [`PurrTask`](match.md#purrtask) | What an `async` method returns when it gives no value. |
| [`Wait`](match.md#wait) | Waits for ticks, frames or seconds in async code, with `await`. |
| [`WorkerPriority`](match.md#workerpriority) | The order in which waiting worker calls get a free thread. |

## [Events](events.md)

What a match can tell your code, and how to hear it.

| Name | What it is |
|---|---|
| [`Events`](events.md#events) | Built-in events of the match, handled with `[On<Events.Spawned>]`. |
| [`PurrEvents`](events.md#purrevents) | Hears the match's events in plain C#, for whichever entity they are sent to. |
| [`IEvent`](events.md#ievent) | Marks a struct as an event. |
| [`Stages`](events.md#stages) | Points in the tick for [`BeforeAttribute`](attributes.md#before) and [`AfterAttribute`](attributes.md#after), like `[Simulate, After(Stages.Physics)]`. |

## [Session, joining and network](session.md)

Host, join and leave a match, choose who may join, and send packets.

| Name | What it is |
|---|---|
| [`Session`](session.md#session) | This machine's connection to a match: start or join one, and see who is in it. |

{% version range=">=0.53.0" %}
| Name | What it is |
|---|---|
| [`SessionResult`](session.md#sessionresult) | How a call of [`Session.JoinAsync`](session.md#session), `OpenAsync` or `ConnectToAsync` went. |
{% endversion %}

| Name | What it is |
|---|---|
| [`DisconnectReason`](session.md#disconnectreason) | Why this machine is no longer in a match. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`LateJoiners`](session.md#latejoiners) | How a player who joins a Consensus match under way gets its state: the `lateJoiners` setting. |
{% endversion %}

| Name | What it is |
|---|---|
| [`MatchAuthenticator`](session.md#matchauthenticator) | Checks who can join. |
| [`AuthenticationResult`](session.md#authenticationresult) | The result of checking a joining player: [`AuthenticationResult.Accept`](session.md#authenticationresult) or [`AuthenticationResult.Deny`](session.md#authenticationresult). |

{% version range=">=0.59.0" %}
| Name | What it is |
|---|---|
| [`IPacket`](session.md#ipacket) | A struct players' machines send each other outside the match, like a voice chat's sound or a cursor. |
{% endversion %}

## [Visibility and endless worlds](visibility.md)

What each player is sent: hidden state, and chunks that load around players.

| Name | What it is |
|---|---|
| [`Visibility`](visibility.md#visibility) | Which players receive an entity. |
| [`VisibilityGroup`](visibility.md#visibilitygroup) | A group of players that entities and components can share. |
| [`Audience`](visibility.md#audience) | A set of players who receive state. |
| [`Chunk`](visibility.md#chunk) | A loaded chunk. |
| [`Chunks`](visibility.md#chunks) | An endless world, split into chunks that load near players. |
| [`PurrChunkViewer`](visibility.md#purrchunkviewer) | Loads the chunks around this node for a player, and sends them only those. |

## [Input and camera](input.md)

A player's keys, buttons, pointer and camera, as the match has them.

| Name | What it is |
|---|---|
| [`Devices`](input.md#devices) | The player's mouse and keyboard, for simulated code. |
| [`IInput`](input.md#iinput) | Marks a struct as the players' input: what each player does, sent every tick. |
| [`ButtonState`](input.md#buttonstate) | The state of a key or button in a tick. |
| [`InputEdges`](input.md#inputedges) | Tells when a bool of an input changed. |
| [`KeyboardDevice`](input.md#keyboarddevice) | A keyboard. |
| [`MouseDevice`](input.md#mousedevice) | A mouse. |
| [`PlayerCamera`](input.md#playercamera) | A player's camera as their input says, every tick: where it is, how it's turned and its lens. |

## [3D physics](physics.md)

The match's 3D physics: bodies, colliders, joints, cars and queries.

| Name | What it is |
|---|---|
| [`PurrMeshCollider`](physics.md#purrmeshcollider) | A collider for a mesh made in simulated code, like ground built from the match's seed. |

## [Animation](animation.md)

Animations that are part of the match.

| Name | What it is |
|---|---|
| [`PurrAnimator`](animation.md#purranimator) | The match's animator, the same on every machine. |
| [`AnimatorStateInfo`](animation.md#animatorstateinfo) | A layer's current or next state on a [`PurrAnimator`](animation.md#purranimator). |
| [`AnimatorTransitionInfo`](animation.md#animatortransitioninfo) | An active transition on a [`PurrAnimator`](animation.md#purranimator). |

## [Navigation and AI](navigation.md)

Paths, agents and behavior trees that are part of the match.

| Name | What it is |
|---|---|
| [`Navigation`](navigation.md#navigation) | Finds paths for AI in simulated code, the same on every machine. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) | Tells a node of the match the way over the scene's `NavigationRegion3D`s, the same on every machine, as Godot's `NavigationAgent3D` does: it gives the next point to go to, and the node's own code moves it there. |
{% endversion %}

| Name | What it is |
|---|---|
| [`BehaviorNode`](navigation.md#behaviornode) | A step of a [`BehaviorTree`](navigation.md#behaviortree), like `g => g.Patrol()`, or steps put together with its static methods. |
| [`BehaviorStatus`](navigation.md#behaviorstatus) | What a step of a [`BehaviorTree`](navigation.md#behaviortree) returns. |
| [`BehaviorTree`](navigation.md#behaviortree) | What an AI does each tick: try this, else that. |

## [Math, random and geometry](math.md)

Math that gives the same result on every machine.

| Name | What it is |
|---|---|
| [`Math`](math.md#math) | Math functions that give the same results on every machine. |
| [`Random`](math.md#random) | The match's random numbers, the same on every machine. |
| [`Geometry`](math.md#geometry) | Builds meshes in simulated code, the same on every machine. |

## [Files, web and data](data.md)

Save data, call a web server, and handle what can fail.

| Name | What it is |
|---|---|
| [`Failure`](data.md#failure) | What [`Results.Fail`](data.md#results) returns: the error of a method that failed. |
| [`Result`](data.md#result) | What a method of the simulation returns when it can fail but has no value: `Result<E>.Ok`, or `Fail(error)`. |
| [`Results`](data.md#results) | Makes the failures a method that returns a [`Result`](data.md#result) gives back. |

## [Testing and debugging](testing.md)

Pause a match, go back in time, and log.

| Name | What it is |
|---|---|
| [`Debug`](testing.md#debug) | Logging and assertions. |
| [`TravelInfo`](testing.md#travelinfo) | The state of time travel and replay ([`Session.Travel`](session.md#session)). |

## [More](more.md)

The rest of the public API.

{% version range=">=0.59.0" %}
| Name | What it is |
|---|---|
| [`CheetahMultiplayerPeer`](more.md#cheetahmultiplayerpeer) | Runs the code a game has for Godot's own multiplayer (`[Rpc]`, `MultiplayerSpawner`, `MultiplayerSynchronizer`) between the players of a match: set it where the game set an `ENetMultiplayerPeer`. |
{% endversion %}
