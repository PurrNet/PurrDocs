---
description: Write AI as a behavior tree whose steps are your own methods, with each entity's place in the tree kept in the match.
---

# Behavior trees

A behavior tree decides what an AI does each tick: try this, otherwise that, in this order. It is a tidy way to write
guards, enemies and companions whose priorities change from moment to moment.

You declare the tree once, as a static field of the class, and run it for each entity in a tick. The steps (the
tree's leaves) are your own methods, with the entity's fields at hand. Each entity's place in the tree, meaning the
step still running and its waits and cooldowns, is part of the match: it is rolled back and replayed with it, and
checked every tick like the rest of the match.

Here is a guard. If it is stunned, it waits out the stun. Otherwise, if it sees a player, it chases. Otherwise it
patrols, at most once every 10 ticks:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Guard : SimulatedIdentity
{
    public float stunTimer;
    public bool seesPlayer;
    public int alertLevel;

    static readonly BehaviorTree<Guard> Brain = BehaviorTree<Guard>.Selector(
        g => g.HandleStunned(),
        BehaviorTree<Guard>.Sequence(g => g.See(), g => g.Chase()),
        BehaviorTree<Guard>.Cooldown(10, g => g.Patrol())
    );

    [Simulate]
    void Think()
    {
        Brain.Run(this);
    }

    BehaviorStatus HandleStunned()
    {
        if (stunTimer <= 0f) return BehaviorStatus.Failure;
        stunTimer -= Match.deltaTime;
        return BehaviorStatus.Success;
    }

    BehaviorStatus See() => seesPlayer ? BehaviorStatus.Success : BehaviorStatus.Failure;

    BehaviorStatus Chase()
    {
        alertLevel++;
        return BehaviorStatus.Success;
    }

    BehaviorStatus Patrol()
    {
        // walk along the waypoints...
        return BehaviorStatus.Success;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="guard.gd" %}
```gdscript
class_name Guard
extends SimulatedIdentity

var stun_timer := 0.0
var sees_player := false
var alert_level := 0

static var brain: BehaviorTree = BehaviorTree.selector([
	func(g): return g.handle_stunned(),
	BehaviorTree.sequence([func(g): return g.see(), func(g): return g.chase()]),
	BehaviorTree.cooldown(10, func(g): return g.patrol()),
])


func _ready() -> void:
	Simulated.on(tick, _think)


func _think(_delta: float) -> void:
	brain.run(self)


func handle_stunned() -> BehaviorTree.Status:
	if stun_timer <= 0.0:
		return BehaviorTree.Status.FAILURE
	stun_timer -= Match.delta_time
	return BehaviorTree.Status.SUCCESS


func see() -> BehaviorTree.Status:
	return BehaviorTree.Status.SUCCESS if sees_player else BehaviorTree.Status.FAILURE


func chase() -> BehaviorTree.Status:
	alert_level += 1
	return BehaviorTree.Status.SUCCESS


func patrol() -> BehaviorTree.Status:
	# walk along the waypoints...
	return BehaviorTree.Status.SUCCESS
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Guard.cs" %}
```csharp
public partial class Guard : SimulatedIdentity
{
    public float StunTimer;
    public bool SeesPlayer;
    public int AlertLevel;

    static readonly BehaviorTree<Guard> Brain = BehaviorTree<Guard>.Selector(
        g => g.HandleStunned(),
        BehaviorTree<Guard>.Sequence(g => g.See(), g => g.Chase()),
        BehaviorTree<Guard>.Cooldown(10, g => g.Patrol())
    );

    [Simulate]
    void Think()
    {
        Brain.Run(this);
    }

    BehaviorStatus HandleStunned()
    {
        if (StunTimer <= 0f) return BehaviorStatus.Failure;
        StunTimer -= Match.DeltaTime;
        return BehaviorStatus.Success;
    }

    BehaviorStatus See() => SeesPlayer ? BehaviorStatus.Success : BehaviorStatus.Failure;

    BehaviorStatus Chase()
    {
        AlertLevel++;
        return BehaviorStatus.Success;
    }

    BehaviorStatus Patrol()
    {
        // walk along the waypoints...
        return BehaviorStatus.Success;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { BehaviorStatus, BehaviorTree, Match, Simulated, simulate, type i32 } from "@purrnet/cheetah";

export class Guard extends Simulated {
    stunTimer = 0;
    seesPlayer = false;
    alertLevel: i32 = 0;

    static readonly brain: BehaviorTree<Guard> = BehaviorTree.selector<Guard>(
        g => g.handleStunned(),
        BehaviorTree.sequence<Guard>(g => g.see(), g => g.chase()),
        BehaviorTree.cooldown<Guard>(10, g => g.patrol()),
    );

    @simulate think() {
        Guard.brain.run(this);
    }

    handleStunned(): BehaviorStatus {
        if (this.stunTimer <= 0) return BehaviorStatus.Failure;
        this.stunTimer -= Match.deltaTime;
        return BehaviorStatus.Success;
    }

    see(): BehaviorStatus {
        return this.seesPlayer ? BehaviorStatus.Success : BehaviorStatus.Failure;
    }

    chase(): BehaviorStatus {
        this.alertLevel += 1;
        return BehaviorStatus.Success;
    }

    patrol(): BehaviorStatus {
        // walk along the waypoints...
        return BehaviorStatus.Success;
    }
}
```
{% endtab %}
{% endtabs %}

A step returns one of three answers:

- **success**: done, and it worked;
- **failure**: done, and it didn't;
- **running**: not done yet, ask again next tick.

A step can read and write the entity's fields, find other entities and cast rays, like any simulated code.

## The nodes

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Node | What it does |
|---|---|
| `Selector(children...)` | Tries the children in order until one succeeds or is running |
| `Sequence(children...)` | Runs the children in order until one fails or is running |
| `Inverter(child)` | Turns the child's success into failure, and failure into success |
| `Succeeder(child)` | Succeeds whatever the child answered (running stays running) |
| `Repeat(count, child)` | Runs the child `count` times, at most once a tick (`0` means for ever), and fails at its first failure |
| `Cooldown(ticks, child)` | Runs the child; once it has finished, fails without running it for `ticks` ticks |
| `Wait(ticks)` | Is running for `ticks` ticks, then succeeds |
| `g => g.Method()` | A step: an instance method with no parameters that returns `BehaviorStatus` |
| `BehaviorTree<T>.Leaf(Method)` | A step that is a static method: `static BehaviorStatus Method(T agent)` |

The nodes are static methods of `BehaviorTree<T>`. `Repeat`, `Cooldown` and `Wait` take whole numbers written as
constants.
{% endtab %}
{% tab title="Godot" %}
| Node | What it does |
|---|---|
| `BehaviorTree.selector([children])` | Tries the children in order until one succeeds or is running |
| `BehaviorTree.sequence([children])` | Runs the children in order until one fails or is running |
| `BehaviorTree.inverter(child)` | Turns the child's success into failure, and failure into success |
| `BehaviorTree.succeeder(child)` | Succeeds whatever the child answered (running stays running) |
| `BehaviorTree.repeat(count, child)` | Runs the child `count` times, at most once a tick (`0` means for ever), and fails at its first failure |
| `BehaviorTree.cooldown(ticks, child)` | Runs the child; once it has finished, fails without running it for `ticks` ticks |
| `BehaviorTree.wait(ticks)` | Is running for `ticks` ticks, then succeeds |
| `func(g): return g.method()` | A step: a function of the script with no parameters that returns `BehaviorTree.Status` |
| `BehaviorTree.leaf(fn)` | A step that is a static function taking the agent |

A step answers `BehaviorTree.Status.SUCCESS`, `FAILURE` or `RUNNING` (`BehaviorStatus.SUCCESS` and so on are the same
values). `repeat`, `cooldown` and `wait` take whole numbers written as constants.
{% endtab %}
{% tab title="Three.js" %}
| Node | What it does |
|---|---|
| `BehaviorTree.selector<T>(...children)` | Tries the children in order until one succeeds or is running |
| `BehaviorTree.sequence<T>(...children)` | Runs the children in order until one fails or is running |
| `BehaviorTree.inverter<T>(child)` | Turns the child's success into failure, and failure into success |
| `BehaviorTree.succeeder<T>(child)` | Succeeds whatever the child answered (running stays running) |
| `BehaviorTree.repeat<T>(count, child)` | Runs the child `count` times, at most once a tick (`0` means for ever), and fails at its first failure |
| `BehaviorTree.cooldown<T>(ticks, child)` | Runs the child; once it has finished, fails without running it for `ticks` ticks |
| `BehaviorTree.wait<T>(ticks)` | Is running for `ticks` ticks, then succeeds |
| `g => g.method()` | A step: a method with no parameters that returns `BehaviorStatus` |
| `BehaviorTree.leaf<T>(fn)` | A step that is a static function: `(agent: T) => BehaviorStatus` |

Declare the tree as a `static readonly` field of the class. `repeat`, `cooldown` and `wait` take whole numbers written
as constants.
{% endtab %}
{% endtabs %}

## Running steps pick up where they left off

{% hint style="warning" %}
Selectors and sequences remember a running step. When a step answers running, its selector and sequence **go straight
back to that step on the next tick**, without asking the steps before it again.
{% endhint %}

That is exactly what a wind-up, or an attack that lasts several ticks, needs: once it has started, it finishes.

A priority list is different. Being stunned must interrupt a chase, and a chase must interrupt a patrol, on any tick. For
that, return success from the steps that run every tick (moving one tick along the patrol counts as a success), so the
tree starts from the top again on the next tick.

To cancel a running step at once, for example when the guard gets stunned in the middle of a wind-up, reset the
entity's place in the tree:

{% tabs %}
{% tab title="Unity" %}
```csharp
Brain.Reset(this);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
brain.reset(self)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
Brain.Reset(this);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
Guard.brain.reset(this);
```
{% endtab %}
{% endtabs %}

## Next

- [Navigation](navigation.md): find a path for the patrol and the chase.
- [Random numbers](../simulated-code/random.md): random choices that every machine makes alike.
