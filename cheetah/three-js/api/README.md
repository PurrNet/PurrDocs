---
description: "Every public type of Cheetah for the web, and what each of its members does."
---

# API reference

These pages are made from the comments in the code of Cheetah. Your editor shows the same text when you hover over a name.

## [Decorators and helpers](attributes.md)

What marks a method or a field for the match.

| Name | What it is |
|---|---|
| [`absolute`](attributes.md#absolute) | On an input's field: while another player's input is late and guessed, the guess keeps this field as it was last, however long it goes on. |

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`accumulate`](attributes.md#accumulate) | On an input's field: each `sim.setInput` adds to it, and the next tick takes the whole sum. |
{% endversion %}

| Name | What it is |
|---|---|
| [`after`](attributes.md#after) | Runs this method after others in the tick. |
| [`before`](attributes.md#before) | Runs this method before others in the tick. |
| [`command`](attributes.md#command) | An action the page calls on an entity, like `runner.goTo(at)`. |
| [`dev`](attributes.md#dev) | Include this command in development builds and list it in the console. |
| [`dontExtrapolate`](attributes.md#dontextrapolate) | On an input's field: while another player's input is late and guessed, the guess has this field at its default from the first tick, so a jump isn't held down for others: `@dontExtrapolate jump = false`. |
| [`local`](attributes.md#local) | Only on this machine. |

{% version range=">=0.47.0" %}
| Name | What it is |
|---|---|
| [`matchResult`](attributes.md#matchresult) | What the match came to, on one static of a type of your own: who won, the scores, the places. |
{% endversion %}

| Name | What it is |
|---|---|
| [`native`](attributes.md#native) | Compile a synchronous static method, callable without starting a simulation. |
| [`on`](attributes.md#on) | Runs when the match hears `event`. |
| [`onChanged`](attributes.md#onchanged) | Runs when `field` changes. |
| [`position`](attributes.md#position) | Smooths prediction corrections on a number, Vec2 or Vec3 in views. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`precision`](attributes.md#precision) | On an input's [`TrackedTransform`](match.md#trackedtransform): how finely its place is sent, in metres from 0.0001 (what it has without this) to 0.1. |
{% endversion %}

| Name | What it is |
|---|---|
| [`rotation`](attributes.md#rotation) | Smooths corrections on a Quat or an angle in radians in views, turning the short way. |
| [`secret`](attributes.md#secret) | With [`@command`](attributes.md#command): keeps it on the server. |
| [`simulate`](attributes.md#simulate) | Runs every tick on every machine, for each matching entity. |
| [`verified`](attributes.md#verified) | With `@on(...) @local`: waits until the server confirms the event, so it never runs for a wrong prediction. |
| [`view`](attributes.md#view) | Runs every frame on this machine. |
| [`viewCall`](attributes.md#viewcall) | A View with a name: page code simulated code calls. |
| [`withOwnership`](attributes.md#withownership) | With [`@command`](attributes.md#command): only the entity's owner may send it. |
| [`worker`](attributes.md#worker) | Long work off the page's thread, as building a terrain's heights: a `static async` method that returns what it made. |
| [`defineEntity`](attributes.md#defineentity) | Declares an entity made of components: [`Simulated`](match.md#simulated) classes and physics components like [`Physics3D.Body`](physics.md#physics3dbody). |
| [`noPlayer`](attributes.md#noplayer) | No player. |
| [`Sender`](attributes.md#sender) | The player who sent a command, as its last parameter: `sender: Sender`, or `sender?: Sender` when the page calls it. |

## [Match, entities and settings](match.md)

The match, what lives in it, and how it runs.

| Name | What it is |
|---|---|
| [`Match`](match.md#match) | The match's clock, waits and match-wide events. |
| [`Simulated`](match.md#simulated) | Base class for the match's entities. |
| [`Entity`](match.md#entity) | An entity of the match, or a [`local`](attributes.md#local) one that only this machine has. |
| [`PlayerID`](match.md#playerid) | A player's number in the match, from 1. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`TrackedTransform`](match.md#trackedtransform) | Where something that's tracked is and how it's turned: a headset, a hand, a controller. |
{% endversion %}

| Name | What it is |
|---|---|
| [`WorkerPriority`](match.md#workerpriority) | Which work gets a free thread first: `"urgent"` before `"normal"` before `"background"`. |
| [`Workers`](match.md#workers) | Starts a class's [`@worker`](attributes.md#worker) where a plain call isn't enough: with this call's own priority, and a task to cancel. |
| [`WorkerStartOptions`](match.md#workerstartoptions) | What `@worker({ ... })` and `Workers.start(worker, { ... }, ...)` take. |
| [`WorkerTask`](match.md#workertask) | A worker's work that was started with [`Workers.start`](match.md#workers): awaited like a Promise (`const heights = await task`), and stopped with `cancel()`. |
| [`View`](match.md#view) | Runs page code from simulated code: `View(() => sound.play())`. |
| [`ViewOptions`](match.md#viewoptions) | Options for `View(() => ...)`. |
| [`Command`](match.md#command) | One of the game's commands, sent with `sim.send(Mark, { at })`. |
| [`Component`](match.md#component) | One of the game's components: `import { Runner } from "./game/game.js"`. |
| [`ComponentOf`](match.md#componentof) | What `entities`, `get` and a binding's `models` take: one of the module's components, a simulated class, a .purr component, or a defined entity. |
| [`ComponentRows`](match.md#componentrows) | A batch of blended values. |
| [`DefinedEntity`](match.md#definedentity) | An entity declared with `defineEntity({ ... })`. |
| [`EntityDefinition`](match.md#entitydefinition) | The named components of an entity in `defineEntity({ ... })`. |
| [`EntityHandle`](match.md#entityhandle) | An entity handle: a spawned [`defineEntity`](attributes.md#defineentity) instance, a joint or a [`Simulated`](match.md#simulated) object. |
| [`EntityInstance`](match.md#entityinstance) | A live entity made from [`defineEntity`](attributes.md#defineentity). |
| [`EntitySlot`](match.md#entityslot) | One component in `defineEntity({ ... })`: a [`Simulated`](match.md#simulated) class or a built-in component. |
| [`EntitySpawnValues`](match.md#entityspawnvalues) | What `EntityDef.spawn(...)` takes: fields for each component, plus position, rotation and owner. |
| [`EntityTarget`](match.md#entitytarget) | Anything that names an entity in simulated code, for joints, a query's `ignore` and `inside(sensor)`. |

{% version range=">=0.38.0" %}
| Name | What it is |
|---|---|
| [`FieldOf`](match.md#fieldof) | The names `get` takes for one field of `V`: a component's fields, or a simulated class's own and those of the classes above it. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FieldsOf`](match.md#fieldsof) | A simulated class's own fields, without its methods. |
| [`Game`](match.md#game) | The built game: `import { game } from "./game/game.js"`. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`GameEvent`](match.md#gameevent) | One of the game's events, heard with `sim.on(Hit, (hit, target) => ...)`. |
{% endversion %}

| Name | What it is |
|---|---|
| [`GameFile`](match.md#gamefile) | A file of the game's build. |
| [`PhysicsComponent`](match.md#physicscomponent) | A built-in component, like `new Physics3D.Body(...)`, used in [`defineEntity`](attributes.md#defineentity). |
| [`Rotation`](match.md#rotation) | A quaternion. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`SharedComponent`](match.md#sharedcomponent) | A component of the project's .purr files, like `Duel.Player`. |
{% endversion %}

| Name | What it is |
|---|---|
| [`SimulatedClass`](match.md#simulatedclass) | A class that extends Simulated. |
| [`Singleton`](match.md#singleton) | One of the game's singletons. |
| [`SlotOverride`](match.md#slotoverride) | The fields `spawn` can set on one component. |
| [`SpawnValues`](match.md#spawnvalues) | What a simulated class's `spawn` takes: its fields, position, rotation and owner. |

## [Events](events.md)

What a match can tell your code, and how to hear it.

| Name | What it is |
|---|---|
| [`Events`](events.md#events) | Built-in events to hear with `@on(Events.X)`. |
| [`EventValues`](events.md#eventvalues) | The values to send an event with. |
| [`MatchEvent`](events.md#matchevent) | An event in the match. |
| [`OrderTarget`](events.md#ordertarget) | A method (`Wolf.prototype.move`), a simulated class (`Sheep`), a stage ([`Stages.Tick`](events.md#stages)), or an arrow that returns one (`() => Ball.prototype.first`). |
| [`Stage`](events.md#stage) | A part of the tick to use with [`@before`](attributes.md#before) and [`@after`](attributes.md#after), like [`Stages.Tick`](events.md#stages). |
| [`Stages`](events.md#stages) | Parts of the tick to use with [`@before`](attributes.md#before) and [`@after`](attributes.md#after). |

## [Session, joining and network](session.md)

Host, join and leave a match, choose who may join, and send packets.

| Name | What it is |
|---|---|
| [`Session`](session.md#session) | Opens, joins, leaves and manages the page's match. |

{% version range=">=0.53.0" %}
| Name | What it is |
|---|---|
| [`SessionResult`](session.md#sessionresult) | How a call of [`Session.join`](session.md#session) or [`Session.open`](session.md#session) went. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Simulation`](session.md#simulation) | A running game: reads what the match shows this frame, hears its events and sends it commands. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`ListenOptions`](session.md#listenoptions) | How `sim.on` hears an event. |
{% endversion %}

| Name | What it is |
|---|---|
| [`LoadOptions`](session.md#loadoptions) | Options for [`Simulation.load`](session.md#simulation). |
| [`Status`](session.md#status) | The session as of the last frame. |
| [`Disconnected`](session.md#disconnected) | What [`Session.onDisconnected`](session.md#session) gets. |
| [`DisconnectReason`](session.md#disconnectreason) | Why this machine is no longer in a match. |

{% version range=">=0.56.0" %}
| Name | What it is |
|---|---|
| [`HostingMode`](session.md#hostingmode) | Who runs a match: see [`LoadOptions.hosting`](session.md#loadoptions). |
{% endversion %}

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`LateJoiners`](session.md#latejoiners) | How this page joins a Consensus match that's under way. |
{% endversion %}

| Name | What it is |
|---|---|
| [`MatchAuthenticator`](session.md#matchauthenticator) | Checks who can join a match, like with a login token or a password. |
| [`AuthenticationResult`](session.md#authenticationresult) | The result of checking a joining player: `AuthenticationResult.accept(account)` or `.deny("why")`. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`MatchPacket`](session.md#matchpacket) | A packet that goes from one player's page to others' outside the match, as soon as it can and with no promise that it arrives: voice, a cursor, a ping on a map. |
| [`PacketClass`](session.md#packetclass) | A class of packet, as [`Session.onPacket`](session.md#session) takes it. |
{% endversion %}

| Name | What it is |
|---|---|
| [`PurrError`](session.md#purrerror) | What the packages throw. |
| [`PurrErrorCode`](session.md#purrerrorcode) | What went wrong, as a code to test: `if (error.code === "PWB0004")`. |

## [Visibility and endless worlds](visibility.md)

What each player is sent: hidden state, and chunks that load around players.

| Name | What it is |
|---|---|
| [`Visibility`](visibility.md#visibility) | Controls which players receive entities and components. |
| [`VisibilityGroup`](visibility.md#visibilitygroup) | A group of players that entities can share, made with [`Visibility.createGroup`](visibility.md#visibility). |
| [`Audience`](visibility.md#audience) | A set of players who receive something. |
| [`Chunk`](visibility.md#chunk) | A loaded chunk passed to `@on(Chunks.Loading)` and `@on(Chunks.Unloading)` handlers. |
| [`Chunks`](visibility.md#chunks) | An endless world, split into chunks that load near players. |
| [`Int3`](visibility.md#int3) | Three integer coordinates (e.g. a chunk index or chunk viewer radius). |

## [Input and camera](input.md)

A player's keys, buttons, pointer and camera, as the match has them.

| Name | What it is |
|---|---|
| [`Devices`](input.md#devices) | The player's devices, read in an input's `sample`. |
| [`Input`](input.md#input) | A player's input. |
| [`Button`](input.md#button) | A button or key, as of this tick. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`ConsoleKey`](input.md#consolekey) | A key that can open the dev console (`Simulation.load({ consoleKey })`), as `KeyboardEvent.code` names it. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Camera`](input.md#camera) | The camera the page draws the game with, as the player's own machine has it each tick (with `@purrnet/three`, the camera the scene was last drawn with). |
| [`PlayerCamera`](input.md#playercamera) | A player's camera, as their input says: every input carries the camera its player's page draws with, rounded to a tenth of a millimetre and 1/16777216 of a turn, so any machine knows what each player sees. |
| [`Ray`](input.md#ray) | A ray in the world: where it starts and the way it goes (a unit vector). |
| [`Screen`](input.md#screen) | The game's screen on the player's machine: the canvas, or the page's window. |

## [3D physics](physics.md)

The match's 3D physics: bodies, colliders, joints, cars and queries.

| Name | What it is |
|---|---|
| [`Physics3D`](physics.md#physics3d) | 3D deterministic physics (Box3D). |
| [`PurrMeshCollider`](physics.md#purrmeshcollider) | Runtime procedural 3D triangle mesh collider (Box3D.MeshCollider) in simulated code. |

## [2D physics](physics-2d.md)

The match's 2D physics: bodies, colliders, joints and queries.

| Name | What it is |
|---|---|
| [`Physics2D`](physics-2d.md#physics2d) | 2D deterministic physics (Box2D). |
| [`BodyType`](physics-2d.md#bodytype) | How a physics body moves in the simulation. |

## [Animation](animation.md)

Animations that are part of the match.

| Name | What it is |
|---|---|
| [`PurrAnimator`](animation.md#purranimator) | Deterministic match animator (`Animator.Animated`). |
| [`PurrAnimatorOptions`](animation.md#purranimatoroptions) | What `new PurrAnimator()` takes. |
| [`AnimatorBlend1DChildDef`](animation.md#animatorblend1dchilddef) | One of the clips a 1D blend tree blends. |
| [`AnimatorBlend1DDef`](animation.md#animatorblend1ddef) | Clips blended by one parameter, like walk and run by a speed. |
| [`AnimatorClipEventDef`](animation.md#animatorclipeventdef) | An event sent when a state or a clip has played this far. |
| [`AnimatorConditionDef`](animation.md#animatorconditiondef) | Condition clause: `"triggerOrBool"`, `"!bool"`, or `["param", op, value]`. |
| [`AnimatorConditionOp`](animation.md#animatorconditionop) | How a condition compares a parameter with its value. |
| [`AnimatorController`](animation.md#animatorcontroller) | Deterministic animator controller baked at build time by `@purrnet/vite` into `Animator.Controller`. |
| [`AnimatorControllerDef`](animation.md#animatorcontrollerdef) | What [`AnimatorController.define`](animation.md#animatorcontroller) takes: the parameters and the layers. |
| [`AnimatorLayerDef`](animation.md#animatorlayerdef) | A layer: its states and the transitions between them. |
| [`AnimatorParamDef`](animation.md#animatorparamdef) | A parameter: what it holds, or that with the value it starts with. |
| [`AnimatorParamKind`](animation.md#animatorparamkind) | What a parameter holds. |
| [`AnimatorStateDef`](animation.md#animatorstatedef) | A state of a layer: what it plays, how fast, and whether it loops. |
| [`AnimatorStateInfo`](animation.md#animatorstateinfo) | Snapshot of a layer's current or next state on a [`PurrAnimator`](animation.md#purranimator) (`Animator.StateInfo`). |
| [`AnimatorTransitionDef`](animation.md#animatortransitiondef) | A way from one state to another, and when it is taken. |
| [`AnimatorTransitionInfo`](animation.md#animatortransitioninfo) | Snapshot of an active transition on a [`PurrAnimator`](animation.md#purranimator) (`Animator.TransitionInfo`). |

## [Navigation and AI](navigation.md)

Paths, agents and behavior trees that are part of the match.

| Name | What it is |
|---|---|
| [`Navigation`](navigation.md#navigation) | Finds ways over the ground of the match, the same on every machine. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`PurrNavMeshAgent`](navigation.md#purrnavmeshagent) | Walks its entity over the ground of the match, which [`Navigation.setGround`](navigation.md#navigation) lays, to where a simulated method sends it, and around the other agents and what's in the way. |
| [`PurrNavMeshAgentOptions`](navigation.md#purrnavmeshagentoptions) | What `new PurrNavMeshAgent()` takes. |
{% endversion %}

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`PurrNavMeshLink`](navigation.md#purrnavmeshlink) | A way from one place on the match's ground to another: paths lead over it, and agents cross it by themselves. |
| [`PurrNavMeshLinkOptions`](navigation.md#purrnavmeshlinkoptions) | What `new PurrNavMeshLink()` takes, and [`Navigation.setLinks`](navigation.md#navigation) for each link. |
| [`PurrNavMeshObstacle`](navigation.md#purrnavmeshobstacle) | Something in the way on the match's ground, which agents go around: a crate, or a door, with `carving` on, whose hole every path goes around. |
| [`PurrNavMeshObstacleOptions`](navigation.md#purrnavmeshobstacleoptions) | What `new PurrNavMeshObstacle()` takes. |
| [`NavMeshObstacleShape`](navigation.md#navmeshobstacleshape) | What a [`PurrNavMeshObstacle`](navigation.md#purrnavmeshobstacle) is like, by the names of Unity's. |
| [`OffMeshLinkData`](navigation.md#offmeshlinkdata) | A link as an agent has it: the one it's on (`agent.currentOffMeshLinkData`), or the next on its way (`agent.nextOffMeshLinkData`). |
{% endversion %}

| Name | What it is |
|---|---|
| [`BehaviorNode`](navigation.md#behaviornode) | A compile-time behavior tree node: a composite/decorator or a leaf arrow (`g => g.attack()`). |
| [`BehaviorStatus`](navigation.md#behaviorstatus) | Result of a behavior tree leaf or tree tick. |
| [`BehaviorTree`](navigation.md#behaviortree) | A deterministic behavior tree declared as a `static readonly` field on a [`Simulated`](match.md#simulated) class. |

{% version range="<0.52.0" %}
| Name | What it is |
|---|---|
| [`StateMachine`](navigation.md#statemachine) | A state machine over an enum field of a [`Simulated`](match.md#simulated) class, declared as a `static readonly` field: |
{% endversion %}

## [Math, random and geometry](math.md)

Math that gives the same result on every machine.

| Name | What it is |
|---|---|
| [`f32`](math.md#f32) | A 32-bit float. |
| [`i32`](math.md#i32) | A 32-bit whole number, like `hp: i32 = 3`. |
| [`Quat`](math.md#quat) | A rotation. |
| [`Vec2`](math.md#vec2) | A 2D point or direction. |
| [`Vec3`](math.md#vec3) | A 3D point or direction. |
| [`Vector2`](math.md#vector2) | A float2 or int2. |
| [`Vector3`](math.md#vector3) | A float3 or int3. |
| [`Vector4`](math.md#vector4) | A float4 or int4. |
| [`Geometry`](math.md#geometry) | Builds meshes in simulated code, the same on every machine. |

## [Testing and debugging](testing.md)

Pause a match, go back in time, and log.

| Name | What it is |
|---|---|
| [`HotReloadDetail`](testing.md#hotreloaddetail) | Payload of the `purr:reload` custom event dispatched during Vite live hot reload. |
| [`TimeTravelOptions`](testing.md#timetraveloptions) | Time travel options for [`Simulation.load`](session.md#simulation). |
| [`TravelInfo`](testing.md#travelinfo) | State of time travel and replay (`sim.travel`). |

## [Drawing packages](drawing.md)

What shows a match with your engine: a model for each entity, moved to where the match has it.

| Name | What it is |
|---|---|
| [`ModelFactory`](drawing.md#modelfactory) | Makes the model for one entity. |
| [`Simulation`](drawing.md#simulation) | Runs the game and shows its entities with Three.js models. |
| [`ThreeLoadOptions`](drawing.md#threeloadoptions) | Options for [`Simulation.load`](session.md#simulation), with the scene for the game's models. |
| [`Entities`](drawing.md#entities) | Shows each entity of a class with what its function returns, in a group the match moves every frame. |
| [`EntitiesProps`](drawing.md#entitiesprops) | What `<Entities>` takes. |
| [`Shows`](drawing.md#shows) | What `<Entities of={...}>` hands its function: the class's object, or the entity. |
| [`Simulation`](drawing.md#simulation-2) | Runs the game while it's mounted, a frame of it before each of the canvas's. |
| [`SimulationProps`](drawing.md#simulationprops) | What `<Simulation>` takes: the game, and [`Simulation.load`](session.md#simulation)'s options, which are read once, as it loads. |
| [`useMatch`](drawing.md#usematch) | What `read` returns of the match, or undefined until it has loaded. |
| [`useSimulation`](drawing.md#usesimulation) | The running simulation, or null until it has loaded. |
| [`BabylonLoadOptions`](drawing.md#babylonloadoptions) | Options for [`Simulation.load`](session.md#simulation), with the scene the game's models are in. |
| [`ModelFactory`](drawing.md#modelfactory-2) | Makes the model for one entity. |
| [`Simulation`](drawing.md#simulation-3) | Runs the game and shows its entities with Babylon.js meshes. |
| [`Model`](drawing.md#model) | What can show an entity: a game object with a place, like a Sprite, a Container, a Rectangle or a Text. |
| [`ModelFactory`](drawing.md#modelfactory-3) | Makes the model for one entity. |
| [`PhaserLoadOptions`](drawing.md#phaserloadoptions) | Options for [`Simulation.load`](session.md#simulation), with the scene the game's models are in. |
| [`Simulation`](drawing.md#simulation-4) | Runs the game and shows its entities with Phaser's game objects. |
| [`ModelFactory`](drawing.md#modelfactory-4) | Makes the model for one entity. |
| [`PixiLoadOptions`](drawing.md#pixiloadoptions) | Options for [`Simulation.load`](session.md#simulation), with the scene for the game's models. |
| [`Simulation`](drawing.md#simulation-5) | Runs the game and shows its entities with PixiJS. |

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`ModelFactory`](drawing.md#modelfactory-5) | Makes the model for one entity. |
| [`Pixi3DLoadOptions`](drawing.md#pixi3dloadoptions) | Options for [`Simulation.load`](session.md#simulation), with the view the game's models are in. |
| [`Simulation`](drawing.md#simulation-6) | Runs the game and shows its entities with PixiJS 3D. |
{% endversion %}

## [Consensus from your server](consensus.md)

Make ranked matches from your own server, and read who won.

{% version range=">=0.51.0" %}
| Name | What it is |
|---|---|
| [`Check`](consensus.md#check) | What a match came to when it was run again. |
| [`CheckUsage`](consensus.md#checkusage) | What purrnet.dev's checks of the project took this month (UTC). |
| [`ConsensusError`](consensus.md#consensuserror) | purrnet.dev refused or couldn't be reached. |
| [`ConsensusMatch`](consensus.md#consensusmatch) | A match as purrnet.dev keeps it. |
| [`ConsensusServer`](consensus.md#consensusserver) | Consensus from your own servers: makes matches for your players, reads the project's matches, and finds out what each one came to. |
| [`ConsensusServerOptions`](consensus.md#consensusserveroptions) | What `new ConsensusServer()` takes. |
{% endversion %}

{% version range=">=0.54.0" %}
| Name | What it is |
|---|---|
| [`Control`](consensus.md#control) | A field a player can send. |
| [`Controls`](consensus.md#controls) | What a player of the game can do. |
| [`Fields`](consensus.md#fields) | Values by the names of their fields. |
{% endversion %}

{% version range=">=0.51.0" %}
| Name | What it is |
|---|---|
| [`HostedCheck`](consensus.md#hostedcheck) | A check of purrnet.dev's. |
| [`MadeMatch`](consensus.md#madematch) | A match you made, with the passes its players join with. |
| [`NewMatch`](consensus.md#newmatch) | A match to make for players your matchmaker put together. |
{% endversion %}

{% version range=">=0.54.0" %}
| Name | What it is |
|---|---|
| [`NewPlay`](consensus.md#newplay) | How a new match starts. |
| [`PlayableBuild`](consensus.md#playablebuild) | A build of the game that matches can be played in: its replay file (`.prw`), made by `purr replay`. |
| [`PlayedMatch`](consensus.md#playedmatch) | A match between two ticks. |
| [`PlayedRecording`](consensus.md#playedrecording) | A played match as [`Replay.run`](consensus.md#replay), [`PlayableBuild.resume`](consensus.md#playablebuild) and the replay viewer take one. |
| [`PlayOptions`](consensus.md#playoptions) | How a match is played. |
{% endversion %}

{% version range=">=0.51.0" %}
| Name | What it is |
|---|---|
| [`readResult`](consensus.md#readresult) | The result with each player named by `name`, which is given the player's number: 1 for the first seat, as [`PlayerID`](match.md#playerid) says it in the game. |
| [`readWebhook`](consensus.md#readwebhook) | The match a message to your webhook is about, or null for a test. |
{% endversion %}

{% version range=">=0.54.0" %}
| Name | What it is |
|---|---|
| [`Recorded`](consensus.md#recorded) | What a recorded match says of itself. |
{% endversion %}

{% version range=">=0.51.0" %}
| Name | What it is |
|---|---|
| [`Replay`](consensus.md#replay) | One build's replay file (`.prw`), compiled once and then run for as many of its matches as you like. |
| [`ReplayMatch`](consensus.md#replaymatch) | What a replay needs to know of a match besides its inputs. |
{% endversion %}

{% version range=">=0.54.0" %}
| Name | What it is |
|---|---|
| [`Value`](consensus.md#value) | A value as the game's code has it: a vector as `{ x, y }` (or `[x, y]`, to send one), an enum by its member's name, an entity as `"12/3"`. |
{% endversion %}

{% version range=">=0.51.0" %}
| Name | What it is |
|---|---|
| [`Webhook`](consensus.md#webhook) | The address of yours that purrnet.dev tells of each match once it's over, and once it's checked. |
{% endversion %}

## [Vite plugin and server](build.md)

Build the game with Vite, and run its dedicated server.

| Name | What it is |
|---|---|
| [`buildDedicatedServer`](build.md#builddedicatedserver) | Builds a project's simulated TypeScript into a native dedicated server. |
| [`BuildServerOptions`](build.md#buildserveroptions) | Simulation settings override the production build's purr(...) options in vite.config. |
| [`BuiltServer`](build.md#builtserver) | What [`buildDedicatedServer`](build.md#builddedicatedserver) made. |
| [`default`](build.md#default) | The Vite plugin: builds the project's simulated classes into the game as you save, and for `vite build`. |
| [`PurrOptions`](build.md#purroptions) | What the `purr(...)` plugin takes in vite.config. |
| [`RunServerOptions`](build.md#runserveroptions) | How a built server runs. |
| [`serverArgs`](build.md#serverargs) | Command line arguments for a dedicated server. |
| [`serverEnv`](build.md#serverenv) | Environment for a dedicated server: `process.env`, `relay` (`PURR_RELAY`), `projectKey` (`PURR_PROJECT_KEY`) and `env`. |
| [`spawnDedicatedServer`](build.md#spawndedicatedserver) | Starts a built dedicated server with `stdio: "pipe"`. |
