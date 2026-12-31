---
description: "Every public type of Cheetah for Unreal, and what each of its members does."
---

# API reference

These pages are made from the comments in the code of Cheetah. Your editor shows the same text when you hover over a name.

## [Macros](attributes.md)

What marks a method or a field for the match.

| Name | What it is |
|---|---|
| [`COMMAND`](attributes.md#command) | What a player asks of the match, and who may: COMMAND(WithOwnership), the Actor's owner; COMMAND(WithSender), whoever its first parameter says. |
| [`ON`](attributes.md#on) | When the match says it: ON(Spawned), ON(Damage) for a USTRUCT FDamage that derives from FMatchEvent. |
| [`ON_CHANGED`](attributes.md#onchanged) | When a UPROPERTY of the class changed, after everything else in the tick: ON_CHANGED(Hp) void Weaken(int32 Was). |
| [`SIMULATE`](attributes.md#simulate) | Each tick of the match: SIMULATE(), SIMULATE(WithOwner), SIMULATE(After = Method), SIMULATE(Before = Method). |
| [`VIEW_CALL`](attributes.md#viewcall) | A method of this machine's that simulated code calls: VIEW_CALL() UFUNCTION() void PlayHit(int32 Amount). |

## [Match, entities and settings](match.md)

The match, what lives in it, and how it runs.

| Name | What it is |
|---|---|
| [`Match`](match.md#match) | The match, for simulated code. |
| [`ASimulatedActor`](match.md#asimulatedactor) | An Actor the match simulates. |
| [`USimulatedComponent`](match.md#usimulatedcomponent) | A part of a simulated Actor, with UPROPERTYs of the match's and SIMULATE, ON and COMMAND methods of its own: health, an inventory, anything several Actors have. |
| [`FPurrEntity`](match.md#fpurrentity) | An entity of the match, the same for its whole life. |
| [`FPlayerID`](match.md#fplayerid) | A player of the match. |
| [`UPurrSettings`](match.md#upurrsettings) | Project Settings > Plugins > PurrNet Cheetah. |

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`EPurrPrediction`](match.md#epurrprediction) | How players' machines keep up with the match. |
{% endversion %}

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`FTrackedTransform`](match.md#ftrackedtransform) | Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a UPROPERTY of your FMatchInput. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FMatchTask`](match.md#fmatchtask) | What a simulated method that waits returns: FMatchTask Reload() { co_await Match::Wait(1.5f); Ammo = 6; }. |

{% version range=">=0.47.0" %}
| Name | What it is |
|---|---|
| [`FMatchResult`](match.md#fmatchresult) | What the match's result derives from: who won, the scores, how long it took. |
{% endversion %}

## [Events](events.md)

What a match can tell your code, and how to hear it.

| Name | What it is |
|---|---|
| [`FMatchEvent`](events.md#fmatchevent) | What an event of the match derives from. |

{% version range=">=0.37.0" %}
| Name | What it is |
|---|---|
| [`FConstraintBroken`](events.md#fconstraintbroken) | ON(ConstraintBroken): a Physics Constraint that held this Actor broke, as its Linear or Angular Breakable says. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FHit`](events.md#fhit) | ON(Hit): this Actor's body met another's faster than 1 m a second, each tick they go on meeting that fast. |
| [`FParted`](events.md#fparted) | ON(Parted): they stopped touching. |
| [`FTouched`](events.md#ftouched) | ON(Touched): this Actor's collision started touching another's, or one that overlaps was entered. |

## [Session, joining and network](session.md)

Host, join and leave a match, choose who may join, and send packets.

| Name | What it is |
|---|---|
| [`EPurrSessionState`](session.md#epurrsessionstate) | Where this machine is with its match. |

{% version range=">=0.53.0" %}
| Name | What it is |
|---|---|
| [`FPurrSessionResult`](session.md#fpurrsessionresult) | How Open, Join or ConnectTo went. |
{% endversion %}

| Name | What it is |
|---|---|
| [`Session`](session.md#session) | This machine's place in the match, for its own code: Tick, an input event, a widget. |
| [`UPurrMatch`](session.md#upurrmatch) | The match this game instance runs: started from the build purr made of the project's simulated code, stepped every frame, its entities' places put on the Actors that show them. |
| [`EPurrDisconnectReason`](session.md#epurrdisconnectreason) | Why a machine left a match, with the values of purr's DisconnectReason. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`FPurrConnected`](session.md#fpurrconnected) | This machine is in a match. |
| [`FPurrDisconnected`](session.md#fpurrdisconnected) | This machine left a match, was sent out of it, or failed to join one: why, and a message in words to show the player. |
| [`FPurrHostChanged`](session.md#fpurrhostchanged) | Another machine hosts the match now: bServer says if that is this one. |
| [`FPurrPlayerChanged`](session.md#fpurrplayerchanged) | A player came or left. |
| [`FPurrRoomChanged`](session.md#fpurrroomchanged) | The code others join the match with, or empty where they can't. |
{% endversion %}

| Name | What it is |
|---|---|
| [`EPurrHostingMode`](session.md#epurrhostingmode) | Who runs this game's matches. |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`EPurrLateJoiners`](session.md#epurrlatejoiners) | How a player who joins a Consensus match under way gets its state. |
{% endversion %}

| Name | What it is |
|---|---|
| [`UMatchAuthenticator`](session.md#umatchauthenticator) | Who may join a match. |
| [`FJoiningPlayer`](session.md#fjoiningplayer) | A player waiting to be let into the match: give it back to Accept or Deny. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`FMatchPacket`](session.md#fmatchpacket) | What a packet derives from: what one player's machine tells others' outside the match, as a voice chat's sound. |
{% endversion %}

{% version range=">=0.42.0" %}
| Name | What it is |
|---|---|
| [`EPurrStartFlags`](session.md#epurrstartflags) | The games that the start flags name. |
{% endversion %}

## [Visibility and endless worlds](visibility.md)

What each player is sent: hidden state, and chunks that load around players.

| Name | What it is |
|---|---|
| [`FVisibilityGroup`](visibility.md#fvisibilitygroup) | An audience several Actors share, by Visibility::CreateGroup: who joins or leaves it is shown or hidden all of them. |
| [`Visibility`](visibility.md#visibility) | Who is shown what, for simulated code. |
| [`FAudience`](visibility.md#faudience) | Which players are shown something of the match: FAudience::Only(OwnerId). |
| [`Chunks`](visibility.md#chunks) | An endless world, for simulated code. |
| [`FMatchChunk`](visibility.md#fmatchchunk) | One chunk of an endless world, as it was when it was handed over (Chunks). |
| [`FChunkLoading`](visibility.md#fchunkloading) | ON(ChunkLoading): a player came near a chunk there wasn't. |
| [`FChunkUnloading`](visibility.md#fchunkunloading) | ON(ChunkUnloading): nobody has been near a chunk for Chunks::Linger ticks, and it goes the next tick. |

## [Input and camera](input.md)

A player's keys, buttons, pointer and camera, as the match has them.

| Name | What it is |
|---|---|
| [`FMatchInput`](input.md#fmatchinput) | What the game's own input derives from: what its player does, as this machine's code says it, where devices alone don't, such as the way the camera looks. |
| [`Input`](input.md#input) | The devices, camera and screen of the player whose Actor this is, for simulated code. |
| [`FPlayerCamera`](input.md#fplayercamera) | What a player sees, as their machine said with its input: FPlayerCamera::Of(Player), in simulated code. |

## [3D physics](physics.md)

The match's 3D physics: bodies, colliders, joints, cars and queries.

| Name | What it is |
|---|---|
| [`EPurrBodyType`](physics.md#epurrbodytype) | What moves a Purr Body. |
| [`UPurrBodyComponent`](physics.md#upurrbodycomponent) | Makes a simulated Actor a body of the match's physics, the same on every machine. |

{% version range=">=0.42.0" %}
| Name | What it is |
|---|---|
| [`EPurrPlane`](physics.md#epurrplane) | The plane a Purr Body is held to, for a 2D game. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FCapsuleMove`](physics.md#fcapsulemove) | What Match::MoveCapsule met. |

{% version range=">=0.37.0" %}
| Name | What it is |
|---|---|
| [`FActorsToIgnore`](physics.md#factorstoignore) | Who a trace or an overlap of the match's passes by: an Actor, {this, Mate}, a TArray of Actors, or nullptr. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FMatchRewind`](physics.md#fmatchrewind) | The match's collision as a player saw it: FMatchRewind Past; if (Match::Rewind(Past) && Past.LineTrace(Hit, From, To, this)) ... |
| [`FPurrWheelFriction`](physics.md#fpurrwheelfriction) | How hard a tire holds by how much it slides, one way along the ground: it rises to ExtremumValue at ExtremumSlip, falls to AsymptoteValue at AsymptoteSlip, and stays there. |
| [`UPurrWheelComponent`](physics.md#upurrwheelcomponent) | A wheel of a simulated Actor that has a Purr Body, the same on every machine: a spring that holds the body up, and a tire that a motor turns, a brake stops and the ground drags. |

## [Animation](animation.md)

Animations that are part of the match.

{% version range=">=0.37.0" %}
| Name | What it is |
|---|---|
| [`UPurrAnimatorComponent`](animation.md#upurranimatorcomponent) | Plays an Animation Blueprint in the match: its state machines run in simulated code's ticks, the same on every machine, so a hit is held against the pose everyone sees. |
| [`FAnimatorStateInfo`](animation.md#fanimatorstateinfo) | What a layer of an animator plays, or goes on to. |
| [`FAnimatorTransitionInfo`](animation.md#fanimatortransitioninfo) | Where a layer of an animator is between two states. |
{% endversion %}

## [Navigation and AI](navigation.md)

Paths, agents and behavior trees that are part of the match.

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`FMatchNavigation`](navigation.md#fmatchnavigation) | Paths over the ground that the level's Nav Mesh Bounds Volumes have made in the editor: FMatchNavigation::FindPath(From, To, Corners). |
{% endversion %}

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`EMatchNavShape`](navigation.md#ematchnavshape) | What an FMatchNavObstacle is like. |
{% endversion %}

| Name | What it is |
|---|---|
| [`EPathStatus`](navigation.md#epathstatus) | What FMatchNavMesh::FindPath found. |

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`FMatchNavAgent`](navigation.md#fmatchnavagent) | The ground made for one of the project's agents, by its name in Project Settings > Navigation System: FMatchNavigation::For(TEXT("Large")). |
{% endversion %}

| Name | What it is |
|---|---|
| [`FMatchNavMesh`](navigation.md#fmatchnavmesh) | What the match's AI walks over: Nav = FMatchNavMesh::FromMesh(Ground), then Nav.FindPath(From, To, Corners). |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`FMatchNavObstacle`](navigation.md#fmatchnavobstacle) | What an Actor blocks of the ground from code, in the Actor's own space: FMatchNavObstacle Crate; Crate.BoxExtent = FVector(60, 60, 50); FMatchNavigation::SetObstacle(this, Crate). |
{% endversion %}

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`FPurrWay`](navigation.md#fpurrway) | The way a Purr Path Following goes, as the match has it: that component's alone. |
{% endversion %}

| Name | What it is |
|---|---|
| [`EBehaviorStatus`](navigation.md#ebehaviorstatus) | How a behavior tree's leaf went this tick. |
| [`TBehaviorTree`](navigation.md#tbehaviortree) | A behavior tree of a simulated class: what its Actor tries each tick, in what order. |
| [`TStateMachine`](navigation.md#tstatemachine) | A state machine over an enum UPROPERTY of a simulated class: set the field to change state. |

## [Math, random and geometry](math.md)

Math that gives the same result on every machine.

| Name | What it is |
|---|---|
| [`FMatchMesh`](math.md#fmatchmesh) | A mesh made in simulated code, the same to the bit on every machine: Ground.AddGrid(FVector::ZeroVector, FVector2D(1600, 1600), FIntPoint(8, 8), Heights). |

## [Runner and components](components.md)

What runs a match in your project, and the ready-made parts.

{% version range=">=0.42.0" %}
| Name | What it is |
|---|---|
| [`UCheetahStatisticsComponent`](components.md#ucheetahstatisticscomponent) | Shows the match's ping, bandwidth and resimulated ticks on the screen. |
| [`ECheetahPlacement`](components.md#echeetahplacement) | The corner of the screen the statistics are drawn in, or None. |
{% endversion %}

## [Testing and debugging](testing.md)

Pause a match, go back in time, and log.

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`FPurrTelemetry`](testing.md#fpurrtelemetry) | Anonymous usage counts, as Unity's package sends them (docs/pages/telemetry.md says what, and how to turn it off): one as the project is opened in the editor, and one as this machine opens a room or is in a match with others. |
{% endversion %}

| Name | What it is |
|---|---|
| [`FPurrTravel`](testing.md#fpurrtravel) | Where time travel has the match: the ticks it keeps, and the one that shows. |

## [Blueprint nodes](blueprints.md)

The nodes Blueprints have for the match.

| Name | What it is |
|---|---|
| [`UPurrInputNodes`](blueprints.md#upurrinputnodes) | The devices of the player whose Actor this is. |
| [`UPurrMatchNodes`](blueprints.md#upurrmatchnodes) | The match, as nodes for graphs that begin at a simulated event. |

{% version range=">0.58.0" %}
| Name | What it is |
|---|---|
| [`UPurrPacketNodes`](blueprints.md#upurrpacketnodes) | Packets between the players' machines, outside the match, as nodes. |
{% endversion %}

{% version range=">=0.53.0" %}
| Name | What it is |
|---|---|
| [`UPurrJoinMatch`](blueprints.md#upurrjoinmatch) | Join Match and Connect To Match: nodes that go on once this machine is in the match, or isn't. |
| [`UPurrOpenMatch`](blueprints.md#upurropenmatch) | Open Match: a node that goes on once others can join, or can't. |
{% endversion %}
