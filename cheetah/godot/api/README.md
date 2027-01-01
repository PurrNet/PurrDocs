---
description: "Every public type of Cheetah for Godot, and what each of its members does."
---

# API reference

These pages are made from the comments in the code of Cheetah 0.59.0. Your editor shows the same text when you hover over a name.

## [Attributes](attributes.md)

What marks a method or a field for the match.

{% version range=">=0.57.0" %}
| Name | What it is |
|---|---|
| [`absolute`](attributes.md#absolute) | A guess of another player's input keeps the field. |
| [`accumulate`](attributes.md#accumulate) | Adds up what is set of the field between two ticks. |
| [`after`](attributes.md#after) | Runs it after another function, a class or a stage. |
| [`before`](attributes.md#before) | Runs it before another function, a class or a stage. |
| [`command`](attributes.md#command) | Lets a player's machine send the function. |
| [`dev`](attributes.md#dev) | Keeps the command to development builds. |
| [`dont_extrapolate`](attributes.md#dontextrapolate) | A guess of another player's input lets go of the field. |
| [`local`](attributes.md#local) | Runs it on this machine. |
| [`match_result`](attributes.md#matchresult) | Makes the static variable a part of what the match came to. |
| [`on`](attributes.md#on) | Runs the function when a signal is emitted. |
| [`on_changed`](attributes.md#onchanged) | Runs the function when a field changes. |
| [`position`](attributes.md#position) | Smooths corrections of the field. |
| [`precision`](attributes.md#precision) | How fine a TrackedTransform is sent, in metres. |
| [`rotation`](attributes.md#rotation) | Smooths corrections of the field along the shortest turn. |
| [`secret`](attributes.md#secret) | Keeps the command on the server. |
| [`sender`](attributes.md#sender) | Anyone sends the command, and its first parameter is who did. |
| [`simulate`](attributes.md#simulate) | Runs the function every tick. |
| [`verified`](attributes.md#verified) | Runs it once the server confirmed it. |
| [`view_call`](attributes.md#viewcall) | Lets simulated code call a function of this machine. |
| [`with_ownership`](attributes.md#withownership) | Only the owner sends the command. |
{% endversion %}

## [Match, entities and settings](match.md)

The match, what lives in it, and how it runs.

| Name | What it is |
|---|---|
| [`Match`](match.md#match) | The match clock, the same on every machine: |
| [`Simulated`](match.md#simulated) | What simulated code and this machine's code call of the match. |
| [`SimulatedComponent`](match.md#simulatedcomponent) | Simulated data added to an entity by a child node of a simulated node. |
| [`SimulatedIdentity`](match.md#simulatedidentity) | A node simulated in the match. |
| [`SimulatedIdentity2D`](match.md#simulatedidentity2d) | A 2D node simulated in the match, without a physics body. |
| [`SimulatedSystem`](match.md#simulatedsystem) | Match code that isn't attached to a node. |
| [`SimulatedAnimatableBody2D`](match.md#simulatedanimatablebody2d) | An AnimatableBody2D simulated in the match. |
| [`SimulatedAnimatableBody3D`](match.md#simulatedanimatablebody3d) | An AnimatableBody3D simulated in the match. |
| [`SimulatedArea2D`](match.md#simulatedarea2d) | An Area2D simulated in the match. |
| [`SimulatedArea3D`](match.md#simulatedarea3d) | An Area3D simulated in the match. |
| [`SimulatedCharacterBody2D`](match.md#simulatedcharacterbody2d) | A CharacterBody2D simulated in the match. |
| [`SimulatedCharacterBody3D`](match.md#simulatedcharacterbody3d) | A CharacterBody3D simulated in the match. |
| [`SimulatedRigidBody2D`](match.md#simulatedrigidbody2d) | A RigidBody2D simulated in the match, the same on every machine. |
| [`SimulatedRigidBody3D`](match.md#simulatedrigidbody3d) | A RigidBody3D simulated in the match, the same on every machine. |
| [`SimulatedVehicleBody3D`](match.md#simulatedvehiclebody3d) | A VehicleBody3D simulated in the match, the same on every machine: a car on its VehicleWheel3D children. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`TrackedTransform`](match.md#trackedtransform) | Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`SimulatedInput`](input.md#simulatedinput). |
{% endversion %}

| Name | What it is |
|---|---|
| [`SimulatedTask`](match.md#simulatedtask) | One start of a worker, which [`Simulated.start_worker`](match.md#simulated) gives: what to await, and how to hurry or stop the work. |

## [Events](events.md)

What a match can tell your code, and how to hear it.

| Name | What it is |
|---|---|
| [`SimulatedEvents`](events.md#simulatedevents) | Signals of the whole match, not of one node. |
| [`Stages`](events.md#stages) | Points in a tick to order functions around: the tick itself, the animation step or the physics step. |

## [Session, joining and network](session.md)

Host, join and leave a match, choose who may join, and send packets.

| Name | What it is |
|---|---|
| [`Session`](session.md#session) | Opens, joins and leaves matches on this machine, and kicks or bans players. |
| [`MatchAuthenticator`](session.md#matchauthenticator) | Checks who can join a match, like with a Steam ticket, a login token or a password. |
| [`AuthenticationResult`](session.md#authenticationresult) | The result of checking a joining player, from MatchAuthenticator.validate_client_payload: |

{% version range=">=0.59.0" %}
| Name | What it is |
|---|---|
| [`MatchPacket`](session.md#matchpacket) | What one player's machine sends other players' outside the match, like a voice chat's sound or a cursor. |
{% endversion %}

## [Visibility and endless worlds](visibility.md)

What each player is sent: hidden state, and chunks that load around players.

| Name | What it is |
|---|---|
| [`Visibility`](visibility.md#visibility) | Controls which players receive entities and components. |
| [`VisibilityGroup`](visibility.md#visibilitygroup) | A group of players made by [`Visibility.create_group`](visibility.md#visibility). |
| [`Audience`](visibility.md#audience) | A set of players who receive simulated state. |
| [`Chunks`](visibility.md#chunks) | Endless worlds, streamed in chunks around each player. |

## [Input and camera](input.md)

A player's keys, buttons, pointer and camera, as the match has them.

| Name | What it is |
|---|---|
| [`SimulatedInput`](input.md#simulatedinput) | What a player does, set by a plain script and read by the match each tick. |
| [`PlayerCamera`](input.md#playercamera) | A player's camera as their input says, every tick: where it is, how it's turned and its lens. |

## [3D physics](physics.md)

The match's 3D physics: bodies, colliders, joints, cars and queries.

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`PurrCar`](physics.md#purrcar) | Drives the VehicleBody3D it is a child of. |
{% endversion %}

| Name | What it is |
|---|---|
| [`PurrJoint3D`](physics.md#purrjoint3d) | Makes a Godot `Joint3D` breakable, or rigid with `fixed`. |
| [`PurrMeshCollider`](physics.md#purrmeshcollider) | Sets a 3D triangle mesh collider from simulated code. |

## [Animation](animation.md)

Animations that are part of the match.

| Name | What it is |
|---|---|
| [`PurrAnimator`](animation.md#purranimator) | The match's animator, the same on every machine. |

## [Navigation and AI](navigation.md)

Paths, agents and behavior trees that are part of the match.

| Name | What it is |
|---|---|
| [`Navigation`](navigation.md#navigation) | Finds paths, nearest points and what stops a straight walk with the same result on every machine: over the `NavigationRegion3D`s baked in the match's scenes and the ground code gives a node (`set_ground`), by `find_path`, or over one navigation mesh simulated code makes (`NavMesh`). |

{% version range=">=0.58.0" %}
| Name | What it is |
|---|---|
| [`PurrNavigationAgent3D`](navigation.md#purrnavigationagent3d) | Tells a node of the match the way over the scene's `NavigationRegion3D`s, the same on every machine, as Godot's `NavigationAgent3D` does: it gives the next point to go to, and the node's own code moves it there. |
{% endversion %}

| Name | What it is |
|---|---|
| [`BehaviorStatus`](navigation.md#behaviorstatus) | Convenience alias for [`BehaviorTree.Status`](navigation.md#behaviortreestatus) constants in simulated code. |
| [`BehaviorTree`](navigation.md#behaviortree) | Behavior trees for AI in simulated code. |

{% version range="<0.52.0" %}
| Name | What it is |
|---|---|
| [`StateMachine`](navigation.md#statemachine) | A state machine over an enum field of a simulated node, in simulated code. |
{% endversion %}

## [Math, random and geometry](math.md)

Math that gives the same result on every machine.

| Name | What it is |
|---|---|
| [`Geometry`](math.md#geometry) | Meshes built in simulated code. |

## [Runner and components](components.md)

What runs a match in your project, and the ready-made parts.

| Name | What it is |
|---|---|
| [`PurrRunner`](components.md#purrrunner) | Runs the game's simulation, as the `Purr` autoload. |

{% version range=">=0.52.0" %}
| Name | What it is |
|---|---|
| [`PurrPlayerSpawner2D`](components.md#purrplayerspawner2d) | Spawns a scene for each player who joins the match, and gives it to them. |
| [`PurrPlayerSpawner3D`](components.md#purrplayerspawner3d) | Spawns a scene for each player who joins the match, and gives it to them. |
{% endversion %}

## [More](more.md)

The rest of the public API.

{% version range=">=0.59.0" %}
| Name | What it is |
|---|---|
| [`CheetahMultiplayerPeer`](more.md#cheetahmultiplayerpeer) | Runs the code a game has for Godot's own multiplayer (`@rpc`, MultiplayerSpawner, MultiplayerSynchronizer) between the players of a match: set it where the game set an ENetMultiplayerPeer. |
{% endversion %}
