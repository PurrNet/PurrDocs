---
description: Write AI as a behavior tree whose steps are your own methods.
---

# Behavior trees

A behavior tree decides what an AI does each *tick*, a fixed step of the match's time. It tries steps in order of priority: this first, otherwise that. Use it for guards, enemies and companions.

This guard has three priorities:

1. If it is stunned, it waits out the stun.
2. Otherwise, if it sees a player, it chases.
3. Otherwise it patrols, at most once every 10 ticks.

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
{% tab title="Unreal" %}
{% code title="Guard.h" %}
```cpp
UCLASS()
class AGuard : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() float StunTimer = 0;
	UPROPERTY() bool bSeesPlayer = false;
	UPROPERTY() int32 AlertLevel = 0;

	SIMULATE() void Think() { Brain.Run(this); }

	EBehaviorStatus HandleStunned()
	{
		if (StunTimer <= 0) return EBehaviorStatus::Failure;
		StunTimer -= Match::DeltaTime();
		return EBehaviorStatus::Success;
	}

	EBehaviorStatus See() { return bSeesPlayer ? EBehaviorStatus::Success : EBehaviorStatus::Failure; }

	EBehaviorStatus Chase()
	{
		AlertLevel++;
		return EBehaviorStatus::Success;
	}

	EBehaviorStatus Patrol()
	{
		// walk along the waypoints...
		return EBehaviorStatus::Success;
	}

	static inline const TBehaviorTree<AGuard> Brain = TBehaviorTree<AGuard>::Selector(
		&AGuard::HandleStunned,
		TBehaviorTree<AGuard>::Sequence(&AGuard::See, &AGuard::Chase),
		TBehaviorTree<AGuard>::Cooldown(10, &AGuard::Patrol));
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

* You declare the tree once, as a static field of the class.
* You run it for each entity, once a tick.
* The steps are your own methods. They can read and write the entity's fields, find other entities and cast rays, like any simulated code (code that is part of the match).

## Write a step

A step returns one of three answers:

* **success**: done, and it worked.
* **failure**: done, and it didn't work.
* **running**: not done yet. Ask again next tick.

A *selector* tries its steps until one succeeds or is running. A *sequence* runs its steps until one fails or is running.

## Choose between finishing and interrupting

{% hint style="warning" %}
Selectors and sequences remember a running step. On the next tick, they **go straight back to that step**, without asking the steps before it again.
{% endhint %}

* **To finish an action once it has started**, such as a wind-up or a long attack, return running until it is done.
* **To let a higher priority interrupt**, return success from the steps that run every tick. The tree then starts from the top on the next tick. Moving one tick along a patrol counts as a success, so a chase can interrupt it.

To cancel a running step at once, for example when the guard is stunned in the middle of a wind-up, reset the entity's place in the tree:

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
{% tab title="Unreal" %}
```cpp
Brain.Reset(this);
```

Give it another guard to start that one over.
{% endtab %}
{% endtabs %}

## All the nodes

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

The nodes are static methods of `BehaviorTree<T>`. `Repeat`, `Cooldown` and `Wait` take whole numbers written as constants.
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

A step answers `BehaviorTree.Status.SUCCESS`, `FAILURE` or `RUNNING`. `BehaviorStatus.SUCCESS` and so on are the same values. `repeat`, `cooldown` and `wait` take whole numbers written as constants.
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

Declare the tree as a `static readonly` field of the class. `repeat`, `cooldown` and `wait` take whole numbers written as constants.
{% endtab %}
{% tab title="Unreal" %}
| Node | What it does |
|---|---|
| `Selector(Children...)` | Tries the children in order until one succeeds or is running |
| `Sequence(Children...)` | Runs the children in order until one fails or is running |
| `Inverter(Child)` | Turns success into failure, and failure into success |
| `Succeeder(Child)` | Succeeds whatever the child answered. Running stays running |
| `Repeat(Count, Child)` | Runs the child `Count` times, at most once a tick (`0` repeats forever). Fails at its first failure |
| `Cooldown(Ticks, Child)` | Runs the child. Once it has finished, fails without running it for `Ticks` ticks |
| `Wait(Ticks)` | Is running for `Ticks` ticks, then succeeds |
| `&AGuard::Method` | A step: a method of the class with no parameters that returns `EBehaviorStatus` |

* They are static methods of `TBehaviorTree<AGuard>`.
* Declare the tree as a `static inline const` of the class, below the methods it names.
* `Repeat`, `Cooldown` and `Wait` take whole numbers written as constants.
* Unreal's own Behavior Tree asset runs on this machine only. It isn't part of the match.
{% endtab %}
{% endtabs %}

## Details

Each entity has its own place in the tree: the running step, its waits and its cooldowns. That place is part of the match. It is rolled back and replayed with it, and checked every tick.

## Next

* [State machines](state-machines.md): one set of methods for each state, for simpler objects.
* [Navigation](navigation.md): find a path for the patrol and the chase.
* [Random numbers](../simulated-code/random.md): random choices that are the same on every machine.
