---
description: Find paths, the nearest walkable point and blocked walks, with the same answer on every machine.
---

# Navigation

Your AI can find its way around a level: the shortest path to a goal, the nearest walkable point, and whether a straight walk is blocked. You ask from simulated code (code that is part of the match), and every machine gets the same path.

There are two kinds of ground:

* [The navigation mesh you bake](#use-the-ground-you-bake) in Unity, Godot or Unreal.
* [One you make in code](#make-the-ground-in-code), in any engine.

## Use the ground you bake

In Unity, Godot and Unreal, simulated code walks the navigation mesh you bake in the editor. You need Cheetah 0.57 or newer.

1. Bake it as you would for the engine's own agents.
2. Save the scene.
3. Ask `Navigation` for a path, from any simulated code. There is nothing to add to the scene.

{% tabs %}
{% tab title="Unity" %}
Bake with a **NavMesh Surface** (the AI Navigation package), or the older **Navigation** window.

This guard walks to its goal:

{% code title="Guard.cs" %}
```csharp
using System.Collections.Generic;

public class Guard : SimulatedIdentity
{
    public Vector3 goal = new Vector3(8f, 0f, 8f);
    public float speed = 3f;
    public bool cutOff;

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        cutOff = Navigation.FindPath(transform.position, goal, corners) != Navigation.PathStatus.Complete;
        foreach (var corner in corners)
        {
            if (Vector3.Distance(transform.position, corner) < 0.05f) continue;     // it stands there already
            transform.localPosition = Vector3.MoveTowards(transform.position, corner, speed * Match.deltaTime);
            break;
        }
    }
}
```
{% endcode %}

| Call | Gives |
|---|---|
| `Navigation.FindPath(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid`, with no ground to walk |
| `Navigation.Nearest(point, out onGround)` | The nearest walkable point, and `false` with no ground |
| `Navigation.Raycast(from, to, out stop)` | `true` when the walk leaves the ground, and `stop`, where it does |
| `Navigation.For("Large").FindPath(...)` | The same calls, over the NavMesh baked for another agent type, by its name in the Navigation window |

* **To use only some areas**, give an area mask before the last argument. `1 << 3` is the area with the number 3 in the Navigation window.
* **Area costs** count as they do for Unity's agents.
* **A NavMesh Surface on a simulated object**, or under one, moves and turns with it.
{% endtab %}
{% tab title="Godot" %}
Bake with a **NavigationRegion3D** and its **Bake NavigationMesh** button.

This guard walks to its goal:

{% code title="guard.gd" %}
```gdscript
class_name Guard
extends SimulatedIdentity

var goal := Vector3(8.0, 0.0, 8.0)
var speed := 3.0
var cut_off := false


#@simulate
func _walk(delta: float) -> void:
	var corners: Array[Vector3] = []
	cut_off = Navigation.find_path(position, goal, corners) != Navigation.PathStatus.COMPLETE
	for corner in corners:
		if position.distance_to(corner) < 0.05:     # it stands there already
			continue
		position = position.move_toward(corner, speed * delta)
		break
```
{% endcode %}

| Call | Gives |
|---|---|
| `Navigation.find_path(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `COMPLETE`; `PARTIAL`, as near as it gets; or `INVALID`, with no ground to walk |
| `Navigation.nearest(point)` | `found`, `false` with no ground, and `point`, the nearest walkable one |
| `Navigation.raycast(from, to)` | `hit`, true when the walk leaves the ground, and `point`, where it does |

* **To use only some regions**, give a mask of navigation layers last. `1 << 1` is layer 2.
* **Travel and enter costs** count as they do for Godot's agents.
* **For a larger agent**, bake a region with its radius, on a layer of its own.
{% endtab %}
{% tab title="Godot C#" %}
Bake with a **NavigationRegion3D** and its **Bake NavigationMesh** button.

This guard walks to its goal:

{% code title="Guard.cs" %}
```csharp
using System.Collections.Generic;

public partial class Guard : SimulatedIdentity
{
    public Vector3 Goal = new Vector3(8f, 0f, 8f);
    public float Speed = 3f;
    public bool CutOff;

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        CutOff = Navigation.FindPath(Position, Goal, corners) != Navigation.PathStatus.Complete;
        foreach (var corner in corners)
        {
            if (Position.DistanceTo(corner) < 0.05f) continue;     // it stands there already
            Position = Position.MoveToward(corner, Speed * Match.DeltaTime);
            break;
        }
    }
}
```
{% endcode %}

| Call | Gives |
|---|---|
| `Navigation.FindPath(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid`, with no ground to walk |
| `Navigation.Nearest(point, out onGround)` | The nearest walkable point, and `false` with no ground |
| `Navigation.Raycast(from, to, out stop)` | `true` when the walk leaves the ground, and `stop`, where it does |

* **To use only some regions**, give a mask of navigation layers before the last argument. `1 << 1` is layer 2.
* **Travel and enter costs** count as they do for Godot's agents.
* **For a larger agent**, bake a region with its radius, on a layer of its own.
{% endtab %}
{% tab title="Unreal" %}
Put a **Nav Mesh Bounds Volume** round the level's ground, and use **Build > Build Paths**.

This guard walks to its goal:

{% code title="Guard.h" %}
```cpp
UCLASS()
class AGuard : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) FVector Goal = FVector(800, 800, 0);
	UPROPERTY(EditAnywhere) float Speed = 300;
	UPROPERTY() bool bCutOff = false;

	SIMULATE() void Walk()
	{
		TArray<FVector> Corners;
		bCutOff = FMatchNavigation::FindPath(GetActorLocation(), Goal, Corners) != EPathStatus::Complete;
		for (const FVector& Corner : Corners)
		{
			if (FVector::Dist(GetActorLocation(), Corner) < 5) continue;     // it stands there already
			SetActorLocation(FMath::VInterpConstantTo(GetActorLocation(), Corner, Match::DeltaTime(), Speed));
			break;
		}
	}
};
```
{% endcode %}

| Call | Gives |
|---|---|
| `FMatchNavigation::FindPath(From, To, Corners)` | The path's corners in `Corners`, and an `EPathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid`, with no ground to walk |
| `FMatchNavigation::Nearest(Point, OnGround)` | The nearest walkable point, and `false` with no ground |
| `FMatchNavigation::Raycast(From, To, Stop)` | `true` when the walk leaves the ground, and `Stop`, where it does |
| `FMatchNavigation::For(TEXT("Large")).FindPath(...)` | The same calls, over the ground of another agent, by its name in **Project Settings > Navigation System** |
| `FMatchNavigation::MaskOf(UNavArea_Road::StaticClass())` | The bit of an area, for an area mask |

* **To use only some areas**, give an area mask last: `MaskOf(...)` for that one, or `~MaskOf(...)` for all the others.
* **Area costs** count as they do for Unreal's AI.
* **C++ that names an area's class** needs `"NavigationSystem"` in the project's `.Build.cs`.
* **In a Blueprint**, use the nodes under **Cheetah > Match > Navigation**. The agent and the area mask are pins.
{% endtab %}
{% tab title="Three.js" %}
There is no editor to bake in. [Make the ground in code](#make-the-ground-in-code).
{% endtab %}
{% endtabs %}

A search costs far more than a step. With many walkers, use [agents](#use-an-agent), which search only when they have to.

{% version range=">0.58.0" %}
Paths go around closed doors and over links: see [Doors, jumps and other characters](#doors-jumps-and-other-characters).
{% endversion %}

{% version range="<=0.58.0" %}
What it doesn't do:

* **The ground stays as you baked it.** An obstacle or a new wall doesn't cut into it during the match.
* **Paths don't use links**, such as a jump, a ladder or a door between two pieces of ground.
{% endversion %}

## Use an agent

An agent finds its way to where you send it, and searches again only when it has to.

{% tabs %}
{% tab title="Unity" %}
**PurrNavMeshAgent** walks its object to where you send it. It has the same names and defaults as Unity's `NavMeshAgent`.

To add one, use **Add Component**. To swap one you have, right-click the `NavMeshAgent` in the Inspector and choose **Make Simulated**.

This object chases its target:

{% code title="Chaser.cs" %}
```csharp
public class Chaser : SimulatedIdentity
{
    public Transform target;
    public int bites;

    [Simulate]
    void Chase(PurrNavMeshAgent agent)
    {
        if (target == null) return;
        agent.SetDestination(target.position);
        if (agent.remainingDistance < 1.5f) bites++;
    }
}
```
{% endcode %}

* **The path is ready in the tick you ask**, so `remainingDistance` is right on the next line. `corners` is the whole path.
* **It moves the object itself.** If the object has a dynamic body, make the body kinematic. Or turn off `updatePosition` and move the object by the agent's `desiredVelocity`.
* **Agent Type** is the NavMesh it walks, by its name in the Navigation window.
* **One you just made can be sent at once**, on the line after `Instantiate`.
{% endtab %}
{% tab title="Godot" %}
**PurrNavigationAgent3D** tells you the way, with the same names as Godot's `NavigationAgent3D`. You give it a target, it gives the next point, and your code moves the body there.

Add one right under a simulated node.

This body chases its target:

{% code title="chaser.gd" %}
```gdscript
class_name Chaser
extends SimulatedCharacterBody3D

@export var target: Node3D
@export var speed := 4.0

@onready var agent: PurrNavigationAgent3D = $PurrNavigationAgent3D

var bites := 0


#@simulate
func _chase(_delta: float) -> void:
	if target == null:
		return
	agent.target_position = target.position
	if agent.is_navigation_finished():
		return
	velocity = position.direction_to(agent.get_next_path_position()) * speed
	move_and_slide()


#@on(agent.target_reached)
func _bite() -> void:
	bites += 1
```
{% endcode %}

* **The path is ready in the tick you set the target.** `navigation_layers` are the regions it walks.
* **Handle its signals** with `#@on(agent.target_reached)`. The others are `navigation_finished`, `path_changed` and `waypoint_reached`, whose handler takes the `position`.
{% endtab %}
{% tab title="Godot C#" %}
**PurrNavigationAgent3D** tells you the way, with the same names as Godot's `NavigationAgent3D`. You give it a target, it gives the next point, and your code moves the body there.

1. Add a `Node` right under a simulated node.
2. Attach `addons/purr/csharp/PurrNavigationAgent3D.cs` to it. The **PurrNavigationAgent3D** in the Add Child Node dialog is GDScript's, which C# can't use.

This body chases its target:

{% code title="Chaser.cs" %}
```csharp
public partial class Chaser : SimulatedCharacterBody3D
{
    [Export] public Node3D Target;
    [Export] public float Speed = 4f;
    public int Bites;

    PurrNavigationAgent3D agent;

    public override void _Ready() => agent = GetNode<PurrNavigationAgent3D>("PurrNavigationAgent3D");

    [Simulate]
    void Chase()
    {
        if (Target == null) return;
        agent.TargetPosition = Target.Position;
        if (agent.IsNavigationFinished()) return;
        Velocity = Position.DirectionTo(agent.GetNextPathPosition()) * Speed;
        MoveAndSlide();
    }

    [On<Events.TargetReached>]
    void Bite() => Bites++;
}
```
{% endcode %}

* **The path is ready in the tick you set the target.** `NavigationLayers` are the regions it walks.
* **Its signals are events:** `Events.TargetReached`, `Events.NavigationFinished`, `Events.PathChanged` and `Events.WaypointReached`, with its `Position`.
{% endtab %}
{% tab title="Three.js" %}
**PurrNavMeshAgent** walks its entity to where you send it, over [ground your code gives](#give-an-object-its-own-ground).

This entity walks to its goal:

{% code title="chaser.ts" %}
```ts
import { defineEntity, PurrNavMeshAgent, Simulated, simulate, Vec3, type i32 } from "@purrnet/cheetah";

export class Chaser extends Simulated {
    goal = new Vec3(8, 0, 8);
    bites: i32 = 0;

    @simulate chase(agent: PurrNavMeshAgent) {
        agent.setDestination(this.goal);
        if (agent.remainingDistance < 1.5) this.bites++;
    }
}

export const ChaserEntity = defineEntity({
    chaser: Chaser,
    agent: new PurrNavMeshAgent({ speed: 3.5 }),
});
```
{% endcode %}

* **The path is ready in the tick you ask**, so `remainingDistance` is right on the next line. `corners` is the whole path.
* **It moves the entity itself.** If it has a dynamic body, make the body kinematic. Or turn off `updatePosition` and move the entity by the agent's `desiredVelocity`.
* **One you spawn can be sent as it comes:** `WolfEntity.spawn({ agent: { speed: 6, destination: this.den } })`.
{% endtab %}
{% tab title="Unreal" %}
**Purr Path Following** walks its Actor to where you send it. Its calls have the names of an AI Controller's moves. It walks the Actor's **Purr Character Movement**, so add both.

This Actor chases its target:

{% code title="Chaser.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/CapsuleComponent.h"
#include "PurrPathFollowing.h"
#include "Chaser.generated.h"

UCLASS()
class AChaser : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<AChaser> Target;
	UPROPERTY() int32 Bites = 0;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrCharacterMovement> Movement;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrPathFollowing> Path;

	AChaser()
	{
		RootComponent = CreateDefaultSubobject<UCapsuleComponent>(TEXT("Capsule"));
		Movement = CreateDefaultSubobject<UPurrCharacterMovement>(TEXT("Movement"));
		Path = CreateDefaultSubobject<UPurrPathFollowing>(TEXT("Path"));
	}

	SIMULATE() void Chase()
	{
		if (Target) Path->MoveToActor(Target, 150);
	}

	ON(MoveCompleted) void Arrived(const FMoveCompleted& Move)
	{
		if (Move.Result == EMoveResult::Success) Bites++;
	}
};
```
{% endcode %}

* **You can ask for the same goal every tick.** The move goes on, so a chase asks every tick.
* **`MoveToLocation`** goes to a place. `StopMovement`, `PauseMove` and `ResumeMove` do what an AI Controller's do.
* **It walks the ground of the agent its capsule fits**, or of the one you name in `Agent`.
* **In a Blueprint**, its calls are nodes of the component, and **Move Completed** is an event of the Actor.
{% endtab %}
{% endtabs %}

A HUD or an animation can read an agent on any machine. To send it somewhere from there, use a [command](../simulated-code/commands.md).

{% version range="<=0.58.0" %}
What agents don't do yet:

* **They pass through each other.**
* **They don't use links**, such as a jump, a ladder or a door between two pieces of ground.
{% endversion %}

{% version range=">0.58.0" %}
## Doors, jumps and other characters

Agents use your engine's own obstacles and links. Put them in your scene as you would for its own agents:

{% tabs %}
{% tab title="Unity" %}
* **A door or a crate** gets a **NavMesh Obstacle** with **Carve** ticked. Paths go around it. Turn it off when the door opens: `blocks.enabled = !open;`.
* **A gap, a ladder or a drop** gets a **NavMesh Link**. Agents cross it by themselves, one at a time. To close it, write `link.activated = false;`.
* **Other agents** are walked around. The one with the lower `avoidancePriority` goes first.

To make a character leap over a link in your own way, untick **Auto Traverse Off Mesh Link** on its agent. While `agent.isOnOffMeshLink` is true, move it to `agent.currentOffMeshLinkData.endPos`. Then call `agent.CompleteOffMeshLink()`.
{% endtab %}
{% tab title="Godot" %}
* **A door or a crate** gets a **NavigationObstacle3D** with **Affect Navigation Mesh** ticked. Paths go around it. Turn it off when the door opens: `block.affect_navigation_mesh = not open`.
* **A gap, a ladder or a drop** gets a **NavigationLink3D**. Paths go over it. To close it, write `$Bridge.enabled = false`.
* **Other agents** are walked around once you tick **Avoidance Enabled** on each. Set `agent.velocity` to the speed you want, and move the character in `#@on(agent.velocity_computed)`.

To make a character leap over a link, start the jump in `#@on(agent.link_reached)`. The other side is at `details.link_exit_position`.
{% endtab %}
{% tab title="Godot C#" %}
* **A door or a crate** gets a **NavigationObstacle3D** with **Affect Navigation Mesh** ticked. Paths go around it. Turn it off when the door opens: `Block.AffectNavigationMesh = !Open;`.
* **A gap, a ladder or a drop** gets a **NavigationLink3D**. Paths go over it. To close it, write `Bridge.Enabled = false;`.
* **Other agents** are walked around once you tick **Avoidance Enabled** on each. Set `agent.Velocity` to the speed you want, and move the character in `[On<Events.VelocityComputed>]`.

To make a character leap over a link, start the jump in `[On<Events.LinkReached>]`. The other side is at `e.LinkExitPosition`.
{% endtab %}
{% tab title="Three.js" %}
* **A door or a crate** gets a `PurrNavMeshObstacle` with `carving: true`. Paths go around it. Turn it off when the door opens: `obstacle.enabled = !this.open;`.
* **A gap, a ladder or a drop** gets a `PurrNavMeshLink`, with a `startPoint` and an `endPoint`. Agents cross it by themselves. To close it, write `link.activated = false;`.
* **Other agents** are walked around. The one with the lower `avoidancePriority` goes first.

To make a character leap over a link in your own way, give its agent `autoTraverseOffMeshLink: false`. While `agent.isOnOffMeshLink` is true, move it to `agent.currentOffMeshLinkData.endPos`. Then call `agent.completeOffMeshLink()`.
{% endtab %}
{% tab title="Unreal" %}
* **A door or a crate** gets a box component with **Dynamic Obstacle** ticked and the area **NavArea_Null**. Paths go around it. Turn it off when the door opens: `Box->bDynamicObstacle = !bOpen;`. For this, set **Runtime Generation** on the level's RecastNavMesh to **Dynamic Modifiers Only**.
* **A drop** gets a **Nav Link Proxy** with a simple link. Characters walk off the edge by themselves.
* **A gap or a way up** gets a **Nav Link Proxy** with **Smart Link Is Relevant** ticked. The character hears `ON(SmartLinkReached)` when it gets there, and your code makes it jump to `Link.Destination` with `Movement->Launch`. To close it, write `Gate->SetSmartLinkEnabled(false);`.
* **Other characters** are walked around once you tick **Use RVOAvoidance** on the Purr Character Movement of each.
{% endtab %}
{% endtabs %}

When a door shuts or a link closes, agents on their way find another path by themselves. If there is none, they go as near as they can and wait.

Many agents sent to the same spot push each other and never settle. Give each one a place of its own.
{% endversion %}

## Give an object its own ground

A level made in code, a raft or a lift can give its own ground to walk. Agents walk it, and `Navigation` finds paths over it. It moves and turns with its object, and goes when the object is destroyed.

{% tabs %}
{% tab title="Unity" %}
{% code title="Raft.cs" %}
```csharp
public class Raft : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        floor.AddGrid(Vector3.zero, new Vector2(10f, 4f), Vector2Int.one);
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="raft.gd" %}
```gdscript
class_name Raft
extends SimulatedIdentity


#@on(spawned)
func _build() -> void:
	var floor := Geometry.MeshData.new()
	floor.add_grid(Vector3.ZERO, Vector2(10.0, 4.0), Vector2i.ONE)
	Navigation.set_ground(self, Navigation.NavMesh.from_mesh(floor))
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Raft.cs" %}
```csharp
public partial class Raft : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Build()
    {
        var floor = new Geometry.Mesh();
        floor.AddGrid(Vector3.Zero, new Vector2(10f, 4f), Vector2I.One);
        Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="raft.ts" %}
```ts
import { Events, Geometry, Navigation, on, Simulated, Vec2, Vec3 } from "@purrnet/cheetah";

export class Raft extends Simulated {
    @on(Events.Spawned) build() {
        const floor = new Geometry.Mesh();
        floor.addGrid(Vec3.zero, new Vec2(10, 4), 1, 1);
        Navigation.setGround(this, Navigation.NavMesh.fromMesh(floor));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Raft.h" %}
```cpp
UCLASS()
class ARaft : public ASimulatedActor
{
	GENERATED_BODY()
public:
	ON(Spawned) void Build()
	{
		FMatchMesh Floor;
		Floor.AddGrid(FVector::ZeroVector, FVector2D(1000, 400), FIntPoint(1, 1));
		FMatchNavigation::SetGround(this, FMatchNavMesh::FromMesh(Floor));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

* The mesh's points are the object's own, so the ground lies round the raft wherever it is.
* Give the object another mesh to change its ground, or an empty one to take it away.

## Make the ground in code

For a level made in code, give `Navigation.NavMesh` the walkable triangles, and keep it in a field.

This walker builds a flat floor when it spawns. Then each *tick*, a fixed step of the match's time, it finds the next corner on its way to a goal:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;

public class Walker : SimulatedIdentity
{
    public Navigation.NavMesh nav;
    public Vector3 goal = new Vector3(8f, 0f, 8f);
    public Vector3 nextCorner;
    public bool blocked;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var ground = new Geometry.Mesh();
        ground.AddGrid(Vector3.zero, new Vector2(20f, 20f), new Vector2Int(8, 8));
        nav = Navigation.NavMesh.FromMesh(ground);     // built and ready
    }

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        var status = nav.FindPath(transform.position, goal, corners);
        nextCorner = transform.position;
        if (status != Navigation.PathStatus.Invalid)
        {
            for (int i = 0; i < corners.Count; i++)
            {
                if (Vector3.Distance(transform.position, corners[i]) <= 0.01f) continue;
                nextCorner = corners[i];
                break;
            }
        }

        blocked = nav.Raycast(transform.position, goal, out Vector3 stop);
        if (nav.Nearest(goal, out Vector3 onGround) >= 0)
            goal = onGround;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="walker.gd" %}
```gdscript
class_name Walker
extends SimulatedIdentity

var nav: Navigation.NavMesh
var goal := Vector3(8.0, 0.0, 8.0)
var next_corner := Vector3.ZERO
var blocked := false


#@on(early_spawned)
func _build_nav() -> void:
	var ground := Geometry.MeshData.new()
	ground.add_grid(Vector3.ZERO, Vector2(20.0, 20.0), Vector2i(8, 8))
	nav = Navigation.NavMesh.from_mesh(ground)          # built and ready


#@simulate
func _walk(_delta: float) -> void:
	var corners: Array[Vector3] = []
	var status := nav.find_path(position, goal, corners)
	next_corner = position
	if status != Navigation.PathStatus.INVALID:
		for i in range(corners.size()):
			if position.distance_to(corners[i]) <= 0.01:
				continue
			next_corner = corners[i]
			break

	blocked = nav.raycast(position, goal).hit
	var near := nav.nearest(goal)
	if near.found:
		goal = near.point
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Walker.cs" %}
```csharp
using System.Collections.Generic;

public partial class Walker : SimulatedIdentity
{
    public Navigation.NavMesh Nav;
    public Vector3 Goal = new Vector3(8f, 0f, 8f);
    public Vector3 NextCorner;
    public bool Blocked;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var ground = new Geometry.Mesh();
        ground.AddGrid(Vector3.Zero, new Vector2(20f, 20f), new Vector2I(8, 8));
        Nav = Navigation.NavMesh.FromMesh(ground);     // built and ready
    }

    [Simulate]
    void Walk()
    {
        var corners = new List<Vector3>();
        var status = Nav.FindPath(Position, Goal, corners);
        NextCorner = Position;
        if (status != Navigation.PathStatus.Invalid)
        {
            for (int i = 0; i < corners.Count; i++)
            {
                if (Position.DistanceTo(corners[i]) <= 0.01f) continue;
                NextCorner = corners[i];
                break;
            }
        }

        Blocked = Nav.Raycast(Position, Goal, out Vector3 stop);
        if (Nav.Nearest(Goal, out Vector3 onGround) >= 0)
            Goal = onGround;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, Geometry, Navigation, on, PathStatus, Simulated, simulate, Vec2, Vec3 } from "@purrnet/cheetah";

export class Walker extends Simulated {
    nav = new Navigation.NavMesh();
    goal = new Vec3(8, 0, 8);
    nextCorner = Vec3.zero;
    blocked = false;

    @on(Events.EarlySpawned)
    buildNav() {
        const ground = new Geometry.Mesh();
        ground.addGrid(Vec3.zero, new Vec2(20, 20), 8, 8);
        this.nav = Navigation.NavMesh.fromMesh(ground);    // built and ready
    }

    @simulate walk() {
        const path = this.nav.findPath(this.position, this.goal);
        this.nextCorner = this.position;
        if (path.status !== PathStatus.Invalid) {
            for (let i = 0; i < path.corners.length; i++) {
                if (this.position.distance(path.corners[i]) <= 0.01) continue;
                this.nextCorner = path.corners[i];
                break;
            }
        }

        this.blocked = this.nav.raycast(this.position, this.goal).hit;
        const near = this.nav.nearest(this.goal);
        if (near.found) this.goal = near.point;
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Walker.h" %}
```cpp
UCLASS()
class AWalker : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FMatchNavMesh Nav;
	UPROPERTY() FVector Goal = FVector(800, 800, 0);
	UPROPERTY() FVector NextCorner = FVector::ZeroVector;
	UPROPERTY() bool bBlocked = false;

	ON(EarlySpawned) void BuildNav()
	{
		FMatchMesh Ground;
		Ground.AddGrid(FVector::ZeroVector, FVector2D(2000, 2000), FIntPoint(8, 8));
		Nav = FMatchNavMesh::FromMesh(Ground);                   // built and ready
	}

	SIMULATE() void Walk()
	{
		TArray<FVector> Corners;
		const EPathStatus Status = Nav.FindPath(GetActorLocation(), Goal, Corners);
		NextCorner = GetActorLocation();
		if (Status != EPathStatus::Invalid)
		{
			for (const FVector& Corner : Corners)
			{
				if (FVector::Dist(GetActorLocation(), Corner) <= 1) continue;
				NextCorner = Corner;
				break;
			}
		}

		FVector Stop, OnGround;
		bBlocked = Nav.Raycast(GetActorLocation(), Goal, Stop);
		if (Nav.Nearest(Goal, OnGround) >= 0) Goal = OnGround;
	}
};
```
{% endcode %}

The mesh is an `FMatchNavMesh`, built over an `FMatchMesh`. Z is up, and lengths are in centimeters.
{% endtab %}
{% endtabs %}

It does four things:

1. It makes the ground from code: 20 by 20 meters, in 8 by 8 cells. See [Procedural geometry](geometry.md) for other shapes.
2. It builds a navigation mesh from the ground and keeps it in a field.
3. It asks for a path, and takes the first corner it hasn't reached yet.
4. It checks whether the straight line to the goal is blocked, and moves the goal onto walkable ground.

## Follow a path

A path is a list of corners.

* The first corner is the start, moved onto the mesh. On open ground, a direct path usually has two corners: the start and the goal.
* Neighbouring corners can sit on the same spot. So skip the corners already within reach. If none are left, stay put.
* A path starts and ends at the walkable points nearest to the two points you give.
* If the goal can't be reached, you get a partial path. Its last corner is reachable, and the goal lies beyond it.

## Make a grid with blocked cells

For a maze or a tile game, put a tile in each open cell and leave the blocked ones out. Paths cross from tile to tile and go around the gaps.

This maze has a wall along x = 2 with a gap at the far end. The path from one side to the other goes through the gap:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;

public class MazeNav : SimulatedIdentity
{
    public Navigation.NavMesh nav;
    public bool reached;
    public int turns;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
                if (x != 2 || z == 4)   // a wall along x = 2, with a gap at the far end
                    floor.AddGrid(new Vector3(x + 0.5f, 0f, z + 0.5f), Vector2.one, Vector2Int.one);   // a 1 by 1 tile
        nav = Navigation.NavMesh.FromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    [Simulate]
    void Plan()
    {
        var corners = new List<Vector3>();
        reached = nav.FindPath(new Vector3(0.5f, 0f, 0.5f), new Vector3(4.5f, 0f, 0.5f), corners) == Navigation.PathStatus.Complete;
        turns = corners.Count;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="maze_nav.gd" %}
```gdscript
class_name MazeNav
extends SimulatedIdentity

var nav: Navigation.NavMesh
var reached := false
var turns := 0


#@on(early_spawned)
func _build_nav() -> void:
	var floor := Geometry.MeshData.new()
	for z in 5:
		for x in 5:
			if x != 2 or z == 4:   # a wall along x = 2, with a gap at the far end
				floor.add_grid(Vector3(x + 0.5, 0.0, z + 0.5), Vector2.ONE, Vector2i.ONE)   # a 1 by 1 tile
	nav = Navigation.NavMesh.from_mesh(floor)


# From one side of the wall to the other: COMPLETE, around the wall through the gap
#@simulate
func _plan(_delta: float) -> void:
	var corners: Array[Vector3] = []
	reached = nav.find_path(Vector3(0.5, 0.0, 0.5), Vector3(4.5, 0.0, 0.5), corners) == Navigation.PathStatus.COMPLETE
	turns = corners.size()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="MazeNav.cs" %}
```csharp
using System.Collections.Generic;

public partial class MazeNav : SimulatedIdentity
{
    public Navigation.NavMesh Nav;
    public bool Reached;
    public int Turns;

    [On<Events.EarlySpawned>]
    void BuildNav()
    {
        var floor = new Geometry.Mesh();
        for (int z = 0; z < 5; z++)
            for (int x = 0; x < 5; x++)
                if (x != 2 || z == 4)   // a wall along x = 2, with a gap at the far end
                    floor.AddGrid(new Vector3(x + 0.5f, 0f, z + 0.5f), Vector2.One, Vector2I.One);   // a 1 by 1 tile
        Nav = Navigation.NavMesh.FromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    [Simulate]
    void Plan()
    {
        var corners = new List<Vector3>();
        Reached = Nav.FindPath(new Vector3(0.5f, 0f, 0.5f), new Vector3(4.5f, 0f, 0.5f), corners) == Navigation.PathStatus.Complete;
        Turns = corners.Count;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="maze-nav.ts" %}
```ts
import { Events, Geometry, Navigation, on, PathStatus, Simulated, simulate, Vec2, Vec3, type i32 } from "@purrnet/cheetah";

export class MazeNav extends Simulated {
    nav = new Navigation.NavMesh();
    reached = false;
    turns: i32 = 0;

    @on(Events.EarlySpawned)
    buildNav() {
        const floor = new Geometry.Mesh();
        for (let z = 0; z < 5; z++)
            for (let x = 0; x < 5; x++)
                if (x !== 2 || z === 4)   // a wall along x = 2, with a gap at the far end
                    floor.addGrid(new Vec3(x + 0.5, 0, z + 0.5), new Vec2(1, 1), 1, 1);   // a 1 by 1 tile
        this.nav = Navigation.NavMesh.fromMesh(floor);
    }

    // From one side of the wall to the other: Complete, around the wall through the gap
    @simulate plan() {
        const path = this.nav.findPath(new Vec3(0.5, 0, 0.5), new Vec3(4.5, 0, 0.5));
        this.reached = path.status === PathStatus.Complete;
        this.turns = path.corners.length;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="MazeNav.h" %}
```cpp
UCLASS()
class AMazeNav : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FMatchNavMesh Nav;
	UPROPERTY() bool bReached = false;
	UPROPERTY() int32 Turns = 0;

	ON(EarlySpawned) void BuildNav()
	{
		FMatchMesh Floor;
		for (int32 Y = 0; Y < 5; Y++)
		{
			for (int32 X = 0; X < 5; X++)
			{
				if (X == 2 && Y != 4) continue;                  // a wall along X = 2, with a gap at the far end
				Floor.AddGrid(FVector(X * 100 + 50, Y * 100 + 50, 0), FVector2D(100, 100), FIntPoint(1, 1));   // a tile of a meter
			}
		}
		Nav = FMatchNavMesh::FromMesh(Floor);
	}

	// From one side of the wall to the other: Complete, around the wall through the gap
	SIMULATE() void Plan()
	{
		TArray<FVector> Corners;
		bReached = Nav.FindPath(FVector(50, 50, 0), FVector(450, 50, 0), Corners) == EPathStatus::Complete;
		Turns = Corners.Num();
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

You don't need to weld the tiles (merge their shared points). A navigation mesh joins triangles wherever their corners meet.

## Make some ground slower

Each triangle has an *area*, a number from `0` to `31`. Each area has a cost of at least `1`. A path prefers cheap ground, such as a road at cost `1` beside mud at cost `4`.

1. Set the navigation mesh's `areas`, one per triangle.
2. Set its `costs`, one per area.
3. Build it again.

## Keep a path out of some areas

Every query also takes a **mask** of the areas it may use, `1 << area` for each one:

{% tabs %}
{% tab title="Unity" %}
```csharp
int roadsOnly = 1 << 0;
nav.FindPath(from, to, roadsOnly, corners);
```

The mask goes before the corners, or before the `out` point.
{% endtab %}
{% tab title="Godot" %}
```gdscript
var roads_only := 1 << 0
nav.find_path(from, to, corners, roads_only)
```

The mask comes last.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
int roadsOnly = 1 << 0;
Nav.FindPath(from, to, roadsOnly, corners);
```

The mask goes before the corners, or before the `out` point.
{% endtab %}
{% tab title="Three.js" %}
```ts
const roadsOnly = 1 << 0;
this.nav.findPath(from, to, roadsOnly);
```

The mask comes last.
{% endtab %}
{% tab title="Unreal" %}
```cpp
const int32 RoadsOnly = 1 << 0;
Nav.FindPath(From, To, Corners, RoadsOnly);
```

The mask comes last.
{% endtab %}
{% endtabs %}

* **If the goal is in an area the mask leaves out**, it is moved to the nearest allowed triangle. The path is `Complete` up to that border.
* **If the goal is on allowed ground that can't be reached**, the path is `Partial`. For example, two rooms of area `0` with a locked doorway of another area between them.

## All the calls on a mesh made in code

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.FromMesh(mesh)` | A navigation mesh built from a `Geometry.Mesh`, ready to query |
| `nav.FindPath(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid` |
| `nav.Nearest(point, out onSurface)` | The index of the nearest walkable triangle (`-1` if there is none), and the nearest walkable point |
| `nav.Raycast(from, to, out hit)` | `true` when the walk leaves the walkable surface, and `hit`, where it leaves |
| `nav.TriangleCount()` | How many triangles it has |
| `nav.Build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% tab title="Godot" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.from_mesh(mesh)` | A navigation mesh built from a `Geometry.MeshData`, ready to query |
| `nav.find_path(from, to, corners)` | The path's corners in `corners`, and a `Navigation.PathStatus`: `COMPLETE`; `PARTIAL`, as near as it gets; or `INVALID` |
| `nav.nearest(point)` | `found`, `triangle` (`-1` if there is none), and `point`, the nearest walkable point |
| `nav.raycast(from, to)` | `hit`, true when the walk leaves the walkable surface, and `point`, where it stops |
| `nav.triangle_count()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% tab title="Three.js" %}
| Call | Gives |
|---|---|
| `Navigation.NavMesh.fromMesh(mesh)` | A navigation mesh built from a `Geometry.Mesh`, ready to query |
| `nav.findPath(from, to)` | `status` (`PathStatus.Complete`; `Partial`, as near as it gets; or `Invalid`) and `corners` |
| `nav.nearest(point)` | `found`, `triangle` (`-1` if there is none), and `point`, the nearest walkable point |
| `nav.raycast(from, to)` | `hit`, true when the walk leaves the walkable surface, and `point`, where it stops |
| `nav.triangleCount()` | How many triangles it has |
| `nav.build()` | Builds it again after you change its lists (`true` when the triangles are valid) |
{% endtab %}
{% tab title="Unreal" %}
| Call | Gives |
|---|---|
| `FMatchNavMesh::FromMesh(Mesh)` | A navigation mesh built from an `FMatchMesh`, ready to query |
| `Nav.FindPath(From, To, Corners)` | The path's corners in `Corners`, and an `EPathStatus`: `Complete`; `Partial`, as near as it gets; or `Invalid` |
| `Nav.Nearest(Point, OnSurface)` | The index of the nearest walkable triangle (`-1` if there is none), and the nearest walkable point |
| `Nav.Raycast(From, To, Hit)` | `true` when the walk leaves the walkable surface, and `Hit`, where it leaves |
| `Nav.TriangleCount()` | How many triangles it has |

In a Blueprint, they are the nodes under **Cheetah > Match > Navigation**.
{% endtab %}
{% endtabs %}

## Details

* For a mesh made in code, up is +Y (+Z in Unreal), and the triangles must face up.

{% tabs %}
{% tab title="Unity" %}
* Unity's own `NavMeshAgent`, and the rest of `UnityEngine.AI`, can't be used in simulated code. Use a `PurrNavMeshAgent`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* Godot's own `NavigationAgent3D` and `NavigationServer3D` can't be used in simulated code. Use a `PurrNavigationAgent3D`.
{% endtab %}
{% tab title="Unreal" %}
* Unreal's own navigation system and an AI Controller's **Move To** run on this machine only. Use the calls above in simulated code.
* On a mesh made in code, only triangles that face up are walked on. So a box is walked on its top.
{% endtab %}
{% endtabs %}

## Next

* [Procedural geometry](geometry.md): build the ground the navigation mesh is made from.
* [Behavior trees](behavior-trees.md): decide where the AI should walk.
