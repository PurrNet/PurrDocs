---
description: "API reference of Cheetah for the web. Paths, agents and behavior trees that are part of the match."
---

# Navigation and AI

To learn how to use this, read [Navigation](../../world/navigation.md), [Behavior trees](../../world/behavior-trees.md) or [State machines](../../world/state-machines.md).

## Navigation

`namespace Navigation`

Finds ways over the ground of the match, the same on every machine.

| Property | What it is |
|---|---|
| `PathStatus: typeof PathStatus` | Whether a path leads all the way. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `ObstacleAvoidanceType: typeof ObstacleAvoidanceType` | How well an agent goes around the others and what's in the way. |
{% endversion %}

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `setGround(entity: Simulated \| EntityHandle, navMesh: NavMesh, radius?: f32, step?: f32): void` | Gives an entity the ground that's walked on it, from the next tick on: `navMesh`, in the entity's own space. It moves and turns with the entity and goes when the entity does. Agents ([`PurrNavMeshAgent`](#purrnavmeshagent)) and the queries below walk it. A new one replaces it, and an empty one (`new Navigation.NavMesh()`) takes it away. `radius` is that of those who walk it (default `0.5`): by so much the hole of an obstacle is wider than the obstacle, and so far beside the ground a link may end. `step` is how high they step up (default `0.4`), and how far above or below the ground a link may end. Only in simulated code. |
| `setObstacle(entity: Simulated \| EntityHandle, obstacle: PurrNavMeshObstacleOptions): void` | Puts an obstacle on an entity: `Navigation.setObstacle(this, { size, carving: true })`, with the settings of a [`PurrNavMeshObstacle`](#purrnavmeshobstacle). One it had is replaced. It moves and turns with the entity and goes when the entity does, and a method that asks for the entity's [`PurrNavMeshObstacle`](#purrnavmeshobstacle) has it. Only in simulated code. |
| `removeObstacle(entity: Simulated \| EntityHandle): void` | Takes an entity's obstacle away, and its hole with it. Only in simulated code. |
| `setLinks(entity: Simulated \| EntityHandle, links: readonly PurrNavMeshLinkOptions[]): void` | Gives an entity its links: `Navigation.setLinks(this, [{ startPoint, endPoint }, ...])`, each with the settings of a [`PurrNavMeshLink`](#purrnavmeshlink). They replace those it was given before, so an empty list takes them away, and they leave a [`PurrNavMeshLink`](#purrnavmeshlink) it has as it is. They move and turn with the entity and go when the entity does. Only in simulated code. |
{% endversion %}

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `findPath(from: Vec3, to: Vec3, mask?: i32): Path` | Shortest path over the ground of the match and its links, from the ground nearest `from`. Only in simulated code. |
| `nearest(point: Vec3, mask?: i32): GroundPoint` | Nearest point of the ground of the match matching `mask` (default -1 = all areas). Only in simulated code. |
| `raycast(from: Vec3, to: Vec3, mask?: i32): Hit` | Casts a ray along the ground nearest `from`, toward `to`. Only in simulated code. |
{% endversion %}

{% version range="[0.58.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `setGround(entity: Simulated \| EntityHandle, navMesh: NavMesh): void` | Gives an entity the ground that's walked on it, from the next tick on: `navMesh`, in the entity's own space. It moves and turns with the entity and goes when the entity does. Agents ([`PurrNavMeshAgent`](#purrnavmeshagent)) and the queries below walk it. A new one replaces it, and an empty one (`new Navigation.NavMesh()`) takes it away. Only in simulated code. |
{% endversion %}

{% version range=">=0.58.0" %}
### Navigation.GroundPoint

`class Navigation.GroundPoint`

Result of `Navigation.nearest(point, mask?)`.

| Property | What it is |
|---|---|
| `found: boolean` | True when the match has ground that `mask` walks. |
| `point: Vec3` | Closest point on it, or the point asked about if there's none. |
{% endversion %}

### Navigation.Hit

`class Navigation.Hit`

Result of `Navigation.raycast(from, to, mask?)` and `NavMesh.raycast`.

| Property | What it is |
|---|---|
| `hit: boolean` | True when the ray left the walkable surface before reaching `to`. |
| `point: Vec3` | Where the ray hit the walkable boundary (or `to` if clear). |

### Navigation.NavMesh

`class Navigation.NavMesh`

Deterministic triangle navigation mesh (up is +Y, triangles face up).

| Property | What it is |
|---|---|
| `vertices: Vec3[]` | The points of the ground. |
| `indices: i32[]` | The triangles, as three indices into `vertices` each. |
| `areas: i32[]` | The area of each triangle, 0 to 31, or empty: then they are all area 0. |
| `costs: f32[]` | What a meter costs in each area, 1 or more, or empty: then it is 1. |
| `built: boolean` | Whether it is ready to be asked: `build()` or `fromMesh` made it so. |

| Method | What it does |
|---|---|
| `static fromMesh(mesh: Geometry.Mesh): NavMesh` | Builds a ready-to-query NavMesh from a [`Geometry.Mesh`](math.md#geometrymesh) surface. |
| `triangleCount(): i32` | Number of triangles in the mesh. |
| `build(): boolean` | Builds triangle adjacency and spatial buckets. Returns false if invalid. |
| `nearest(point: Vec3, mask?: i32): NearestPoint` | Nearest point on a walkable triangle matching `mask` (default -1 = all areas). |
| `findPath(from: Vec3, to: Vec3, mask?: i32): Path` | Shortest funneled path from `from` to `to` through walkable areas matching `mask`. |
| `raycast(from: Vec3, to: Vec3, mask?: i32): Hit` | Casts a ray along the walkable surface from `from` to `to`. |

### Navigation.NearestPoint

`class Navigation.NearestPoint`

Result of `NavMesh.nearest(point, mask?)`.

| Property | What it is |
|---|---|
| `found: boolean` | True when a walkable triangle was found. |
| `triangle: i32` | Triangle index on the NavMesh, or -1 if none. |
| `point: Vec3` | Closest point on the walkable surface. |

{% version range=">=0.59.0" %}
### Navigation.ObstacleAvoidanceType

`enum Navigation.ObstacleAvoidanceType`

How well a [`PurrNavMeshAgent`](#purrnavmeshagent) goes around the others and what's in the way, by the names of Unity's.

| Value | What it means |
|---|---|
| `NoObstacleAvoidance` | It goes around nobody, and is only kept from standing in the others. |
| `LowQualityObstacleAvoidance` | It goes around few of those near it. |
| `MedQualityObstacleAvoidance` | It goes around more of those near it. |
| `GoodQualityObstacleAvoidance` | It goes around most of those near it. |
| `HighQualityObstacleAvoidance` | It goes around the most of those near it. |
{% endversion %}

### Navigation.Path

`class Navigation.Path`

Result of `Navigation.findPath(from, to, mask?)` and `NavMesh.findPath`.

| Property | What it is |
|---|---|
| `status: PathStatus` | Whether it leads all the way. |
| `corners: Vec3[]` | The points to walk through in straight lines, both ends included. |

### Navigation.PathStatus

`enum Navigation.PathStatus`

Result status of a navigation pathfinding query.

`Complete`, `Partial`, `Invalid`

{% version range=">=0.58.0" %}
## PurrNavMeshAgent

`class PurrNavMeshAgent`

Walks its entity over the ground of the match, which [`Navigation.setGround`](#navigation) lays, to where a simulated method sends it, and around the other agents and what's in the way.

| Property | What it is |
|---|---|
| `speed: f32` | The fastest it walks, in meters per second. |
| `angularSpeed: f32` | The fastest it turns, in degrees per second. |
| `acceleration: f32` | How fast it gains and loses speed, in meters per second each second. |
| `stoppingDistance: f32` | With this much of its path left it begins to stop, so it comes to stand within it. |
| `autoBraking: boolean` | Whether it slows down as it comes to the destination. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `autoRepath: boolean` | Whether it looks for another path by itself where an obstacle is on the one it has. Off, `isPathStale` says when to. |
| `autoTraverseOffMeshLink: boolean` | Whether it crosses links by itself, at its `speed`. Off, it stops where one begins with `isOnOffMeshLink` true: simulated code moves its entity to `currentOffMeshLinkData.endPos`, and then calls `completeOffMeshLink()`. |
{% endversion %}

| Property | What it is |
|---|---|
| `baseOffset: f32` | How far above the ground the entity's own place is. |
| `radius: f32` | How near a corner of its path it comes before it turns to the next. |
| `height: f32` | How tall it is. It's put on ground up to four times as far off as this, and 8 meters at least. |
| `areaMask: i32` | The areas it walks, a bit each: `1 << 3` is area 3. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `obstacleAvoidanceType: ObstacleAvoidanceType` | How well it goes around other agents and obstacles. |
| `avoidancePriority: i32` | Who steps aside: from `0`, which the others make way for, to `99`, which makes way for them. Set beyond these, it's kept at the nearest. |
{% endversion %}

| Property | What it is |
|---|---|
| `updatePosition: boolean` | Whether it moves the entity. Off, simulated code moves it, by `nextPosition`. |
| `updateRotation: boolean` | Whether it turns the entity the way it walks. |
| `enabled: boolean` | Whether it walks. Turned off, it forgets where it was going. |
| `isStopped: boolean` | Whether it stays where it is and keeps its path. |
| `velocity: Vec3` | How fast it walks and where to. |
| `destination: Vec3` | Where it's going: the point of the ground nearest what it was given, or as near that as its path comes. Where it stands with nowhere to go. |
| `nextPosition: Vec3` | Where it moves the entity: on the ground, and `baseOffset` above it. Set, it's put on the ground nearest that and goes on from there. |
| `desiredVelocity: Vec3` | How fast it would walk, around the others, if it could gain speed at once. |
| `hasPath: boolean` | Whether it has a path to walk. |
| `pathPending: boolean` | Whether its path is still to be found. One it's asked for is found at once: this is true where an obstacle is on its path until it has another, a few ticks at most where many look for one, and of one that `spawn` gives a destination until the tick ends. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `isPathStale: boolean` | Whether obstacles have changed the ground since its path was found, so that the path is blocked or there may be a better one. |
{% endversion %}

| Property | What it is |
|---|---|
| `pathStatus: PathStatus` | Whether its path leads all the way, as near as can be walked, or nowhere. |
| `remainingDistance: f32` | How far it has to go along its path. The largest [`f32`](math.md#f32) (3.4e38) where no way leads there, or there's no ground under it. |
| `corners: Vec3[]` | What's left of its path: where it stands, then each corner up to the end. Without a path, only where it stands. |
| `isOnNavMesh: boolean` | Whether it stands on the match's ground. |
| `steeringTarget: Vec3` | The corner of its path it walks to now. |
| `pathEndPosition: Vec3` | Where its path ends. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `isOnOffMeshLink: boolean` | Whether it's on a link. |
| `currentOffMeshLinkData: OffMeshLinkData` | The link it's on: `valid` is false where it's on none. |
| `nextOffMeshLinkData: OffMeshLinkData` | The next link on its way: `valid` is false where there's none. |
{% endversion %}

| Method | What it does |
|---|---|
| `setDestination(target: Vec3): boolean` | Sends it to the point of the ground nearest `target`. False where no way leads there. Asked for the same place again, it goes on. |
| `resetPath(): void` | Takes its path away, so it stops. |
| `warp(newPosition: Vec3): boolean` | Puts it on the ground nearest `newPosition` at once, with no path. False where there's none. |
| `move(offset: Vec3): void` | Moves it by `offset` along the ground, as far as that goes. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `completeOffMeshLink(): void` | Says that it's over the link it's on: it stands at the other end and goes on from there. |
| `activateCurrentOffMeshLink(activated: boolean): void` | Lets others go into the link it's on, or not: that link's `activated`. |
{% endversion %}
{% endversion %}

{% version range=">=0.58.0" %}
## PurrNavMeshAgentOptions

`interface PurrNavMeshAgentOptions`

What `new PurrNavMeshAgent()` takes.

| Property | What it is |
|---|---|
| `speed?: f32` | The fastest it walks, in meters per second (default `3.5`). |
| `angularSpeed?: f32` | The fastest it turns, in degrees per second (default `120`). |
| `acceleration?: f32` | How fast it gains and loses speed, in meters per second each second (default `8`). |
| `stoppingDistance?: f32` | With this much of its path left it begins to stop, so it comes to stand within it (default `0`). |
| `autoBraking?: boolean` | Whether it slows down as it comes to the destination (default `true`). |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `autoRepath?: boolean` | Whether it looks for another path by itself where an obstacle is on the one it has (default `true`). |
| `autoTraverseOffMeshLink?: boolean` | Whether it crosses links by itself (default `true`). Off, it stops where one begins, and simulated code takes it over: `isOnOffMeshLink`. |
{% endversion %}

| Property | What it is |
|---|---|
| `baseOffset?: f32` | How far above the ground the entity's own place is (default `0`). |
| `radius?: f32` | How near a corner of its path it comes before it turns to the next (default `0.5`). |
| `height?: f32` | How tall it is. It's put on ground up to four times as far off as this, and 8 meters at least (default `2`). |
| `areaMask?: i32` | The areas it walks, a bit each: `1 << 3` is area 3 (default `-1`, all of them). |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `obstacleAvoidanceType?: ObstacleAvoidanceType` | How well it goes around other agents and obstacles (default `ObstacleAvoidanceType.HighQualityObstacleAvoidance`). |
| `avoidancePriority?: i32` | Who steps aside: from `0`, which the others make way for, to `99`, which makes way for them (default `50`). |
{% endversion %}

| Property | What it is |
|---|---|
| `updatePosition?: boolean` | Whether it moves the entity (default `true`). Off, simulated code moves it, by `nextPosition`. |
| `updateRotation?: boolean` | Whether it turns the entity the way it walks (default `true`). |
| `enabled?: boolean` | Whether it walks (default `true`). |
| `isStopped?: boolean` | Whether it stays where it is and keeps its path (default `false`). |
| `destination?: Vec3` | Where it goes as it's spawned, as `setDestination` sends it (default: nowhere). |
{% endversion %}

{% version range=">=0.59.0" %}
## PurrNavMeshLink

`class PurrNavMeshLink`

A way from one place on the match's ground to another: paths lead over it, and agents cross it by themselves.

| Property | What it is |
|---|---|
| `startPoint: Vec3` | Where it begins, in the entity's own space: it moves and turns with that, and isn't sized with it. |
| `endPoint: Vec3` | Where it leads, in the entity's own space. |
| `startTransform: Simulated \| EntityHandle \| null` | Another entity whose place is where it begins, instead of `startPoint`. |
| `endTransform: Simulated \| EntityHandle \| null` | Another entity whose place is where it leads, instead of `endPoint`. |
| `width: f32` | How wide it is, in meters, across the way it goes. |
| `bidirectional: boolean` | Whether it leads back too. |
| `activated: boolean` | Whether anyone may go into it. Who's on it goes on. |
| `costModifier: f32` | What a meter of it costs. Below 0, what one of its `area` does. |
| `area: i32` | Its area, 0 to 31: those whose `areaMask` has it may take it. |
| `enabled: boolean` | Whether it's there. Who's on it goes on. |
| `occupied: boolean` | Whether an agent is on it now. |
{% endversion %}

{% version range=">=0.59.0" %}
## PurrNavMeshLinkOptions

`interface PurrNavMeshLinkOptions`

What `new PurrNavMeshLink()` takes, and [`Navigation.setLinks`](#navigation) for each link.

| Property | What it is |
|---|---|
| `startPoint?: Vec3` | Where it begins, in the entity's own space (default [`Vec3.zero`](math.md#vec3): where the entity is). |
| `endPoint?: Vec3` | Where it leads, in the entity's own space (default [`Vec3.zero`](math.md#vec3)). |
| `startTransform?: Simulated \| EntityHandle \| null` | Another entity whose place is where it begins, instead of `startPoint` (default `null`). |
| `endTransform?: Simulated \| EntityHandle \| null` | Another entity whose place is where it leads, instead of `endPoint` (default `null`). |
| `width?: f32` | How wide it is, in meters, across the way it goes (default `0`: a point). |
| `bidirectional?: boolean` | Whether it leads back too (default `true`). |
| `activated?: boolean` | Whether anyone may go into it (default `true`). |
| `costModifier?: f32` | What a meter of it costs. Below 0, what one of its `area` does (default `-1`). |
| `area?: i32` | Its area, 0 to 31: those whose `areaMask` has it may take it (default `0`). |
| `enabled?: boolean` | Whether it's there (default `true`). |
{% endversion %}

{% version range=">=0.59.0" %}
## PurrNavMeshObstacle

`class PurrNavMeshObstacle`

Something in the way on the match's ground, which agents go around: a crate, or a door, with `carving` on, whose hole every path goes around.

| Property | What it is |
|---|---|
| `shape: NavMeshObstacleShape` | A box or a round one. Set, it stays as large as it was. |
| `center: Vec3` | Its middle, in the entity's own space: it moves, turns and is sized with that. |
| `size: Vec3` | How large it is, in meters: a round one is twice its `radius` wide. |
| `radius: f32` | How far a round one reaches from its middle, in meters: half the width of a box. |
| `height: f32` | How high it is, in meters. |
| `carving: boolean` | Whether it cuts a hole in the ground, which every path goes around. |
| `carveOnlyStationary: boolean` | Whether it cuts its hole once it stands still, and none while it moves. |
| `carvingMoveThreshold: f32` | It has moved once it's this far from where it stood or was cut, in meters. |
| `carvingTimeToStationary: f32` | It stands still once it hasn't moved for this many seconds. |
| `enabled: boolean` | Whether it's in the way. |
| `velocity: Vec3` | How fast it moves and where to, which the match works out from where its entity goes. |
{% endversion %}

{% version range=">=0.59.0" %}
## PurrNavMeshObstacleOptions

`interface PurrNavMeshObstacleOptions`

What `new PurrNavMeshObstacle()` takes.

| Property | What it is |
|---|---|
| `shape?: NavMeshObstacleShape` | A box or a round one. You needn't say which: with a `radius` it's round, and else a box. |
| `center?: Vec3` | Its middle, in the entity's own space (default [`Vec3.zero`](math.md#vec3)). |
| `size?: Vec3` | How large the box is, in meters (default `1` each way). |
| `radius?: f32` | How far a round one reaches from its middle, in meters (default `0.5`). |
| `height?: f32` | How high it is, in meters (default `1`). |
| `carving?: boolean` | Whether it cuts a hole in the ground, which every path goes around (default `false`: agents only go around it as they come near). |
| `carveOnlyStationary?: boolean` | Whether it cuts its hole once it stands still, and none while it moves (default `true`). |
| `carvingMoveThreshold?: f32` | It has moved once it's this far from where it stood or was cut, in meters (default `0.1`). |
| `carvingTimeToStationary?: f32` | It stands still once it hasn't moved for this many seconds (default `0.5`). |
| `enabled?: boolean` | Whether it's in the way (default `true`). |
{% endversion %}

{% version range=">=0.59.0" %}
## NavMeshObstacleShape

`enum NavMeshObstacleShape`

What a [`PurrNavMeshObstacle`](#purrnavmeshobstacle) is like, by the names of Unity's.

| Value | What it means |
|---|---|
| `Box` | A box of a `size`. |
| `Capsule` | Round, of a `radius` and a `height`. |
{% endversion %}

{% version range=">=0.59.0" %}
## OffMeshLinkData

`interface OffMeshLinkData`

A link as an agent has it: the one it's on (`agent.currentOffMeshLinkData`), or the next on its way (`agent.nextOffMeshLinkData`).

| Property | What it is |
|---|---|
| `valid: boolean` | Whether there is one. |
| `activated: boolean` | Whether anyone may go into it. |
| `startPos: Vec3` | The link's end that the agent comes from, in the world. |
| `endPos: Vec3` | The link's end that the agent goes to, in the world: put the agent `baseOffset` above it. |
| `owner: Simulated \| null` | The entity whose link it is. |
{% endversion %}

## BehaviorNode

`type BehaviorNode<T> = BehaviorTree<T> | ((agent: T) => BehaviorStatus)`

A compile-time behavior tree node: a composite/decorator or a leaf arrow (`g => g.attack()`).

## BehaviorStatus

`constant BehaviorStatus`

Result of a behavior tree leaf or tree tick.

## BehaviorTree

`class BehaviorTree<T>`

A deterministic behavior tree declared as a `static readonly` field on a [`Simulated`](match.md#simulated) class.

| Method | What it does |
|---|---|
| `static selector<T>(...children: readonly BehaviorNode<T>[]): BehaviorTree<T>` | Tries the children in order until one succeeds or is running. Fails if they all do. |
| `static sequence<T>(...children: readonly BehaviorNode<T>[]): BehaviorTree<T>` | Runs the children in order until one fails or is running. Succeeds if they all do. |
| `static inverter<T>(child: BehaviorNode<T>): BehaviorTree<T>` | Turns the child's success into failure, and its failure into success. |
| `static succeeder<T>(child: BehaviorNode<T>): BehaviorTree<T>` | Succeeds whether the child succeeds or fails. |
| `static repeat<T>(times: i32, child: BehaviorNode<T>): BehaviorTree<T>` | Runs the child this many times, at most once a tick, and fails the first time the child does. 0 repeats forever. |
| `static cooldown<T>(ticks: i32, child: BehaviorNode<T>): BehaviorTree<T>` | Runs the child. Once it finishes, fails without running it again for this many ticks. |
| `static wait<T>(ticks: i32): BehaviorTree<T>` | Is running for this many ticks, then succeeds. |
| `static leaf<T>(fn: (agent: T) => BehaviorStatus): BehaviorTree<T>` | A step of the tree, like `g => g.patrol()`. |
| `run(agent: T): BehaviorStatus` | Runs the tree for this tick, from where the entity is in it. Only in simulated code. |
| `reset(agent: T): void` | Starts the tree from the top for this entity, for example to interrupt a running step. Only in simulated code. |

{% version range="<0.52.0" %}
## StateMachine

`class StateMachine<T, S>`

A state machine over an enum field of a [`Simulated`](match.md#simulated) class, declared as a `static readonly` field:

```ts
static readonly machine = StateMachine.of<Guard, Mode>(g => g.mode)
    .state(Mode.Patrol, { simulate: g => g.patrol() })
    .state(Mode.Chase, { enter: g => g.shout(), simulate: g => g.chase(), exit: g => g.calm() });
```

Set the field to change state: the change is entered at the next `run` (the old state's exit, the new one's enter, then its simulate).
{% endversion %}
