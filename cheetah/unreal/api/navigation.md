---
description: "API reference of Cheetah for Unreal. Paths, agents and behavior trees that are part of the match."
---

# Navigation and AI

To learn how to use this, read [Navigation](../../world/navigation.md), [Behavior trees](../../world/behavior-trees.md) or [State machines](../../world/state-machines.md).

{% version range=">=0.57.0" %}
## FMatchNavigation

`struct FMatchNavigation`

Paths over the ground that the level's Nav Mesh Bounds Volumes have made in the editor: FMatchNavigation::FindPath(From, To, Corners). There's nothing to add to the level, and every machine gets the same path, to the bit. An AreaMask has a bit for each area it may walk, and -1 is every one.

| Method | What it does |
|---|---|
| `static EPathStatus FindPath(const FVector& From, const FVector& To, TArray<FVector>& Corners, int32 AreaMask = -1)` | Fills Corners with the points to walk to in turn, the start's and the end's included, each on the ground. |
| `static bool Nearest(const FVector& Point, FVector& OnGround, int32 AreaMask = -1)` | The point of the ground nearest Point. False for no ground, and it's Point then. |
| `static bool Raycast(const FVector& From, const FVector& To, FVector& Hit, int32 AreaMask = -1)` | Whether the ground ends on the way from From straight to To. Hit is where, or To. |
| `static FMatchNavAgent For(FName Agent)` | The ground made for another of the project's agents, by its name in Project Settings > Navigation System. Without it, it's the first's. |
| `static int32 MaskOf(TSubclassOf<UNavAreaBase> Area)` | The bit an AreaMask has for an area: MaskOf(UNavArea_Road::StaticClass()) for its ground alone, and ~MaskOf(...) for all the rest. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static void SetGround(ASimulatedActor* Actor, const FMatchNavMesh& Ground, float Radius = 50)` | Gives an Actor ground made in simulated code, in the Actor's own space, from the next tick on: FMatchNavigation::SetGround(this, FMatchNavMesh::FromMesh(Floor)). It goes where the Actor does and with it, and a Purr Path Following and the calls above walk it as they do the level's. An empty one takes away what it had. Radius is of those who walk it: what blocks the ground there is passed by that far. |
| `static void SetObstacle(ASimulatedActor* Actor, const FMatchNavObstacle& Obstacle)` | Blocks the ground where an Actor is, as long as it's there: a crate set down, a wall just built. Every path goes round it, and it goes where the Actor does. An Actor has one, and another takes its place. The level's NavMesh needs its Runtime Generation set to Dynamic Modifiers Only or Dynamic. |
| `static void RemoveObstacle(ASimulatedActor* Actor)` | Takes away what SetObstacle gave it. |
| `static void SetLinks(ASimulatedActor* Actor, const TArray<FNavigationLink>& Links)` | Gives an Actor links that paths go over from the next tick on, as a Nav Link Proxy's simple ones, in the Actor's own space: FMatchNavigation::SetLinks(this, { FNavigationLink(FVector(0, 0, 0), FVector(400, 0, -300)) }). They go where the Actor does and with it. Others take the place of those it was given, and an empty list takes them away. |
{% endversion %}

{% version range="[0.58.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `static void SetGround(ASimulatedActor* Actor, const FMatchNavMesh& Ground)` | Gives an Actor ground made in simulated code, in the Actor's own space, from the next tick on: FMatchNavigation::SetGround(this, FMatchNavMesh::FromMesh(Floor)). It goes where the Actor does and with it, and a Purr Path Following and the calls above walk it as they do the level's. An empty one takes away what it had. |
{% endversion %}
{% endversion %}

{% version range=">=0.59.0" %}
## EMatchNavShape

`enum EMatchNavShape`

What an FMatchNavObstacle is like.

`Box`, `Sphere`, `Capsule`
{% endversion %}

## EPathStatus

`enum EPathStatus`

What FMatchNavMesh::FindPath found.

| Value | What it means |
|---|---|
| `Complete` | From the start to the end. |
| `Partial` | The end can't be reached: the path is to the nearest point to it that can. |
| `Invalid` | There's no ground to walk on, or a point that isn't a number. |

{% version range=">=0.57.0" %}
## FMatchNavAgent

`struct FMatchNavAgent`

The ground made for one of the project's agents, by its name in Project Settings > Navigation System: FMatchNavigation::For(TEXT("Large")). Keep it in a UPROPERTY, or ask it at once.

| Property | What it is |
|---|---|
| `FName Name` | None is the project's first. |

| Method | What it does |
|---|---|
| `EPathStatus FindPath(const FVector& From, const FVector& To, TArray<FVector>& Corners, int32 AreaMask = -1) const` | Fills Corners with the points to walk to in turn, the start's and the end's included, each on the ground. |
| `bool Nearest(const FVector& Point, FVector& OnGround, int32 AreaMask = -1) const` | The point of the ground nearest Point. False for no ground, and it's Point then. |
| `bool Raycast(const FVector& From, const FVector& To, FVector& Hit, int32 AreaMask = -1) const` | Whether the ground ends on the way from From straight to To. Hit is where, or To. |
{% endversion %}

## FMatchNavMesh

`struct FMatchNavMesh`

What the match's AI walks over: Nav = FMatchNavMesh::FromMesh(Ground), then Nav.FindPath(From, To, Corners). Every machine gets the same path, to the bit. Keep it in a UPROPERTY. An AreaMask has a bit for each area it may walk, and -1 is every one.

| Property | What it is |
|---|---|
| `TArray<int32> Areas` | Each triangle's area, 0 to 31, or none for all 0. |
| `TArray<float> Costs` | What a meter costs in each area, 1 or more, or none for all 1. |

| Method | What it does |
|---|---|
| `static FMatchNavMesh FromMesh(const FMatchMesh& Mesh)` | Its triangles are the mesh's, which face up. |
| `EPathStatus FindPath(const FVector& From, const FVector& To, TArray<FVector>& Corners, int32 AreaMask = -1) const` | Fills Corners with the points to walk to in turn, the start's and the end's included, each on the ground. |
| `int32 Nearest(const FVector& Point, FVector& OnSurface, int32 AreaMask = -1) const` | The point of the ground nearest Point, and the triangle it's on, -1 for no ground. |
| `bool Raycast(const FVector& From, const FVector& To, FVector& Hit, int32 AreaMask = -1) const` | Whether the ground ends on the way from From straight to To. Hit is where, or To. |

{% version range=">=0.59.0" %}
## FMatchNavObstacle

`struct FMatchNavObstacle`

What an Actor blocks of the ground from code, in the Actor's own space: FMatchNavObstacle Crate; Crate.BoxExtent = FVector(60, 60, 50); FMatchNavigation::SetObstacle(this, Crate). A component does the same with its Dynamic Obstacle setting or a Nav Modifier beside it.

| Property | What it is |
|---|---|
| `EMatchNavShape Shape` | What is blocked: a box, a ball or a capsule. |
| `FVector BoxExtent` | Half of a Box's size. |
| `float SphereRadius` | Of a Sphere. |
| `float CapsuleRadius` | Of a Capsule. |
| `float CapsuleHalfHeight` | Half of a Capsule's height, its round ends too. |
| `FVector Center` | Its middle, from where the Actor is. |
| `TSubclassOf<UNavArea> AreaClass` | What the ground is there: UNavArea_Null is a hole that every path goes round, UNavArea_Obstacle is crossed where there's no other way, and any other costs what that does. With none it blocks nothing. |
| `bool bIncludeAgentHeight` | Whether the ground under it is blocked too, where those who walk there are too tall for it. |
{% endversion %}

{% version range=">=0.58.0" %}
## FPurrWay

`struct FPurrWay`

The way a Purr Path Following goes, as the match has it: that component's alone.

| Method | What it does |
|---|---|
| `void WalksFor(FName Agent, float Radius, float Height)` | None is the agent whose ground fits one of this size. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `void SetsOff(bool bAnew, bool bStands)` | bStands: it's on the ground, and so not on its way over a link. |
| `bool Heads(const FVector& Feet, float Height, float Near, bool bStands)` | Takes it on from where its Actor's feet are: false where there's no ground under it, or no way. |
| `bool IsOnLink() const` | Whether it's between a link's two ends. |
| `void TellsOfLink(AActor* Who, float Up)` | Has Who hear ON(SmartLinkReached) where it just came to a smart link. Up is from its feet to its own place. |
| `bool IsFound() const` | Whether it knows its way from where it is. |
{% endversion %}

| Method | What it does |
|---|---|
| `FVector Goal() const` | Where it was sent, which goes with the ground it's on. |
| `FVector StandsAt() const` | Where it stands, in its ground's own space. |
| `float LeftPastNext() const` | How long its path is past the next point. |
| `TArray<FVector> Points(bool bGoes) const` | Its corners in the world, or none: in simulated code and in this machine's own. |

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `bool Heads(const FVector& Feet, float Height, float Near)` | Takes it on from where its Actor's feet are: false where there's no ground under it, or no way. |
{% endversion %}
{% endversion %}

## EBehaviorStatus

`enum EBehaviorStatus`

How a behavior tree's leaf went this tick.

| Value | What it means |
|---|---|
| `Running` | Not done: it's asked again next tick. |
| `Success` | It did what it's for. |
| `Failure` | It couldn't: a Selector tries its next, and a Sequence gives up. |

## TBehaviorTree

`class TBehaviorTree`

A behavior tree of a simulated class: what its Actor tries each tick, in what order. A leaf is a method of the class's that takes nothing and returns an EBehaviorStatus. Where each Actor is in the tree is the match's.

```cpp
static inline const TBehaviorTree<AGuard> Brain = TBehaviorTree<AGuard>::Selector(
    &AGuard::HandleStunned,
    TBehaviorTree<AGuard>::Sequence(&AGuard::See, &AGuard::Chase),
    TBehaviorTree<AGuard>::Cooldown(10, &AGuard::Patrol));
SIMULATE() void Think() { Brain.Run(this); }
```

A leaf that is Running is asked again next tick, and nothing before it is: Brain.Reset(this) starts from the root. Run and Reset work in simulated code only.

| Method | What it does |
|---|---|
| `static TBehaviorTree Sequence(const TChildren&... Children)` | Its children in turn while they succeed: Success once all have, Failure at the first that fails. |
| `static TBehaviorTree Selector(const TChildren&... Children)` | Its children in turn while they fail: Success at the first that succeeds, Failure once all have failed. |
| `static TBehaviorTree Inverter(const TBehaviorTree& Child)` | Its child's Success is Failure, and its Failure Success. |
| `static TBehaviorTree Succeeder(const TBehaviorTree& Child)` | Success whatever its child gives. |
| `static TBehaviorTree Repeat(int32 Times, const TBehaviorTree& Child)` | Its child so many times, once a tick at most (0: for ever). Failure at its first. |
| `static TBehaviorTree Cooldown(int32 Ticks, const TBehaviorTree& Child)` | Its child, then Failure without running it for so many ticks after it finished. |
| `static TBehaviorTree Wait(int32 Ticks)` | Running for so many ticks, then Success. |
| `EBehaviorStatus Run(T* Self) const` | Runs this tick's leaves, and gives what the root did when it last finished. Called from the class's own methods with this. |
| `void Reset(T* Self) const` | The tree from its root again, at the next run. |

## TStateMachine

`class TStateMachine`

A state machine over an enum UPROPERTY of a simulated class: set the field to change state. Each state names its Enter, Simulate and Exit, methods of the class with no parameters (nullptr for none). Run enters a state set since the last run, the old state's Exit first, then runs the state's Simulate.

```cpp
static inline const TStateMachine<AGuard, EGuardMode> Machine = TStateMachine(&AGuard::Mode)
    .State(EGuardMode::Patrol, nullptr, &AGuard::Patrol)
    .State(EGuardMode::Chase, &AGuard::Shout, &AGuard::Chase, &AGuard::Calm);
SIMULATE() void Think() { Machine.Run(this); }
```

It's the match's: Run, Restart and TicksIn work in simulated code only.

| Method | What it does |
|---|---|
| `TStateMachine State(TState Value, FMethod Enter = nullptr, FMethod Simulate = nullptr, FMethod Exit = nullptr) const` | A state and its methods. |
| `void Run(T* Self) const` | Enters a state set since the last run, then runs the state's Simulate. Called from the class's own methods with this. |
| `void Restart(T* Self) const` | Enters the state again at the next run, though it hasn't changed. |
| `int32 TicksIn(const T* Self) const` | Ticks since the state was entered: 0 in the tick it was. |
