---
description: Give an AI a list of actions by priority, and let it pick one every tick.
---

# Behavior trees

A behavior tree picks what an AI does each tick, by priority. Use it for guards, enemies and companions.

This guard tries three things, in this order:

1. If it is stunned, it waits.
2. If it sees a player, it chases.
3. Otherwise it patrols, at most once every 10 ticks.

## Declare the tree and run it

Declare the tree once, as a static field. Run it every tick for each guard. The steps are your own methods:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Guard : SimulatedIdentity
{
    public float stunTimer;
    public bool seesPlayer;
    public int alertLevel;

    static readonly BehaviorTree<Guard> Brain =
        BehaviorTree<Guard>.Selector(
            g => g.WaitOutStun(),
            BehaviorTree<Guard>.Sequence(g => g.See(), g => g.Chase()),
            BehaviorTree<Guard>.Cooldown(10, g => g.Patrol()));

    [Simulate]
    void Think() => Brain.Run(this);

    BehaviorStatus WaitOutStun()
    {
        if (stunTimer <= 0) return BehaviorStatus.Failure;
        stunTimer -= Match.deltaTime;
        return BehaviorStatus.Success;
    }

    BehaviorStatus See() =>
        seesPlayer ? BehaviorStatus.Success : BehaviorStatus.Failure;

    BehaviorStatus Chase()
    {
        alertLevel++;
        return BehaviorStatus.Success;
    }

    BehaviorStatus Patrol()
    {
        // Take a step along the waypoints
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
	func(g): return g.wait_out_stun(),
	BehaviorTree.sequence([
		func(g): return g.see(),
		func(g): return g.chase(),
	]),
	BehaviorTree.cooldown(10, func(g): return g.patrol()),
])


#@simulate
func _think(_delta: float) -> void:
	brain.run(self)


func wait_out_stun() -> BehaviorTree.Status:
	if stun_timer <= 0.0:
		return BehaviorTree.Status.FAILURE
	stun_timer -= Match.delta_time
	return BehaviorTree.Status.SUCCESS


func see() -> BehaviorTree.Status:
	if sees_player:
		return BehaviorTree.Status.SUCCESS
	return BehaviorTree.Status.FAILURE


func chase() -> BehaviorTree.Status:
	alert_level += 1
	return BehaviorTree.Status.SUCCESS


func patrol() -> BehaviorTree.Status:
	# Take a step along the waypoints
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

    static readonly BehaviorTree<Guard> Brain =
        BehaviorTree<Guard>.Selector(
            g => g.WaitOutStun(),
            BehaviorTree<Guard>.Sequence(g => g.See(), g => g.Chase()),
            BehaviorTree<Guard>.Cooldown(10, g => g.Patrol()));

    [Simulate]
    void Think() => Brain.Run(this);

    BehaviorStatus WaitOutStun()
    {
        if (StunTimer <= 0) return BehaviorStatus.Failure;
        StunTimer -= Match.DeltaTime;
        return BehaviorStatus.Success;
    }

    BehaviorStatus See() =>
        SeesPlayer ? BehaviorStatus.Success : BehaviorStatus.Failure;

    BehaviorStatus Chase()
    {
        AlertLevel++;
        return BehaviorStatus.Success;
    }

    BehaviorStatus Patrol()
    {
        // Take a step along the waypoints
        return BehaviorStatus.Success;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="guard.ts" %}
```ts
import {
    BehaviorStatus, BehaviorTree, Match, Simulated, simulate, type i32,
} from "@purrnet/cheetah";

export class Guard extends Simulated {
    stunTimer = 0;
    seesPlayer = false;
    alertLevel: i32 = 0;

    static readonly brain: BehaviorTree<Guard> =
        BehaviorTree.selector<Guard>(
            g => g.waitOutStun(),
            BehaviorTree.sequence<Guard>(g => g.see(), g => g.chase()),
            BehaviorTree.cooldown<Guard>(10, g => g.patrol()),
        );

    @simulate think() {
        Guard.brain.run(this);
    }

    waitOutStun(): BehaviorStatus {
        if (this.stunTimer <= 0) return BehaviorStatus.Failure;
        this.stunTimer -= Match.deltaTime;
        return BehaviorStatus.Success;
    }

    see(): BehaviorStatus {
        if (this.seesPlayer) return BehaviorStatus.Success;
        return BehaviorStatus.Failure;
    }

    chase(): BehaviorStatus {
        this.alertLevel += 1;
        return BehaviorStatus.Success;
    }

    patrol(): BehaviorStatus {
        // Take a step along the waypoints
        return BehaviorStatus.Success;
    }
}
```
{% endcode %}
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

	EBehaviorStatus WaitOutStun()
	{
		if (StunTimer <= 0) return EBehaviorStatus::Failure;
		StunTimer -= Match::DeltaTime();
		return EBehaviorStatus::Success;
	}

	EBehaviorStatus See()
	{
		if (bSeesPlayer) return EBehaviorStatus::Success;
		return EBehaviorStatus::Failure;
	}

	EBehaviorStatus Chase()
	{
		AlertLevel++;
		return EBehaviorStatus::Success;
	}

	EBehaviorStatus Patrol()
	{
		// Take a step along the waypoints
		return EBehaviorStatus::Success;
	}

	// Below the methods it names
	static inline const TBehaviorTree<AGuard> Brain =
		TBehaviorTree<AGuard>::Selector(
			&AGuard::WaitOutStun,
			TBehaviorTree<AGuard>::Sequence(&AGuard::See, &AGuard::Chase),
			TBehaviorTree<AGuard>::Cooldown(10, &AGuard::Patrol));
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Each step gives one of three answers:

* **Success:** done, and it worked.
* **Failure:** done, and it didn't work.
* **Running:** not done yet, so ask again next tick.

A **selector** tries its steps until one succeeds or is running. A **sequence** runs its steps until one fails or is running.

## Finish an action, or let another interrupt it

* **To finish an action,** such as a wind-up or a long attack, answer *running* until it is done. The next tick continues at that step and skips the ones before it.
* **To let a higher priority interrupt,** answer *success* every tick. The next tick starts from the top again. That is why the patrol above succeeds after each step it takes.

To stop a running step yourself, such as when the guard gets stunned, reset the tree for that guard:

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
Brain.Reset(this);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
brain.reset(self)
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
{% endtab %}
{% endtabs %}

## All the nodes

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Node of `BehaviorTree<T>` | What it does |
|---|---|
| `Selector(children...)` | Tries children until one succeeds or is running |
| `Sequence(children...)` | Runs children until one fails or is running |
| `Inverter(child)` | Swaps success and failure |
| `Succeeder(child)` | Turns failure into success |
| `Repeat(count, child)` | Runs the child `count` times, once a tick at most. `0` repeats forever. Fails when the child fails |
| `Cooldown(ticks, child)` | After the child finishes, fails for `ticks` ticks without running it |
| `Wait(ticks)` | Is running for `ticks` ticks, then succeeds |
| `Leaf(Method)` | A step that is a static method: `static BehaviorStatus Method(T agent)` |
{% endtab %}
{% tab title="Godot" %}
| Node of `BehaviorTree` | What it does |
|---|---|
| `selector([children])` | Tries children until one succeeds or is running |
| `sequence([children])` | Runs children until one fails or is running |
| `inverter(child)` | Swaps success and failure |
| `succeeder(child)` | Turns failure into success |
| `repeat(count, child)` | Runs the child `count` times, once a tick at most. `0` repeats forever. Fails when the child fails |
| `cooldown(ticks, child)` | After the child finishes, fails for `ticks` ticks without running it |
| `wait(ticks)` | Is running for `ticks` ticks, then succeeds |
| `leaf(fn)` | A step that is a static function taking the agent |
{% endtab %}
{% tab title="Three.js" %}
| Node of `BehaviorTree` | What it does |
|---|---|
| `selector<T>(...children)` | Tries children until one succeeds or is running |
| `sequence<T>(...children)` | Runs children until one fails or is running |
| `inverter<T>(child)` | Swaps success and failure |
| `succeeder<T>(child)` | Turns failure into success |
| `repeat<T>(count, child)` | Runs the child `count` times, once a tick at most. `0` repeats forever. Fails when the child fails |
| `cooldown<T>(ticks, child)` | After the child finishes, fails for `ticks` ticks without running it |
| `wait<T>(ticks)` | Is running for `ticks` ticks, then succeeds |
| `leaf<T>(fn)` | A step that is a static function: `(agent: T) => BehaviorStatus` |
{% endtab %}
{% tab title="Unreal" %}
| Node of `TBehaviorTree<T>` | What it does |
|---|---|
| `Selector(Children...)` | Tries children until one succeeds or is running |
| `Sequence(Children...)` | Runs children until one fails or is running |
| `Inverter(Child)` | Swaps success and failure |
| `Succeeder(Child)` | Turns failure into success |
| `Repeat(Count, Child)` | Runs the child `Count` times, once a tick at most. `0` repeats forever. Fails when the child fails |
| `Cooldown(Ticks, Child)` | After the child finishes, fails for `Ticks` ticks without running it |
| `Wait(Ticks)` | Is running for `Ticks` ticks, then succeeds |
{% endtab %}
{% endtabs %}

## Good to know

* **Counts and ticks are constants.** Write them as whole numbers in the tree, not as fields.
* **Each guard has its own place in the tree,** with its own waits and cooldowns.
* **A subclass can override a step.** The same tree then runs the override for objects of that class.

{% tabs %}
{% tab title="Unreal" %}
* **Unreal's own Behavior Tree asset isn't part of the match.** It runs on each player's computer by itself.
{% endtab %}
{% endtabs %}

## Next

* [State machines](state-machines.md): for simpler objects.
* [Navigation](navigation.md): find a path for the patrol and the chase.
* [Random numbers](../simulated-code/random.md): make choices less predictable.
