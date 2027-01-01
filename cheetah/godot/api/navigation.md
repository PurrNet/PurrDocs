---
description: "API reference of Cheetah for Godot. Paths, agents and behavior trees that are part of the match."
---

# Navigation and AI

To learn how to use this, read [Navigation](../../world/navigation.md), [Behavior trees](../../world/behavior-trees.md) or [State machines](../../world/state-machines.md).

## Navigation

`class Navigation extends RefCounted`

Finds paths, nearest points and what stops a straight walk with the same result on every machine: over the `NavigationRegion3D`s baked in the match's scenes and the ground code gives a node (`set_ground`), by `find_path`, or over one navigation mesh simulated code makes (`NavMesh`).

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static set_ground(node: Node3D, mesh: NavMesh, radius: float = 0.5) -> void` | Gives `node` ground that simulated code made, which [`PurrNavigationAgent3D`](#purrnavigationagent3d)s and `find_path` walk as they do a baked `NavigationRegion3D`, from the next tick on: `Navigation.set_ground(self, Navigation.NavMesh.from_mesh(floor))`. It moves and turns with the node, and goes with it. A mesh with no triangles takes away what the node had. `radius`: how wide those are who walk it, from their middle, by which the hole that a `NavigationObstacle3D` cuts is wider than it. |
| `static set_obstacle(node: Node3D, shape: Obstacle) -> void` | Puts an obstacle on `node`, as a `NavigationObstacle3D` under it would be, or changes the one it was given. It moves with the node and goes with it. |
| `static remove_obstacle(node: Node3D) -> void` | Takes away the obstacle that `set_obstacle` gave `node`: the ground under it is walked again. |
| `static set_links(node: Node3D, links: Array[Link]) -> void` | Gives `node` the ways `links` from one place on the ground to another: jumps, ladders, teleporters. Paths and [`PurrNavigationAgent3D`](#purrnavigationagent3d)s go over them as over a `NavigationLink3D` in the scene. They're in place of those it was given before, move with the node and go with it. An empty list takes them away. |
{% endversion %}

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `static find_path(from: Vector3, to: Vector3, corners: Array[Vector3], mask: int = -1) -> PathStatus` | The path from `from` to `to` over the `NavigationRegion3D`s baked in the match's scenes, the `NavigationLink3D`s between them and the ground `set_ground` gave its nodes, written into `corners`: both ends are in it, each at the nearest walkable point. `PathStatus.PARTIAL` leads as near as can be walked. `mask`: the navigation layers it may walk (`1 << 1` is layer 2), -1 for all. |
| `static raycast(from: Vector3, to: Vector3, mask: int = -1) -> Hit` | Whether something stops a straight walk along the ground from `from` to `to`, and where: the edge of what's walkable, or `to` where nothing does. |
| `static nearest(point: Vector3, mask: int = -1) -> NearestPoint` | The walkable point nearest `point`. `NearestPoint.found` is false where the match has no baked ground to walk. |
{% endversion %}

{% version range="[0.58.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `static set_ground(node: Node3D, mesh: NavMesh) -> void` | Gives `node` ground that simulated code made, which [`PurrNavigationAgent3D`](#purrnavigationagent3d)s and `find_path` walk as they do a baked `NavigationRegion3D`, from the next tick on: `Navigation.set_ground(self, Navigation.NavMesh.from_mesh(floor))`. It moves and turns with the node, and goes with it. A mesh with no triangles takes away what the node had. |
{% endversion %}

### Navigation.Hit

`class Navigation.Hit extends RefCounted`

Result of `NavMesh.raycast`.

| Property | What it is |
|---|---|
| `hit: bool = false` | True when the ray left the walkable surface before reaching the target. |
| `point: Vector3 = Vector3.ZERO` | Where the ray hit the walkable boundary (or the target if clear). |

{% version range=">=0.59.0" %}
### Navigation.Link

`class Navigation.Link extends RefCounted`

One of the links that `set_links` gives a node, with the members of a `NavigationLink3D` and its defaults:

```gdscript
var jump := Navigation.Link.new()
jump.start_position = Vector3(0, 0, 1)
jump.end_position = Vector3(0, 0, -4)
Navigation.set_links(self, [jump])
```

| Property | What it is |
|---|---|
| `enabled: bool = true` | Whether paths may lead over it. |
| `bidirectional: bool = true` | Whether it's gone over from its end to its start too. |
| `navigation_layers: int = 1` | Who may go over it: agents that have one of these navigation layers. |
| `start_position: Vector3 = Vector3.ZERO` | Where it begins, from the node's own place, which it turns with. It joins the nearest ground within the project's Default Link Connection Radius. |
| `end_position: Vector3 = Vector3.ZERO` | Where it leads, from the node's own place. |
| `enter_cost: float = 0.0` | What going into it costs a path, in meters of walking. |
| `travel_cost: float = 1.0` | What each meter of it costs, against 1 for one of plain ground. |
{% endversion %}

### Navigation.NavMesh

`class Navigation.NavMesh extends RefCounted`

A navigation mesh of triangles. Up is +Y and triangles face up.

| Property | What it is |
|---|---|
| `vertices: Array[Vector3] = []` | The points of the ground. |
| `indices: Array[int] = []` | The triangles, as three indices into `vertices` each. |
| `areas: Array[int] = []` | Each triangle's area, from 0 to 31. Empty means they are all 0. |
| `costs: Array[float] = []` | What a meter costs in each area, 1 or more. Paths avoid areas that cost more. Empty means they all cost 1. |
| `built: bool = false` | Whether `build` has run, so paths can be found. |

| Method | What it does |
|---|---|
| `static from_mesh(mesh: Geometry.MeshData) -> NavMesh` | Builds a NavMesh from a [`Geometry.MeshData`](math.md#geometrymeshdata) surface. |
| `triangle_count() -> int` | Number of triangles in the mesh. |
| `build() -> bool` | Prepares the mesh for queries. Returns false if its triangles are invalid. |
| `nearest(point: Vector3, mask: int = -1) -> NearestPoint` | Nearest point on a walkable triangle matching `mask` (-1 matches every area). |
| `find_path(from: Vector3, to: Vector3, corners: Array[Vector3], mask: int = -1) -> PathStatus` | Finds the shortest path from `from` to `to` and writes it into `corners`. |
| `raycast(from: Vector3, to: Vector3, mask: int = -1) -> Hit` | Casts a ray along the walkable surface from `from` to `to`. |

### Navigation.NearestPoint

`class Navigation.NearestPoint extends RefCounted`

Result of `NavMesh.nearest`.

| Property | What it is |
|---|---|
| `found: bool = false` | True when a walkable triangle was found. |
| `triangle: int = -1` | Triangle index on the NavMesh, or -1 if none. [`Navigation.nearest`](#navigation) finds a point over every region, and has none. |
| `point: Vector3 = Vector3.ZERO` | Closest point on the walkable surface. |

{% version range=">=0.59.0" %}
### Navigation.Obstacle

`class Navigation.Obstacle extends RefCounted`

What `set_obstacle` gives a node, with the members of a `NavigationObstacle3D` and its defaults:

```gdscript
var shape := Navigation.Obstacle.new()
shape.radius = 1.0
shape.affect_navigation_mesh = true
Navigation.set_obstacle(self, shape)
```

| Property | What it is |
|---|---|
| `radius: float = 0.0` | How wide it is, from its middle. 0 for none. |
| `height: float = 1.0` | How tall it is, from where it stands up. Agents above or below it don't go around it. |
| `vertices: Array[Vector3] = []` | The corners of an outline around the node's place, three or more, which turns with it. The order they go round in says whether agents are kept out of it or in, as a NavigationObstacle3D's: turn it round for the other. |
| `velocity: Vector3 = Vector3.ZERO` | How fast it goes, for the agents that go around it. At 0 the match goes by how its node moves. |
| `avoidance_enabled: bool = true` | Whether agents go around it. |
| `avoidance_layers: int = 1` | The avoidance layers it's on: agents whose avoidance mask has one of them go around it. |
| `use_3d_avoidance: bool = false` | Whether it's gone around by the agents that avoid in 3D, and by no other. Only its radius counts for them. |
| `affect_navigation_mesh: bool = false` | Whether it cuts a hole in the ground, which every path goes round, as long as it's there. |
| `carve_navigation_mesh: bool = false` | Whether that hole is as large as the obstacle, and not wider by the radius of those who walk the ground. |
{% endversion %}

### Navigation.PathStatus

`enum Navigation.PathStatus`

How far a path goes.

| Value | What it means |
|---|---|
| `COMPLETE` | All the way to the end. |
| `PARTIAL` | To the nearest point that can be walked to, as the end can't be. |
| `INVALID` | Nowhere: there is no ground to walk on. |

{% version range=">=0.58.0" %}
## PurrNavigationAgent3D

`class PurrNavigationAgent3D extends Node`

Tells a node of the match the way over the scene's `NavigationRegion3D`s, the same on every machine, as Godot's `NavigationAgent3D` does: it gives the next point to go to, and the node's own code moves it there.

Add it as a child of a simulated node and read it with `@onready var agent: PurrNavigationAgent3D = $PurrNavigationAgent3D`, or take an `agent: PurrNavigationAgent3D` parameter in a static function. Simulated code sets its `target_position` and asks it for `get_next_path_position`:

```gdscript
#@simulate
func _chase(_delta: float) -> void:
    agent.target_position = target.position
    if agent.is_navigation_finished():
        return
    velocity = position.direction_to(agent.get_next_path_position()) * speed
    move_and_slide()
```

With `avoidance_enabled` ticked, agents go around each other and around `NavigationObstacle3D`s: set the `velocity` it wants every tick, and move the node by the one `velocity_computed` hands back, which hits none.

```gdscript
#@simulate
func _walk(_delta: float) -> void:
    agent.velocity = position.direction_to(agent.get_next_path_position()) * speed

#@on(agent.velocity_computed)
func _on_velocity_computed(safe_velocity: Vector3) -> void:
    velocity = safe_velocity
    move_and_slide()
```

This machine's own code (`_process`, a view) reads what the match shows this frame. What it would change stays as the match has it, with an error that says so.

| Property | What it is |
|---|---|
| `path_desired_distance = 1.0` | How near it comes to a corner of its path before it goes for the next. |
| `target_desired_distance = 1.0` | How near it comes to its target to have reached it. |
| `path_height_offset = 0.0` | How much lower than its path the node goes: `get_next_path_position` is that far under it. |
| `path_max_distance = 5.0` | This far off its path it looks for another. |
| `navigation_layers = 1` | The navigation layers it walks: those of the `NavigationRegion3D`s. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `avoidance_enabled = false` | Whether it goes around other agents and `NavigationObstacle3D`s, and other agents around it. Off, `velocity_computed` has the velocity as it was wanted. |
| `height = 1.0` | How tall it is: an agent above or below another doesn't go around it. |
| `radius = 0.5` | How wide it is, from its middle: agents keep theirs clear of each other's. It's no wider for the NavigationMesh, which is baked for one size. |
| `neighbor_distance = 50.0` | How far off it sees others. |
| `max_neighbors = 10` | How many others it goes around at once, the nearest of them. |
| `time_horizon_agents = 1.0` | How far ahead in time it looks at how others go. Longer, it turns earlier, and has fewer ways left in a crowd. |
| `time_horizon_obstacles = 0.0` | How far ahead in time it looks at where `NavigationObstacle3D`s are and go. At 0 it goes around one only as it comes to it. |
| `max_speed = 10.0` | The fastest it goes to get around others. |
| `use_3d_avoidance = false` | Whether it goes around others in all three directions, as what flies does. Agents that do and those that don't take no notice of each other, and neither do obstacles whose setting is another. |
| `keep_y_velocity = true` | Whether `velocity_computed` goes up and down as `velocity` does, without `use_3d_avoidance`. Off, it stays level. |
| `avoidance_layers = 1` | The avoidance layers it's on: those whose `avoidance_mask` has one of them go around it. |
| `avoidance_mask = 1` | The avoidance layers of the agents and the obstacles it goes around. |
| `avoidance_priority = 1.0` | How much it matters, from 0 to 1: it goes around those that matter as much or more, and not around those that matter less. |
| `velocity: Vector3` | The velocity it wants, until it's set again. Simulated code sets it, and moves the node in what `velocity_computed` runs. |
{% endversion %}

| Property | What it is |
|---|---|
| `target_position: Vector3` | Where it's going. Simulated code sets it, and the path there is found as it's next asked. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `set_target_position(position: Vector3) -> void` | Sets `target_position`, in simulated code. |
| `set_velocity(value: Vector3) -> void` | Sets `velocity`, in simulated code. |
| `set_velocity_forced(velocity: Vector3) -> void` | Tells the others how it goes already, which they go around in this tick: after a teleport, or where other code moves the node. For simulated code. |
| `get_avoidance_layer_value(layer_number: int) -> bool` | Whether it's on an avoidance layer, from 1 to 32. |
| `set_avoidance_layer_value(layer_number: int, value: bool) -> void` | Puts it on an avoidance layer, from 1 to 32, or takes it off. |
| `get_avoidance_mask_value(mask_number: int) -> bool` | Whether it goes around the agents on an avoidance layer, from 1 to 32. |
| `set_avoidance_mask_value(mask_number: int, value: bool) -> void` | Has it go around the agents on an avoidance layer, from 1 to 32, or not. |
{% endversion %}

| Method | What it does |
|---|---|
| `get_navigation_layer_value(layer_number: int) -> bool` | Whether it walks a navigation layer, from 1 to 32. |
| `set_navigation_layer_value(layer_number: int, value: bool) -> void` | Has it walk a navigation layer, from 1 to 32, or not. |
| `get_next_path_position() -> Vector3` | The place to go to next: the corner of its path it's on its way to. Where the node is, with nowhere to go. |
| `is_navigation_finished() -> bool` | Whether it's done: at its target, at the end of its path, or with nowhere to go. |
| `is_target_reachable() -> bool` | Whether its path comes as near to its target as `target_desired_distance`. |
| `is_target_reached() -> bool` | Whether it came to its target since that was set. |
| `distance_to_target() -> float` | How far its target is from the node, straight. |
| `get_final_position() -> Vector3` | Where its path ends. |
| `get_current_navigation_path() -> PackedVector3Array` | Every corner of its path, those it passed too. |
| `get_current_navigation_path_index() -> int` | Which corner of its path it's on its way to. |

| Signal | When it happens |
|---|---|
| `path_changed()` | Its path changed: it was given somewhere to go, or strayed from the way there. |

{% version range=">=0.59.0" %}
| Signal | When it happens |
|---|---|
| `waypoint_reached(details: Dictionary)` | It came near enough to a corner of its path to go for the next. `details` has where that is, as [`position`](attributes.md#position), and its `type`: `NavigationPathQueryResult3D.PATH_SEGMENT_TYPE_LINK` where a link begins. Then it has what `link_reached`'s has too. |
| `link_reached(details: Dictionary)` | It came to where a `NavigationLink3D` begins, and its path goes on at the other end. Code that does nothing here has the node walk straight there. `details` has the link's own ends in the world, as `link_entry_position` and `link_exit_position`, and the link as `owner`. A jump over it, which begins in the next tick:<br>`#@on(agent.link_reached)`<br>`func _leap(details: Dictionary) -> void:`<br>`velocity = (details.link_exit_position - position) / 0.8 - get_gravity() * 0.4`<br>`leaping = true` |
{% endversion %}

| Signal | When it happens |
|---|---|
| `target_reached()` | It came as near to its target as `target_desired_distance`. |
| `navigation_finished()` | It came to the target, or as near as can be walked. |

{% version range=">=0.59.0" %}
| Signal | When it happens |
|---|---|
| `velocity_computed(safe_velocity: Vector3)` | How to go this tick to hit no other agent and no obstacle, once simulated code has set `velocity`. What the match runs for it (`#@on(agent.velocity_computed)`) moves the node, in the same tick. This machine's own code hears it each frame. |
{% endversion %}

{% version range="<0.59.0" %}
| Signal | When it happens |
|---|---|
| `waypoint_reached(position: Vector3)` | It came near enough to a corner of its path to go for the next. |
{% endversion %}
{% endversion %}

## BehaviorStatus

`class BehaviorStatus extends Object`

Convenience alias for [`BehaviorTree.Status`](#behaviortreestatus) constants in simulated code.

| Constant | What it means |
|---|---|
| `RUNNING = BehaviorTree.Status.RUNNING` | Not done yet. The tree comes straight back to this step on the next tick. |
| `SUCCESS = BehaviorTree.Status.SUCCESS` | It worked. |
| `FAILURE = BehaviorTree.Status.FAILURE` | It didn't work, or doesn't apply now. |

## BehaviorTree

`class BehaviorTree extends RefCounted`

Behavior trees for AI in simulated code.

```gdscript
static var tree: BehaviorTree = BehaviorTree.selector([
    BehaviorTree.sequence([func(g): return g.see(), func(g): return g.attack()]),
    func(g): return g.patrol(),
])
func _step(_delta: float) -> void:
    tree.run(self)
```

A leaf that returns [`BehaviorStatus.RUNNING`](#behaviorstatus) resumes on the next tick, without checking earlier siblings again. To check priorities every tick, return [`BehaviorStatus.SUCCESS`](#behaviorstatus) from movement leaves or call `tree.reset(self)`.

| Method | What it does |
|---|---|
| `static selector(children: Array) -> BehaviorTree` | Tries the children in order until one succeeds or is running. Fails if they all do. It goes straight back to a running child on the next tick. Return `SUCCESS` from a step that something earlier in the list may interrupt. |
| `static sequence(children: Array) -> BehaviorTree` | Runs the children in order until one fails or is running. Succeeds if they all do. |
| `static inverter(child) -> BehaviorTree` | Turns the child's success into failure, and its failure into success. |
| `static succeeder(child) -> BehaviorTree` | Succeeds whether the child succeeds or fails. |
| `static repeat(times: int, child) -> BehaviorTree` | Runs the child this many times, at most once a tick, and fails the first time the child does. 0 repeats forever. |
| `static cooldown(ticks: int, child) -> BehaviorTree` | Runs the child. Once it finishes, fails without running it again for this many ticks. |
| `static wait(ticks: int) -> BehaviorTree` | Is running for this many ticks, then succeeds. |
| `static leaf(fn: Callable) -> BehaviorTree` | A step that is a function. The other methods also take a function as it is. |
| `run(agent: Object = null) -> Status` | Runs the tree for this tick, from where the agent is in it. Simulated code only. |
| `reset(agent: Object = null) -> void` | Starts the tree from the top for this agent, for example to interrupt a running step. Simulated code only. |

### BehaviorTree.Status

`enum BehaviorTree.Status`

What a step of a tree returns.

| Value | What it means |
|---|---|
| `RUNNING` | Not done yet. The tree comes straight back to this step on the next tick. |
| `SUCCESS` | It worked. |
| `FAILURE` | It didn't work, or doesn't apply now. |

{% version range="<0.52.0" %}
## StateMachine

`class StateMachine extends RefCounted`

A state machine over an enum field of a simulated node, in simulated code.

```gdscript
enum Mode { PATROL, CHASE }
var mode: Mode = Mode.PATROL
static var machine: StateMachine = (StateMachine.of(func(g): return g.mode)
    .state(Mode.PATROL, null, func(g): g.patrol())
    .state(Mode.CHASE, func(g): g.shout(), func(g): g.chase(), func(g): g.calm()))
func _step(_delta: float) -> void:
    machine.run(self)
```

Each state's enter, simulate and exit, in that order, `null` for one it hasn't. Set the field to change state: the change is entered at the next `run` (the old state's exit, the new one's enter, then its simulate).
{% endversion %}
