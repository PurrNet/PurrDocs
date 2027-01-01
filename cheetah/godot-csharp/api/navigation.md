---
description: "API reference of Cheetah for Godot C#. Paths, agents and behavior trees that are part of the match."
---

# Navigation and AI

To learn how to use this, read [Navigation](../../world/navigation.md), [Behavior trees](../../world/behavior-trees.md) or [State machines](../../world/state-machines.md).

## Navigation

`static class Navigation`

Finds paths for AI in simulated code, the same on every machine.

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, List<Vector3> corners)` | The path from `from` to `to` over the navigation meshes baked in the match's scenes and the `NavigationLink3D`s between them, as its corners: both ends are in it, each at the nearest walkable point. Every machine finds the same path. `PathStatus.Partial` leads as near as can be walked. |
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, int mask, List<Vector3> corners)` | The path from `from` to `to` through the regions with a navigation layer in `mask` alone, as its corners. |
| `bool Nearest(Vector3 p, out Vector3 point)` | The walkable point nearest `p`. False where the match has no baked ground to walk. |
| `bool Nearest(Vector3 p, int mask, out Vector3 point)` | The walkable point nearest `p`, in the areas in `mask` alone. False where there is none. |
| `bool Raycast(Vector3 from, Vector3 to, out Vector3 hit)` | Whether something stops a straight walk along the ground from `from` to `to`, and where: the edge of what's walkable. Where nothing does, `hit` is the end. |
| `bool Raycast(Vector3 from, Vector3 to, int mask, out Vector3 hit)` | Whether something stops a straight walk along the ground, in the areas in `mask` alone, and where. |
{% endversion %}

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `void SetGround(Node on, Navigation.NavMesh mesh, float radius = 0.5, float step = 0.4)` | Gives an object a NavMesh as its ground, for agents and `Navigation.FindPath` to walk beside those baked in the editor: `Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor))`. The mesh is in the object's own space, so the ground moves with the object, and it's gone when the object is. An empty NavMesh takes it away. It's walked from the next tick on. |
| `void SetGround(Entity on, Navigation.NavMesh mesh, float radius = 0.5, float step = 0.4)` | Gives an entity a NavMesh as its ground, as the one for an object does. |
| `void SetObstacle(Node on, Navigation.Obstacle shape)` | Puts an obstacle where a node is, by the settings of a `NavigationObstacle3D`: `Navigation.SetObstacle(this, new Navigation.Obstacle { Radius = 1f })`. Agents go around it, and with `Obstacle.AffectNavigationMesh` it cuts a hole in the ground. It goes where the node goes, and is gone when the node is. Set again, it's another. |
| `void SetObstacle(Entity on, Navigation.Obstacle shape)` | Gives an entity an obstacle that the match's agents go around. |
| `void RemoveObstacle(Node on)` | Takes away the obstacle that `Navigation.SetObstacle` gave a node. |
| `void RemoveObstacle(Entity on)` | Takes an entity's obstacle away, and the hole it cut. |
| `void SetLinks(Node on, List<Navigation.Link> links)` | Gives a node ways from one place on the ground to another, such as jumps, ladders and teleporters: `Navigation.SetLinks(this, new List<Navigation.Link> { new Navigation.Link { EndPosition = new Vector3(0, 0, -4) } })`. Paths and agents go over them as over a `NavigationLink3D` in the scene. They're in place of those it was given before, move with the node and go with it. An empty list takes them away. |
| `void SetLinks(Entity on, List<Navigation.Link> links)` | Gives an entity links that the match's agents go over, in place of those it was given before. |
{% endversion %}

{% version range="[0.58.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `void SetGround(Node on, Navigation.NavMesh mesh)` | Gives an object a NavMesh as its ground, for agents and `Navigation.FindPath` to walk beside those baked in the editor: `Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor))`. The mesh is in the object's own space, so the ground moves with the object, and it's gone when the object is. An empty NavMesh takes it away. It's walked from the next tick on. |
| `void SetGround(Entity on, Navigation.NavMesh mesh)` | Gives an entity a NavMesh as its ground, as the one for an object does. |
{% endversion %}

{% version range=">=0.59.0" %}
### Navigation.Link

`struct Navigation.Link`

One of those [`Navigation.SetLinks`](#navigation) gives a node: a `NavigationLink3D`'s settings, by their names and with its defaults.

| Property | What it is |
|---|---|
| `Vector3 StartPosition` | Where it begins, from the node's own place, which it turns with. It joins the nearest ground within the project's Default Link Connection Radius. |
| `Vector3 EndPosition` | Where it leads, from the node's own place. |
| `float EnterCost` | What going into it costs a path, in meters of walking. |
| `bool Enabled` | Whether paths may lead over it. |
| `bool Bidirectional` | Whether it's gone over from its end to its start too. |
| `uint NavigationLayers` | Who may go over it: agents that have one of these navigation layers. |
| `float TravelCost` | What each meter of it costs, against 1 for one of plain ground. |
{% endversion %}

### Navigation.NavMesh

`struct Navigation.NavMesh`

Ground made in code for AI to walk on, usually with `FromMesh`. Its triangles face up.

| Property | What it is |
|---|---|
| `List<Vector3> Vertices` | The points of the ground. |
| `List<int> Indices` | The triangles, as three indices into `Vertices` each. |
| `List<int> Areas` | Each triangle's area, from 0 to 31. Empty means they are all 0. |
| `List<float> Costs` | What a meter costs in each area, 1 or more. Paths avoid areas that cost more. Empty means they all cost 1. |
| `bool Built` | Whether `Build` has run, so paths can be found. |

| Method | What it does |
|---|---|
| `int TriangleCount()` | How many triangles the ground has. |
| `bool Build()` | Gets the ground ready for paths. Call it after you change its lists. False if they don't fit together, like an index with no vertex. |
| `int Nearest(Vector3 p, int mask, out Vector3 point)` | The walkable point nearest `p`, in the areas in `mask` alone. Returns its triangle, or -1 if there is none. |
| `int Nearest(Vector3 p, out Vector3 point)` | The walkable point nearest `p`. Returns its triangle, or -1 if there is none. |
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, int mask, List<Vector3> corners)` | The cheapest path, through the areas in `mask` alone. `corners` gets the points to walk to in turn, with both ends. |
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, List<Vector3> corners)` | The cheapest path. `corners` gets the points to walk to in turn, with both ends. |
| `bool Raycast(Vector3 from, Vector3 to, int mask, out Vector3 hit)` | Whether something stops a straight walk along the ground, in the areas in `mask` alone, and where. |
| `bool Raycast(Vector3 from, Vector3 to, out Vector3 hit)` | Whether something stops a straight walk along the ground, and where. |
| `static Navigation.NavMesh FromMesh(Geometry.Mesh mesh)` | Makes ground from a mesh, ready for paths. |

{% version range=">=0.59.0" %}
### Navigation.Obstacle

`struct Navigation.Obstacle`

What [`Navigation.SetObstacle`](#navigation) gives a node: a `NavigationObstacle3D`'s settings, by their names and with its defaults.

| Property | What it is |
|---|---|
| `float Radius` | How wide it is, from its middle. 0 is no circle. |
| `Vector3[] Vertices` | Its corners, for one that isn't round. The order they go round in says whether agents are kept out of it or in: turn it round for the other. |
| `Vector3 Velocity` | How it goes, for those who avoid it. Left at 0, it's measured. |
| `bool Use3DAvoidance` | Whether agents avoid it in all three directions, by `Obstacle.Radius` alone. |
| `bool AffectNavigationMesh` | Whether it cuts a hole in the ground, which paths lead around. |
| `bool CarveNavigationMesh` | Whether that hole is as wide as the obstacle, and not wider by the radius of those who walk the ground. |
| `float Height` | How tall it is. |
| `bool AvoidanceEnabled` | Whether agents avoid it. |
| `uint AvoidanceLayers` | The avoidance layers it's on: agents whose `AvoidanceMask` has one of them avoid it. |
{% endversion %}

### Navigation.PathStatus

`enum Navigation.PathStatus`

How far a path goes.

| Value | What it means |
|---|---|
| `Complete` | All the way to the end. |
| `Partial` | To the nearest point that can be walked to, as the end can't be. |
| `Invalid` | Nowhere: there is no ground to walk on. |

{% version range=">=0.58.0" %}
## PurrNavigationAgent3D

`class PurrNavigationAgent3D : Node`

Tells a node of the match the way over the scene's `NavigationRegion3D`s, the same on every machine, as Godot's `NavigationAgent3D` does: it gives the next point to go to, and the node's own code moves it there. Add a `Node` under a simulated node and attach `addons/purr/csharp/PurrNavigationAgent3D.cs` to it. In simulated code, take it as a parameter (`[Simulate] void Chase(PurrNavigationAgent3D agent)`) or keep it in a field (`agent = GetNode<PurrNavigationAgent3D>("PurrNavigationAgent3D");`). Set its `PurrNavigationAgent3D.TargetPosition`, and move to `PurrNavigationAgent3D.GetNextPathPosition` until `PurrNavigationAgent3D.IsNavigationFinished`. This machine's own code (`_Process`, a `[View]`) reads what the match shows this frame. What it would change stays as the match has it, with an error that says so. With `PurrNavigationAgent3D.AvoidanceEnabled` ticked, agents go around each other: set the `PurrNavigationAgent3D.Velocity` it wants every tick, and move the node by the one that `[On<Events.VelocityComputed>] void Safe(Events.VelocityComputed e)` is handed, which hits no other agent.

| Property | What it is |
|---|---|
| `float PathDesiredDistance` | How near it comes to a corner of its path before it goes for the next. |
| `float TargetDesiredDistance` | How near it comes to its target to have reached it. |
| `float PathHeightOffset` | How much lower than its path the node goes: `PurrNavigationAgent3D.GetNextPathPosition` is that far under it. |
| `float PathMaxDistance` | This far off its path it looks for another. |
| `uint NavigationLayers` | The navigation layers it walks: those of the `NavigationRegion3D`s. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `bool AvoidanceEnabled` | Whether it goes around other agents, and they around it. Off, `VelocityComputed` has the velocity as it was wanted. |
| `float Height` | How tall it is: an agent above or below another doesn't go around it. |
| `float Radius` | How wide it is, from its middle: agents keep theirs clear of each other's. It's no wider for the NavigationMesh, which is baked for one size. |
| `float NeighborDistance` | How far off it sees others. |
| `int MaxNeighbors` | How many others it goes around at once, the nearest of them. |
| `float TimeHorizonAgents` | How far ahead in time it looks at how others go. Longer, it turns earlier, and has fewer ways left in a crowd. |
| `float TimeHorizonObstacles` | How far ahead in time it looks at the `NavigationObstacle3D`s that have corners. At 0, it goes along one only when it touches it. |
| `float MaxSpeed` | The fastest it goes to get around others. |
| `bool Use3DAvoidance` | Whether it goes around others in all three directions, as what flies does. Agents that do and those that don't take no notice of each other. |
| `bool KeepYVelocity` | Whether `VelocityComputed` goes up and down as `PurrNavigationAgent3D.Velocity` does, without `PurrNavigationAgent3D.Use3DAvoidance`. Off, it stays level. |
| `uint AvoidanceLayers` | The avoidance layers it's on: those whose `PurrNavigationAgent3D.AvoidanceMask` has one of them go around it. |
| `uint AvoidanceMask` | The avoidance layers of the agents it goes around. |
| `float AvoidancePriority` | How much it matters, from 0 to 1: it goes around those that matter as much or more, and not around those that matter less. |
| `Vector3 Velocity` | The velocity it wants, until it's set again. Simulated code sets it, and moves the node in what `[On<Events.VelocityComputed>]` runs. |
{% endversion %}

| Property | What it is |
|---|---|
| `Vector3 TargetPosition` | Where it's going. Simulated code sets it, and the path there is found as it's next asked. |

| Method | What it does |
|---|---|
| `bool GetNavigationLayerValue(int layerNumber)` | Whether it walks a navigation layer, from 1 to 32. |
| `void SetNavigationLayerValue(int layerNumber, bool value)` | Has it walk a navigation layer, from 1 to 32, or not. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `void SetVelocityForced(Vector3 velocity)` | Tells the others how it goes already, which they go around in this tick: after a teleport, or where other code moves the node. For simulated code. |
| `bool GetAvoidanceLayerValue(int layerNumber)` | Whether it's on an avoidance layer, from 1 to 32. |
| `void SetAvoidanceLayerValue(int layerNumber, bool value)` | Puts it on an avoidance layer, from 1 to 32, or takes it off. |
| `bool GetAvoidanceMaskValue(int maskNumber)` | Whether it goes around the agents on an avoidance layer, from 1 to 32. |
| `void SetAvoidanceMaskValue(int maskNumber, bool value)` | Has it go around the agents on an avoidance layer, from 1 to 32, or not. |
{% endversion %}

| Method | What it does |
|---|---|
| `Vector3 GetNextPathPosition()` | The place to go to next: the corner of its path it's on its way to. Where the node is, with nowhere to go. |
| `bool IsNavigationFinished()` | Whether it's done: at its target, at the end of its path, or with nowhere to go. |
| `bool IsTargetReachable()` | Whether its path comes as near to its target as `PurrNavigationAgent3D.TargetDesiredDistance`. |
| `bool IsTargetReached()` | Whether it came to its target since that was set. |
| `float DistanceToTarget()` | How far its target is from the node, straight. |
| `Vector3 GetFinalPosition()` | Where its path ends. |
| `Vector3[] GetCurrentNavigationPath()` | Every corner of its path, those it passed too. |
| `int GetCurrentNavigationPathIndex()` | Which corner of its path it's on its way to. |
{% endversion %}

## BehaviorNode

`delegate BehaviorStatus BehaviorNode<T>(T agent)`

A step of a [`BehaviorTree`](#behaviortree), like `g => g.Patrol()`, or steps put together with its static methods.

## BehaviorStatus

`enum BehaviorStatus`

What a step of a [`BehaviorTree`](#behaviortree) returns.

| Value | What it means |
|---|---|
| `Running` | Not done yet. The tree comes straight back to this step on the next tick. |
| `Success` | It worked. |
| `Failure` | It didn't work, or doesn't apply now. |

## BehaviorTree

`class BehaviorTree<T>`

What an AI does each tick: try this, else that. Declare it once as a `static readonly` field of the class, and call `Run(this)` in a `[Simulate]` method. Each entity keeps its own place in the tree, as part of the match.

| Method | What it does |
|---|---|
| `static BehaviorNode<T> Sequence(params BehaviorNode<T>[] children)` | Runs the children in order until one fails or is running. Succeeds if they all do. |
| `static BehaviorNode<T> Selector(params BehaviorNode<T>[] children)` | Tries the children in order until one succeeds or is running. Fails if they all do.<br>It goes straight back to a running child on the next tick. Return `Success` from a step that something earlier in the list may interrupt. |
| `static BehaviorNode<T> Inverter(BehaviorNode<T> child)` | Turns the child's success into failure, and its failure into success. |
| `static BehaviorNode<T> Succeeder(BehaviorNode<T> child)` | Succeeds whether the child succeeds or fails. |
| `static BehaviorNode<T> Repeat(int times, BehaviorNode<T> child)` | Runs the child this many times, at most once a tick, and fails the first time the child does. 0 repeats forever. |
| `static BehaviorNode<T> Cooldown(int ticks, BehaviorNode<T> child)` | Runs the child. Once it finishes, fails without running it again for this many ticks. |
| `static BehaviorNode<T> Wait(int ticks)` | Is running for this many ticks, then succeeds. |
| `static BehaviorNode<T> Leaf(Func<T, BehaviorStatus> leaf)` | A step that is a static method: `BehaviorTree<Guard>.Leaf(Patrol)`. |
| `BehaviorStatus Run(T agent)` | Runs the tree for this tick, from where the entity is in it. Simulated code only. |
| `void Reset(T agent)` | Starts the tree from the top for this entity, for example to interrupt a running step. Simulated code only. |
