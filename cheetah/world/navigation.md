---
description: Make an enemy find its way through your level with an agent, or find a path yourself.
---

# Navigation

An agent finds its way around the level for you. Send it to a place, and it walks around the walls, along the same path on every machine.

{% tabs %}
{% tab title="Unity" %}
## Chase a player

1. Bake your level as you would for Unity's own agents: add a **NavMesh Surface**, press **Bake**, and save the scene.
2. Add a **PurrNavMeshAgent** to your enemy. If it has a `NavMeshAgent`, right-click that one and choose **Make Simulated**.
3. Add this script:

{% code title="Enemy.cs" %}
```csharp
public class Enemy : SimulatedIdentity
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

The agent has the same settings and calls as Unity's `NavMeshAgent`. It moves the object itself.

## Find a path yourself

To ask for a path without an agent, use `Navigation` in simulated code:

```csharp
var corners = new List<Vector3>();
var status = Navigation.FindPath(transform.position, goal, corners);
if (status == Navigation.PathStatus.Complete) Follow(corners);
```

| Call | What you get |
|---|---|
| `Navigation.FindPath(from, to, corners)` | The path in `corners`, and if it is `Complete`, `Partial` (as near as it gets) or `Invalid` (no ground) |
| `Navigation.Nearest(point, out onGround)` | The nearest walkable point. `false` if there is no ground |
| `Navigation.Raycast(from, to, out stop)` | `true` if a straight walk leaves the ground, and where |
| `Navigation.For("Large").FindPath(...)` | The same calls for another agent type, by its name in the Navigation window |

To use only some areas, add an area mask before the last argument. `1 << 3` is area number 3 in the Navigation window.
{% endtab %}
{% tab title="Godot" %}
## Chase a player

1. Bake your level as you would for Godot's own agents: add a **NavigationRegion3D**, press **Bake NavigationMesh**, and save the scene.
2. Add a **PurrNavigationAgent3D** right under your enemy.
3. Add this script to the enemy:

{% code title="enemy.gd" %}
```gdscript
class_name Enemy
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
	var next := agent.get_next_path_position()
	velocity = position.direction_to(next) * speed
	move_and_slide()


#@on(agent.target_reached)
func _bite() -> void:
	bites += 1
```
{% endcode %}

The agent has the same names as Godot's `NavigationAgent3D`. It gives you the next point, and your code moves the body.

Its other signals are `navigation_finished`, `path_changed` and `waypoint_reached`.

## Find a path yourself

To ask for a path without an agent, use `Navigation` in simulated code:

```gdscript
var corners: Array[Vector3] = []
var status := Navigation.find_path(position, goal, corners)
if status == Navigation.PathStatus.COMPLETE:
	_follow(corners)
```

| Call | What you get |
|---|---|
| `Navigation.find_path(from, to, corners)` | The path in `corners`, and if it is `COMPLETE`, `PARTIAL` (as near as it gets) or `INVALID` (no ground) |
| `Navigation.nearest(point)` | `point`, the nearest walkable one. `found` is false if there is no ground |
| `Navigation.raycast(from, to)` | `hit` is true if a straight walk leaves the ground, and `point` is where |

To use only some regions, add a mask of navigation layers at the end. `1 << 1` is layer 2. For a larger enemy, bake a region with its radius on its own layer.
{% endtab %}
{% tab title="Godot C#" %}
## Chase a player

1. Bake your level as you would for Godot's own agents: add a **NavigationRegion3D**, press **Bake NavigationMesh**, and save the scene.
2. Add a `Node` right under your enemy, name it `Agent`, and attach `addons/purr/csharp/PurrNavigationAgent3D.cs` to it. The **PurrNavigationAgent3D** in the Add Child Node dialog is for GDScript only.
3. Add this script to the enemy:

{% code title="Enemy.cs" %}
```csharp
public partial class Enemy : SimulatedCharacterBody3D
{
    [Export] public Node3D Target;
    [Export] public float Speed = 4;
    public int Bites;

    PurrNavigationAgent3D agent;

    public override void _Ready() =>
        agent = GetNode<PurrNavigationAgent3D>("Agent");

    [Simulate]
    void Chase()
    {
        if (Target == null) return;
        agent.TargetPosition = Target.Position;
        if (agent.IsNavigationFinished()) return;
        var next = agent.GetNextPathPosition();
        Velocity = Position.DirectionTo(next) * Speed;
        MoveAndSlide();
    }

    [On<Events.TargetReached>]
    void Bite() => Bites++;
}
```
{% endcode %}

The agent has the same names as Godot's `NavigationAgent3D`. It gives you the next point, and your code moves the body.

Its other events are `Events.NavigationFinished`, `Events.PathChanged` and `Events.WaypointReached`.

## Find a path yourself

To ask for a path without an agent, use `Navigation` in simulated code:

```csharp
var corners = new List<Vector3>();
var status = Navigation.FindPath(Position, Goal, corners);
if (status == Navigation.PathStatus.Complete) Follow(corners);
```

| Call | What you get |
|---|---|
| `Navigation.FindPath(from, to, corners)` | The path in `corners`, and if it is `Complete`, `Partial` (as near as it gets) or `Invalid` (no ground) |
| `Navigation.Nearest(point, out onGround)` | The nearest walkable point. `false` if there is no ground |
| `Navigation.Raycast(from, to, out stop)` | `true` if a straight walk leaves the ground, and where |

To use only some regions, add a mask of navigation layers before the last argument. `1 << 1` is layer 2. For a larger enemy, bake a region with its radius on its own layer.
{% endtab %}
{% tab title="Three.js" %}
## Give the level some ground

On the web, there's no editor to bake a level in. An entity gives the ground in code:

{% code title="floor.ts" %}
```ts
import {
    Events, Geometry, Navigation, on, Simulated, Vec2, Vec3,
} from "@purrnet/cheetah";

export class Floor extends Simulated {
    @on(Events.Spawned) build() {
        const floor = new Geometry.Mesh();
        floor.addGrid(Vec3.zero, new Vec2(20, 20), 1, 1);
        Navigation.setGround(this, Navigation.NavMesh.fromMesh(floor));
    }
}
```
{% endcode %}

[Walkable ground made in code](navigation/ground-in-code.md) shows walls and slower ground.

## Chase a player

{% code title="enemy.ts" %}
```ts
import {
    defineEntity, PurrNavMeshAgent, Simulated, simulate, type i32,
} from "@purrnet/cheetah";

export class Enemy extends Simulated {
    target: Simulated | null = null;
    bites: i32 = 0;

    @simulate chase(agent: PurrNavMeshAgent) {
        if (this.target === null) return;
        agent.setDestination(this.target.position);
        if (agent.remainingDistance < 1.5) this.bites++;
    }
}

export const EnemyEntity = defineEntity({
    enemy: Enemy,
    agent: new PurrNavMeshAgent({ speed: 3.5 }),
});
```
{% endcode %}

The agent moves the entity itself.

## Find a path yourself

To ask for a path without an agent, use `Navigation` in simulated code:

| Call | What you get |
|---|---|
| `Navigation.findPath(from, to)` | The path in `corners`, and a `status`: `PathStatus.Complete`, `Partial` (as near as it gets) or `Invalid` (no ground) |
| `Navigation.nearest(point)` | `point`, the nearest walkable one. `found` is false if there is no ground |
| `Navigation.raycast(from, to)` | `hit` is true if a straight walk leaves the ground, and `point` is where |
{% endtab %}
{% tab title="Unreal" %}
## Chase a player

1. Put a **Nav Mesh Bounds Volume** around the level's ground, use **Build > Build Paths**, and save the level.
2. Give your enemy a **Purr Character Movement** and a **Purr Path Following** component.
3. Tell it where to walk:

{% code title="Enemy.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/CapsuleComponent.h"
#include "PurrPathFollowing.h"
#include "Enemy.generated.h"

UCLASS()
class AEnemy : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<ASimulatedActor> Target;
	UPROPERTY() int32 Bites = 0;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrCharacterMovement> Movement;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrPathFollowing> Path;

	AEnemy()
	{
		RootComponent =
			CreateDefaultSubobject<UCapsuleComponent>(TEXT("Capsule"));
		Movement =
			CreateDefaultSubobject<UPurrCharacterMovement>(TEXT("Movement"));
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

You can ask for the same target every tick. The calls have the names of an AI Controller's: `MoveToLocation`, `StopMovement`, `PauseMove` and `ResumeMove`. In a Blueprint, they are nodes of the component.

## Find a path yourself

To ask for a path without the component, use `FMatchNavigation` in simulated code:

```cpp
TArray<FVector> Corners;
const EPathStatus Status =
	FMatchNavigation::FindPath(GetActorLocation(), Goal, Corners);
if (Status == EPathStatus::Complete) Follow(Corners);
```

| Call | What you get |
|---|---|
| `FindPath(From, To, Corners)` | The path in `Corners`, and if it is `Complete`, `Partial` (as near as it gets) or `Invalid` (no ground) |
| `Nearest(Point, OnGround)` | The nearest walkable point. `false` if there is no ground |
| `Raycast(From, To, Stop)` | `true` if a straight walk leaves the ground, and where |
| `For(TEXT("Large")).FindPath(...)` | The same calls for another agent, by its name in **Project Settings > Navigation System** |
| `MaskOf(UNavArea_Road::StaticClass())` | An area as a mask. Add it as the last argument to walk only there, or `~MaskOf(...)` to stay out |

In a Blueprint, they are the nodes under **Cheetah > Match > Navigation**. C++ that names an area's class needs `"NavigationSystem"` in your `.Build.cs`.
{% endtab %}
{% endtabs %}

## Good to know

* **The path is ready on the next line.** You don't wait a frame for it.
* **Use agents when you have many walkers.** They search only when they have to. A search each tick for each walker is slow.
* **A path can start with corners you've already reached.** Skip the ones close to you.

{% tabs %}
{% tab title="Unity / Three.js" %}
* **Does the object have a dynamic body?** Make the body kinematic. Or turn off `updatePosition`, and move the body by the agent's `desiredVelocity`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **A NavMesh Surface on a simulated object moves with it,** such as the deck of a ship.
{% endtab %}
{% endtabs %}

* **A button or a HUD can read an agent.** To send it somewhere, use a [command](../simulated-code/commands.md).

{% version range="<=0.58.0" %}
What it can't do:

* **Agents walk through each other.** They don't steer around other agents.
* **Agents and paths don't use links,** such as a jump, a ladder or a door.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
* **The baked ground doesn't change.** An obstacle or a new wall doesn't cut into it during the match. For ground that changes, [make it in code](navigation/ground-in-code.md).
{% endtab %}
{% endtabs %}
{% endversion %}

## Next

* [Doors, jumps and other characters](navigation/doors-and-jumps.md): open and close the way, cross a gap, and walk around each other.
* [Walkable ground made in code](navigation/ground-in-code.md): a raft, a maze or a level you generate.
* [Behavior trees](behavior-trees.md): let an enemy decide where to walk.
