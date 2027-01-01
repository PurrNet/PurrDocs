---
description: "API reference of Cheetah for Unity. Paths, agents and behavior trees that are part of the match."
---

# Navigation and AI

To learn how to use this, read [Navigation](../../world/navigation.md), [Behavior trees](../../world/behavior-trees.md) or [State machines](../../world/state-machines.md).

## Navigation

`static class Navigation`

Finds paths for AI in simulated code, the same on every machine.

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, List<Vector3> corners)` | The path from `from` to `to` over the NavMeshes baked in the match's scenes, as its corners: both ends are in it, each at the nearest walkable point. Every machine finds the same path. `PathStatus.Partial` leads as near as can be walked. |
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, int mask, List<Vector3> corners)` | The path from `from` to `to` through the areas in `mask` alone, as its corners: `1 << 3` is the fourth of the Navigation window's. |
| `bool Nearest(Vector3 p, out Vector3 point)` | The walkable point nearest `p`. False where the match has no baked ground to walk. |
| `bool Nearest(Vector3 p, int mask, out Vector3 point)` | The walkable point nearest `p`, in the areas in `mask` alone. False where there is none. |
| `bool Raycast(Vector3 from, Vector3 to, out Vector3 hit)` | Whether something stops a straight walk along the ground from `from` to `to`, and where: the edge of what's walkable. Where nothing does, `hit` is the end. |
| `bool Raycast(Vector3 from, Vector3 to, int mask, out Vector3 hit)` | Whether something stops a straight walk along the ground, in the areas in `mask` alone, and where. |
{% endversion %}

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `void SetGround(SimulatedIdentity on, Navigation.NavMesh mesh, float radius = 0.5, float step = 0.4)` | Gives an object a NavMesh as its ground, for agents and `Navigation.FindPath` to walk beside those baked in the editor: `Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor))`. The mesh is in the object's own space, so the ground moves with the object, and it's gone when the object is. An empty NavMesh takes it away. It's walked from the next tick on. |
| `void SetGround(Entity on, Navigation.NavMesh mesh, float radius = 0.5, float step = 0.4)` | Gives an entity a NavMesh as its ground, as the one for an object does. |
| `void SetObstacle(SimulatedIdentity on, Navigation.Obstacle obstacle)` | Gives an object an obstacle that the match's agents go around, or changes the one it has: `Navigation.SetObstacle(this, new Navigation.Obstacle { size = new Vector3(2, 2, 1), carving = true })`. It's what a NavMesh Obstacle on the object is, for one that code makes. It's gone when the object is. |
| `void SetObstacle(Entity on, Navigation.Obstacle obstacle)` | Gives an entity an obstacle that the match's agents go around, or changes the one it has. |
| `void RemoveObstacle(SimulatedIdentity on)` | Takes an object's obstacle away, and the hole it cut. |
| `void RemoveObstacle(Entity on)` | Takes an entity's obstacle away, and the hole it cut. |
| `void SetLinks(SimulatedIdentity on, List<Navigation.Link> links)` | Gives an object links that the match's agents go over, all of them at once: `Navigation.SetLinks(this, links)`, with a list of `Link`. They take the place of those it was given before, and an empty list takes them away. A NavMesh Link on the object stays as it is. |
| `void SetLinks(Entity on, List<Navigation.Link> links)` | Gives an entity links that the match's agents go over, in place of those it was given before. |
{% endversion %}

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `Navigation.AgentType For(string agentType)` | The NavMeshes baked for another agent type, by its name in the Navigation window: `Navigation.For("Large")`. Without it, they are those of the window's first, Humanoid. |
{% endversion %}

{% version range="[0.58.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `void SetGround(SimulatedIdentity on, Navigation.NavMesh mesh)` | Gives an object a NavMesh as its ground, for agents and `Navigation.FindPath` to walk beside those baked in the editor: `Navigation.SetGround(this, Navigation.NavMesh.FromMesh(floor))`. The mesh is in the object's own space, so the ground moves with the object, and it's gone when the object is. An empty NavMesh takes it away. It's walked from the next tick on. |
| `void SetGround(Entity on, Navigation.NavMesh mesh)` | Gives an entity a NavMesh as its ground, as the one for an object does. |
{% endversion %}

{% version range=">=0.57.0" %}
### Navigation.AgentType

`struct Navigation.AgentType`

The NavMeshes baked for one agent type ([`Navigation.For`](#navigation)).

| Method | What it does |
|---|---|
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, List<Vector3> corners)` | The path from `from` to `to` over the NavMeshes baked in the match's scenes, as its corners: both ends are in it, each at the nearest walkable point. Every machine finds the same path. `PathStatus.Partial` leads as near as can be walked. |
| `Navigation.PathStatus FindPath(Vector3 from, Vector3 to, int mask, List<Vector3> corners)` | The path from `from` to `to` through the areas in `mask` alone, as its corners: `1 << 3` is the fourth of the Navigation window's. |
| `bool Nearest(Vector3 p, out Vector3 point)` | The walkable point nearest `p`. False where the match has no baked ground to walk. |
| `bool Nearest(Vector3 p, int mask, out Vector3 point)` | The walkable point nearest `p`, in the areas in `mask` alone. False where there is none. |
| `bool Raycast(Vector3 from, Vector3 to, out Vector3 hit)` | Whether something stops a straight walk along the ground from `from` to `to`, and where: the edge of what's walkable. Where nothing does, `hit` is the end. |
| `bool Raycast(Vector3 from, Vector3 to, int mask, out Vector3 hit)` | Whether something stops a straight walk along the ground, in the areas in `mask` alone, and where. |
{% endversion %}

{% version range=">=0.59.0" %}
### Navigation.Link

`struct Navigation.Link`

A way from one point of the ground to another that agents go over, with the members and the defaults of Unity's NavMeshLink. Given to an object with [`Navigation.SetLinks`](#navigation).

| Property | What it is |
|---|---|
| `bool enabled` | Whether it's there. |
| `bool activated` | Whether agents may go into it. One that's on it already goes on. |
| `Vector3 startPoint` | Where it starts, in the object's own space. |
| `Vector3 endPoint` | Where it ends, in the object's own space. |
| `Transform startTransform` | The object it starts at, instead of `Link.startPoint`. |
| `Transform endTransform` | The object it ends at, instead of `Link.endPoint`. |
| `float width` | How wide it is, across the way it goes. 0 is a point. |
| `float costModifier` | What a meter of it costs, instead of what its `Link.area` does. Below 0, it's the area's. |
| `bool bidirectional` | Whether it goes both ways. Off, only from its start to its end. |
| `bool autoUpdate` | Whether it moves along with its object. Off, it stays where it was given. |
| `int area` | Its area, by the number the Navigation window has it under. Who doesn't walk that area doesn't take the link. |
| `string agentType` | Whose it is, by the agent type's name in the Navigation window. Empty is the window's first, Humanoid. |
{% endversion %}

### Navigation.NavMesh

`struct Navigation.NavMesh`

Ground made in code for AI to walk on, usually with `FromMesh`. Its triangles face up.

| Property | What it is |
|---|---|
| `List<Vector3> vertices` | The points of the ground. |
| `List<int> indices` | The triangles, as three indices into `vertices` each. |
| `List<int> areas` | Each triangle's area, from 0 to 31. Empty means they are all 0. |
| `List<float> costs` | What a meter costs in each area, 1 or more. Paths avoid areas that cost more. Empty means they all cost 1. |
| `bool built` | Whether `Build` has run, so paths can be found. |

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

What agents go around, with the members of Unity's NavMeshObstacle: a box of one meter that doesn't carve, where nothing else is said. Given to an object with [`Navigation.SetObstacle`](#navigation).

| Property | What it is |
|---|---|
| `bool enabled` | Whether it's there: agents walk through one that's off, and its hole is gone. |
| `NavMeshObstacleShape shape` | A box, or a capsule, which stands upright. |
| `Vector3 center` | Its middle, in the object's own space. |
| `Vector3 size` | How big it is, in the object's own space. A capsule's radius and height are the same size said otherwise. |
| `float radius` | How wide it is, from its middle. |
| `float height` | How high it is. |
| `bool carving` | Whether it cuts a hole in the NavMesh, so that paths lead around it, or nowhere where it shuts the only way. |
| `bool carveOnlyStationary` | Whether it only carves while it stands still. Off, its hole moves along with it. |
| `float carvingMoveThreshold` | How far it moves, in meters, before it counts as moving. |
| `float carvingTimeToStationary` | How long it stands still, in seconds, before it carves again. |
{% endversion %}

{% version range=">=0.59.0" %}
### Navigation.OffMeshLinkData

`struct Navigation.OffMeshLinkData`

A link that an agent is on, or comes to next ([`PurrNavMeshAgent.currentOffMeshLinkData`](#purrnavmeshagent)), with the members of Unity's OffMeshLinkData, for the match's agents.

| Property | What it is |
|---|---|
| `bool valid` | Whether there is one. Nothing else of it means anything where there isn't. |
| `bool activated` | Whether agents may go into it. |
| `OffMeshLinkType linkType` | A NavMesh Link, or one the bake made: a drop or a jump. |
| `Vector3 startPos` | The end of it that the agent goes in at. |
| `Vector3 endPos` | The end of it that the agent comes out at. |
| `NavMeshLink owner` | The NavMesh Link it is. None for one that the bake made, or that code did. |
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
## PurrNavMeshAgent

`class PurrNavMeshAgent : MonoBehaviour`

Walks its object over the match's NavMesh to where a \[Simulate\] method sends it.

| Property | What it is |
|---|---|
| `bool enabled` | Whether it walks. Turned off, it forgets where it was going. |
| `float speed` | The fastest it walks, in meters per second. |
| `float angularSpeed` | The fastest it turns, in degrees per second. |
| `float acceleration` | How fast it gains and loses speed, in meters per second each second. |
| `float stoppingDistance` | With this much of its path left it begins to stop, so it comes to stand within it. |
| `bool autoBraking` | Whether it slows down as it comes to the destination. |
| `float baseOffset` | How far above the ground the object's own place is. |
| `float radius` | How wide it is to other agents, from its middle, and how near a corner of its path it comes before it turns to the next. |
| `float height` | How tall it is: agents one above the other don't go around each other. It's put on ground up to four times as far off as this, and 8 meters at least. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `ObstacleAvoidanceType obstacleAvoidanceType` | How well it goes around other agents and obstacles. A lower quality minds fewer of those near it. With NoObstacleAvoidance it goes straight on, and is only kept from standing in them. |
| `int avoidancePriority` | Who goes around whom, from 0, who matters most, to 99: it doesn't go around agents with a higher number, and they go all the way around it. |
| `bool autoRepath` | Whether it finds a new path when the ground its path leads over changes, as when a carving obstacle shuts the way. Off, it walks the path it has: see `PurrNavMeshAgent.isPathStale`. |
{% endversion %}

| Property | What it is |
|---|---|
| `int areaMask` | The areas it walks, a bit each: `1 << 3` is the fourth of the Navigation window's. |
| `string agentType` | Whose NavMeshes it walks, by the agent type's name in the Navigation window. Empty is the window's first, Humanoid. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `bool autoTraverseOffMeshLink` | Whether it goes over NavMesh Links by itself, in a straight line at its own speed. Off, it stops where a link begins, and simulated code takes it over: move the object, then call `PurrNavMeshAgent.CompleteOffMeshLink`. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool updatePosition` | Whether it moves the object. Off, simulated code moves it, by `PurrNavMeshAgent.nextPosition`. |
| `bool updateRotation` | Whether it turns the object the way it walks. |
| `Vector3 destination` | Where it's going: the point of the ground nearest what it was given, or as near that as its path comes. Where it stands with nowhere to go. |
| `float remainingDistance` | How far it has to go along its path. Infinity where no way leads there, or there's no ground under it. |
| `bool hasPath` | Whether it has a path to walk. |
| `bool pathPending` | Always false: a path is found in the tick that asks for it. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `bool isPathStale` | Whether what's cut in the ground has changed since its path was found, so that something is on the path, or there may be a way where there was none. With `PurrNavMeshAgent.autoRepath` a new one is found by itself, most often in the same tick. |
{% endversion %}

| Property | What it is |
|---|---|
| `Navigation.PathStatus pathStatus` | Whether its path leads all the way, as near as can be walked, or nowhere. |
| `Vector3[] corners` | What's left of its path: where it stands, then each corner up to the end. Without a path, only where it stands. |
| `bool isStopped` | Whether it stays where it is and keeps its path. |
| `bool isOnNavMesh` | Whether it stands on the match's NavMesh. |
| `Vector3 velocity` | How fast it walks and where to. |
| `Vector3 desiredVelocity` | How it would walk if it could gain speed at once: along its path, and around other agents. |
| `Vector3 steeringTarget` | The corner of its path it walks to now. |
| `Vector3 nextPosition` | Where it moves the object: on the ground, and its base offset above it. Set, it's put on the ground nearest that and goes on from there. |
| `Vector3 pathEndPosition` | Where its path ends. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `bool isOnOffMeshLink` | Whether it's on a NavMesh Link, going over it or waiting to be taken over. |
| `Navigation.OffMeshLinkData currentOffMeshLinkData` | The link it's on. Not `OffMeshLinkData.valid` where it's on none. |
| `Navigation.OffMeshLinkData nextOffMeshLinkData` | The next link on its path. Not `OffMeshLinkData.valid` where there's none. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool SetDestination(Vector3 target)` | Sends it to the point of the ground nearest `target`. False where no way leads there. |
| `void ResetPath()` | Takes its path away, so it stops. |
| `bool Warp(Vector3 newPosition)` | Puts it on the ground nearest `newPosition` at once, with no path. False where there's none. |
| `void Move(Vector3 offset)` | Moves it by `offset` along the ground, as far as that goes. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `void CompleteOffMeshLink()` | Takes it off the link it's on, onto the ground at the link's end, and it walks on. For one with `PurrNavMeshAgent.autoTraverseOffMeshLink` off, once the code has brought it over. |
| `void ActivateCurrentOffMeshLink(bool activated)` | Closes the link it's on to every agent, or opens it again. This one still finishes its way over. |
{% endversion %}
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
