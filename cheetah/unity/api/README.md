---
description: "Every public type of Cheetah for Unity, and what each of its members does."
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
| [`Match`](match.md#match) | The match: spawn entities, send events, find objects and read its clock. |
| [`SimulatedIdentity`](match.md#simulatedidentity) | The base of a script that runs in the match. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`SimulatedPlayerIdentity`](match.md#simulatedplayeridentity) | The base of the class on each player's object: `public class Player : SimulatedPlayerIdentity<Player>`. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Entity`](match.md#entity) | An entity of the match, the same on every machine. |
| [`PlayerID`](match.md#playerid) | A player of the match. |
| [`Owner`](match.md#owner) | The player who owns an entity. |
| [`Settings`](match.md#settings) | The game's settings: `[assembly: Settings(title = "Asteroids", maxPlayers = 8)]`. |
| [`Prediction`](match.md#prediction) | How clients keep up with the match: the `prediction` setting. |
| [`Asset`](match.md#asset) | A reference to a named model asset. |
| [`EditBlock`](match.md#editblock) | The code that `world.Edit` runs on the component. |
| [`EntityOperations`](match.md#entityoperations) | Adds components to entities and removes them. |
| [`Found`](match.md#found) | What `FindAll<T>()` gives: every entity that has a `T`. |
| [`IRow`](match.md#irow) | Marks a struct as a query's row. |
| [`Parallel`](match.md#parallel) | Loops that run on several threads. |
| [`ParallelLoops`](match.md#parallelloops) | Runs a `foreach` on several threads: add `.Parallel()` to what it loops over. |
| [`Query`](match.md#query) | Every entity that has a row's components: loop over it with `foreach`. |
| [`RefAction`](match.md#refaction) | A step of a parallel loop that can change its row, like its `[Local]` fields in a `[View, Native]` method. |
| [`World`](match.md#world) | Reads components of any entity. |
| [`Application`](match.md#application) | The running program. |
| [`Commands`](match.md#commands) | Sends commands from plain C#. |
| [`Frame`](match.md#frame) | This machine's current frame. |
| [`Local`](match.md#local) | Spawns entities that exist only on this machine, like particles. |
| [`LocalEntity`](match.md#localentity) | An entity of the local world. |
| [`Scene`](match.md#scene) | Loads and unloads scenes at the end of the tick. |
| [`SnapOperations`](match.md#snapoperations) | Shows a jump, like a teleport or a camera cut, right away instead of blending to it. |
| [`Time`](match.md#time) | The match's clock, the same on every machine. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`TrackedTransform`](match.md#trackedtransform) | Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`IInput`](input.md#iinput) struct. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Transform`](match.md#transform) | An entity's position, rotation and scale relative to its parent, or to the world if it has none. |
| [`ViewTime`](match.md#viewtime) | The moment a player's screen shows, between two ticks. |
| [`IComponent`](match.md#icomponent) | Marks a struct as a component: data an entity can have. |
| [`IScene`](match.md#iscene) | Marks a struct as a scene that [`Scene.Load`](match.md#scene) can load. |
| [`ISingleton`](match.md#isingleton) | Marks a struct as a singleton: data the match has one of, like the score or the round. |
| [`PurrTask`](match.md#purrtask) | What an `async` method returns when it gives no value. |
| [`Wait`](match.md#wait) | Waits for ticks, frames or seconds in async code, with `await`. |
| [`WorkerPriority`](match.md#workerpriority) | The order in which waiting worker calls get a free thread. |

## [Events](events.md)

What a match can tell your code, and how to hear it.

| Name | What it is |
|---|---|
| [`Events`](events.md#events) | Built-in simulation events, handled with `[On<Events.Spawned>]`. |
| [`PurrEvents`](events.md#purrevents) | Subscribes plain C# to match events on this machine. |
| [`IEvent`](events.md#ievent) | Marks a struct as an event. |
| [`Stages`](events.md#stages) | Points in the tick for [`BeforeAttribute`](attributes.md#before) and [`AfterAttribute`](attributes.md#after), like `[Simulate, After(Stages.Physics)]`. |

## [Session, joining and network](session.md)

Host, join and leave a match, choose who may join, and send packets.

| Name | What it is |
|---|---|
| [`Session`](session.md#session) | This machine's connection to a match. |

{% version range=">=0.53.0" %}
| Name | What it is |
|---|---|
| [`SessionResult`](session.md#sessionresult) | How a call of [`Session.JoinAsync`](session.md#session), `OpenAsync` or `ConnectAsync` went. |
{% endversion %}

| Name | What it is |
|---|---|
| [`SessionState`](session.md#sessionstate) | Where this machine is in joining a match. |
| [`DisconnectReason`](session.md#disconnectreason) | Why this machine left a match. |
| [`PurrHostingMode`](session.md#purrhostingmode) | Who runs the game's matches, where no PurrNet network carries them. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`LateJoiners`](session.md#latejoiners) | How a player who joins a Consensus match under way gets its state: the `lateJoiners` setting. |
| [`PurrLateJoiners`](session.md#purrlatejoiners) | How a player who joins a Consensus match under way gets its state ([`PurrRunner.lateJoiners`](components.md#purrrunner)). |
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

| Name | What it is |
|---|---|
| [`IPurrNetwork`](session.md#ipurrnetwork) | Carries matches over a network of your own. |
| [`IPurrNetworkPlayers`](session.md#ipurrnetworkplayers) | A network with players of its own. |
| [`IPurrNetworkReceive`](session.md#ipurrnetworkreceive) | A network whose messages are read by another script, later in the frame than the runner. |
| [`IPurrNetworkScenes`](session.md#ipurrnetworkscenes) | A network that also loads and unloads the match's scenes. |
| [`IPurrNetworkStart`](session.md#ipurrnetworkstart) | A network that also decides when the game starts, and how. |
| [`IPurrNetworkViews`](session.md#ipurrnetworkviews) | A network with objects of its own on the GameObjects that show the match's entities. |
| [`PurrManagerNetwork`](session.md#purrmanagernetwork) | Runs matches on the connection of the project's `NetworkManager`. |
| [`PurrMatchAuthentication`](session.md#purrmatchauthentication) | The game's authenticator (`[assembly: Settings(authenticator = ...)]`, or Project Settings') on PurrNet's connection, so a player gets its PlayerID once its check accepted it. |
| [`PurrMatchTransport`](session.md#purrmatchtransport) | Runs matches on a PurrNet transport, without a `NetworkManager`. |
| [`PurrStartContext`](session.md#purrstartcontext) | Which of [`PurrStartFlags`](session.md#purrstartflags) this process is. |
| [`PurrStartFlags`](session.md#purrstartflags) | Where a [`PurrRunner`](components.md#purrrunner) starts, hosts or joins a match by itself as the game starts. |

## [Visibility and endless worlds](visibility.md)

What each player is sent: hidden state, and chunks that load around players.

| Name | What it is |
|---|---|
| [`Visibility`](visibility.md#visibility) | Controls which players can see an entity. |
| [`VisibilityGroup`](visibility.md#visibilitygroup) | An audience that several entities share. |
| [`Audience`](visibility.md#audience) | A set of players who can receive state: `All`, `None`, `Only(player)` or `From(players)`. |
| [`Chunk`](visibility.md#chunk) | A loaded chunk. |
| [`Chunks`](visibility.md#chunks) | An endless world, split into chunks that load near players. |
| [`PurrChunkViewer`](visibility.md#purrchunkviewer) | Loads the chunks around this object for a player, and sends them only those. |
| [`Shards`](visibility.md#shards) | What a sharded game can ask about the border between shards. |

## [Input and camera](input.md)

A player's keys, buttons, pointer and camera, as the match has them.

| Name | What it is |
|---|---|
| [`Devices`](input.md#devices) | The input devices: this machine's in an input's `Sample` and in views, and the player's input in match code. |
| [`IInput`](input.md#iinput) | Marks a struct as the players' input: what each player does, sent every tick. |
| [`Button`](input.md#button) | The state of a key or button in a tick. |
| [`Dpad`](input.md#dpad) | A gamepad's directional pad. |
| [`Gamepad`](input.md#gamepad) | A gamepad. |
| [`InputEdges`](input.md#inputedges) | Tells when a bool of an input changed. |
| [`Keyboard`](input.md#keyboard) | A keyboard. |
| [`Mouse`](input.md#mouse) | A mouse. |
| [`Pointer`](input.md#pointer) | The mouse or the first finger, whichever was used last. |
| [`Touch`](input.md#touch) | A finger on a touchscreen. |
| [`Touchscreen`](input.md#touchscreen) | A touchscreen and the fingers on it. |
| [`PlayerCamera`](input.md#playercamera) | A player's camera as their input says, every tick: where it is, how it's turned and its lens. |

## [3D physics](physics.md)

The match's 3D physics: bodies, colliders, joints, cars and queries.

| Name | What it is |
|---|---|
| [`PurrRigidbody`](physics.md#purrrigidbody) | A body the match's physics moves, the same on every machine. |
| [`PurrCharacterController`](physics.md#purrcharactercontroller) | A character that walks, climbs steps and slides along walls, the same on every machine. |
| [`PurrPhysics`](physics.md#purrphysics) | Checks shots against where bodies were on the shooter's screen (lag compensation). |
| [`PurrPhysicsScene`](physics.md#purrphysicsscene) | The bodies with `rewind` where they were at an earlier moment, from [`PurrPhysics.Rewind`](physics.md#purrphysics). |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`PurrCar`](physics.md#purrcar) | Drives a car by its pedals. |
| [`CarDrive`](physics.md#cardrive) | Which wheels a [`PurrCar`](physics.md#purrcar)'s throttle drives. |
{% endversion %}

| Name | What it is |
|---|---|
| [`PurrWheelCollider`](physics.md#purrwheelcollider) | A wheel of the [`PurrRigidbody`](physics.md#purrrigidbody) on this object or above it, the same on every machine. |
| [`PurrJoint`](physics.md#purrjoint) | What every 3D joint shares. |
| [`PurrCharacterJoint`](physics.md#purrcharacterjoint) | Lets a body swing and twist around a point, like a shoulder. |
| [`PurrConfigurableJoint`](physics.md#purrconfigurablejoint) | A joint you set up in the Inspector: which ways the body can move and turn, how far, and what drives it. |
| [`PurrFixedJoint`](physics.md#purrfixedjoint) | Holds two bodies together as if they were one. |
| [`PurrHingeJoint`](physics.md#purrhingejoint) | Lets a body turn around one axis, like a door. |
| [`PurrSpringJoint`](physics.md#purrspringjoint) | Pulls two bodies together like a spring when they're too far apart. |
| [`PurrMeshCollider`](physics.md#purrmeshcollider) | A collider for a mesh made in simulated code, like ground built from the match's seed. |
| [`PhysicsMirror`](physics.md#physicsmirror) | What Unity's own physics sees of the match's objects. |
| [`UnityOnlyPhysics`](physics.md#unityonlyphysics) | Keeps this object's colliders, and those under it, in Unity's own physics, so nothing in the match touches them. |

## [2D physics](physics-2d.md)

The match's 2D physics: bodies, colliders, joints and queries.

| Name | What it is |
|---|---|
| [`PurrRigidbody2D`](physics-2d.md#purrrigidbody2d) | A 2D body the match's physics moves, the same on every machine. |
| [`PurrPhysics2D`](physics-2d.md#purrphysics2d) | Checks 2D shots against where bodies were on the shooter's screen (lag compensation). |
| [`PurrPhysicsScene2D`](physics-2d.md#purrphysicsscene2d) | The 2D bodies with `rewind` where they were at an earlier moment, from [`PurrPhysics2D.Rewind`](physics-2d.md#purrphysics2d). |
| [`PurrJoint2D`](physics-2d.md#purrjoint2d) | What every 2D joint shares. |
| [`PurrAnchoredJoint2D`](physics-2d.md#purranchoredjoint2d) | What the 2D joints that hold a point of each body share. |
| [`PurrDistanceJoint2D`](physics-2d.md#purrdistancejoint2d) | Keeps two bodies a distance apart, like a rod or a rope. |
| [`PurrFixedJoint2D`](physics-2d.md#purrfixedjoint2d) | Holds two bodies together as if they were one. |
| [`PurrFrictionJoint2D`](physics-2d.md#purrfrictionjoint2d) | Slows two bodies down against each other until they move together. |
| [`PurrHingeJoint2D`](physics-2d.md#purrhingejoint2d) | Lets a body turn around a point, like a door or a wheel. |
| [`PurrSliderJoint2D`](physics-2d.md#purrsliderjoint2d) | Lets a body slide along a line, like a lift. |
| [`PurrSpringJoint2D`](physics-2d.md#purrspringjoint2d) | Keeps two bodies a distance apart with a spring. |
| [`PurrWheelJoint2D`](physics-2d.md#purrwheeljoint2d) | Holds a wheel, the connected body, on this body's suspension. |

## [Animation](animation.md)

Animations that are part of the match.

| Name | What it is |
|---|---|
| [`PurrAnimator`](animation.md#purranimator) | The match's animator, the same on every machine. |
| [`Animation`](animation.md#animation) | An animation clip. |
| [`AnimationCatalog`](animation.md#animationcatalog) | Animation clips, found by name or index. |
| [`BakedBone`](animation.md#bakedbone) | The skinning matrix of one bone in a row: its top three rows. |
| [`BakedClip`](animation.md#bakedclip) | The rows of one clip: `count` rows starting at `first`, spread evenly over `duration`. |
| [`BakedFader`](animation.md#bakedfader) | Fades an instance from one clip to another over `fadeSeconds`. |
| [`BakedFrame`](animation.md#bakedframe) | What one instance shows of a BakedPoses: its current rows, and the rows it fades from. |
| [`BakedInstance`](animation.md#bakedinstance) | One instance to draw: its transform, its frame and a tint. |
| [`BakedPoses`](animation.md#bakedposes) | The baked poses of a model. |
| [`BakedSocket`](animation.md#bakedsocket) | A point attached to a bone. |
| [`BakedVertex`](animation.md#bakedvertex) | A vertex of a mesh with bones, for an `asset Mesh<BakedVertex>` of a skinned model's file. |
| [`BlendShape`](animation.md#blendshape) | One of a model's blend shapes. |
| [`BlendShapes`](animation.md#blendshapes) | A model's blend shapes, found by name or index. |
| [`Bone`](animation.md#bone) | A bone of a skeleton: `pose[head]`. |
| [`Bones`](animation.md#bones) | A skeleton's bones, found by name or index. |
| [`BoneTransform`](animation.md#bonetransform) | A bone's transform relative to its parent. |
| [`HumanoidBone`](animation.md#humanoidbone) | A human bone, with the names and order of Unity's HumanBodyBones. |
| [`HumanoidBoneStatus`](animation.md#humanoidbonestatus) | How a human bone was assigned. |
| [`HumanoidRig`](animation.md#humanoidrig) | A reference pose, and which of its bones is each human bone. |
| [`Playback`](animation.md#playback) | What happens past a clip's end: hold the last pose ([`Clamp`](attributes.md#clamp), the default) or start over (`Loop`). |
| [`RetargetError`](animation.md#retargeterror) | Why a RetargetMap couldn't be made. |
| [`RetargetMap`](animation.md#retargetmap) | Copies poses from one humanoid skeleton to another. |
| [`Skeleton`](animation.md#skeleton) | A model's bones, with lookup by name. |
| [`SkinnedMesh`](animation.md#skinnedmesh) | An animated mesh with a skeleton. |

## [Navigation and AI](navigation.md)

Paths, agents and behavior trees that are part of the match.

| Name | What it is |
|---|---|
| [`Navigation`](navigation.md#navigation) | Finds paths for AI in simulated code, the same on every machine. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`PurrNavMeshAgent`](navigation.md#purrnavmeshagent) | Walks its object over the match's NavMesh to where a \[Simulate\] method sends it. |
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
| [`Random`](math.md#random) | A random number generator. |
| [`Geometry`](math.md#geometry) | Builds meshes in simulated code, the same on every machine. |
| [`Grid2`](math.md#grid2) | A 2D grid of cells with a fixed or open size: `cells[x, y]`, `cells.size`. |
| [`Grid3`](math.md#grid3) | A 3D grid of cells: `cells[x, y, z]`, `cells.size`. |
| [`Mesh`](math.md#mesh) | A static mesh: its vertices and triangles. |
| [`Pose`](math.md#pose) | The transform of every bone. |
| [`Vertex`](math.md#vertex) | A corner of a 2D mesh. |
| [`Vertex3`](math.md#vertex3) | A corner of a 3D mesh. |
| [`ColorExtensions`](math.md#colorextensions) | Extra methods for Color. |
| [`ListExtensions`](math.md#listextensions) | Extra methods for List&lt;T>. |
| [`RectExtensions`](math.md#rectextensions) | Extra methods for Rect. |
| [`StringExtensions`](math.md#stringextensions) | Extra methods for text. |
| [`Colors`](math.md#colors) | Makes colors from Unity.Mathematics' vectors. |

## [Files, web and data](data.md)

Save data, call a web server, and handle what can fail.

| Name | What it is |
|---|---|
| [`Clipboard`](data.md#clipboard) | This machine's clipboard. |
| [`Directory`](data.md#directory) | Reads and changes this machine's folders. |
| [`File`](data.md#file) | Reads and writes this machine's files. |
| [`IOError`](data.md#ioerror) | Why a file, storage or web call failed. |
| [`Json`](data.md#json) | Reads and writes JSON, the same on every machine. |
| [`Path`](data.md#path) | Works with path text. |
| [`Storage`](data.md#storage) | Saves data: the server's storage in match code, this machine's in local code. |
| [`StorageKeys`](data.md#storagekeys) | The keys from `await Storage.List(prefix)`. |
| [`Web`](data.md#web) | HTTP requests. |
| [`WebRequest`](data.md#webrequest) | A web request. |
| [`WebResponse`](data.md#webresponse) | The response to a web request: its status, like 200 or 404, and its body. |
| [`Failure`](data.md#failure) | What [`Results.Fail`](data.md#results) returns: the error of a method that failed. |
| [`Result`](data.md#result) | What a method of the simulation returns when it can fail but has no value: `Result<E>.Ok`, or `Fail(error)`. |
| [`Results`](data.md#results) | Makes the failures a method that returns a [`Result`](data.md#result) gives back. |

## [Runner and components](components.md)

What runs a match in your project, and the ready-made parts.

| Name | What it is |
|---|---|
| [`PurrRunner`](components.md#purrrunner) | Runs the match on this machine and shows its entities as GameObjects. |
| [`PlayerSpawner`](components.md#playerspawner) | Spawns the player prefab for each player who joins the match, and gives it to them. |
| [`IPurrSpawner`](components.md#ipurrspawner) | Makes and releases the GameObjects that show entities, in place of `Instantiate` and `Destroy`. |
| [`PurrViewRule`](components.md#purrviewrule) | Which GameObject shows an entity: the first rule whose `match` is the entity's prefab or a component it has. |
| [`CheetahStatistics`](components.md#cheetahstatistics) | Shows the match's ping, bandwidth and resimulated ticks on the screen. |

## [Testing and debugging](testing.md)

Pause a match, go back in time, and log.

| Name | What it is |
|---|---|
| [`Debug`](testing.md#debug) | Logging and assertions. |
| [`PurrTimeTravel`](testing.md#purrtimetravel) | Where the runner records a match, so you can pause, rewind and replay it. |

## [More](more.md)

The rest of the public API.

{% version range=">=0.59.0" %}
| Name | What it is |
|---|---|
| [`PurrCharacterController2D`](more.md#purrcharactercontroller2d) | Runs a character along 2D ground: over slopes, up walls and around loops. |
{% endversion %}
