---
description: Give each state of an object its own enter, tick and exit methods.
---

# State machines

A state machine runs different code depending on what an object is doing. Use it for enemies, doors, weapons and round phases.

It has two parts:

* **The state** is an ordinary field with an enum type. Set it to change state. Read it anywhere.
* **The machine** is a table you declare once, as a static field of the class. It says which methods belong to each state.

This guard patrols until it sees a player, chases for 60 ticks (a *tick* is a fixed step of the match's time), then attacks:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Guard : SimulatedIdentity
{
    public enum State { Patrol, Chase, Attack }

    public State state;
    public bool seesPlayer;
    public float speed;
    public AudioSource alarm;

    static readonly StateMachine<Guard, State> Machine = StateMachine<Guard, State>.Of(g => g.state)
        .State(State.Patrol, simulate: g => g.Patrol())
        .State(State.Chase, enter: g => g.StartChase(), simulate: g => g.Chase(), exit: g => g.StopChase())
        .State(State.Attack, simulate: g => g.Attack());

    [Simulate]
    void Think()
    {
        Machine.Run(this);
    }

    void Patrol()
    {
        if (seesPlayer) state = State.Chase;
    }

    void StartChase() => speed = 6f;

    void Chase()
    {
        transform.localPosition += transform.localRotation * Vector3.forward * speed * Match.deltaTime;
        if (Machine.TicksIn(this) >= 60) state = State.Attack;
    }

    void StopChase() => speed = 0f;

    void Attack()
    {
        if (!seesPlayer) state = State.Patrol;
    }

    // On this machine only: sounds, animations, UI
    [OnChanged(nameof(state)), Local]
    void ShowState(State was, State now)
    {
        if (now == State.Chase) alarm.Play();
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="guard.gd" %}
```gdscript
class_name Guard
extends SimulatedIdentity

enum Mode { PATROL, CHASE, ATTACK }

var mode: Mode = Mode.PATROL
var sees_player := false
var speed := 0.0

# Each state's functions, in order: enter, simulate, exit
static var machine: StateMachine = (StateMachine.of(func(g): return g.mode)
	.state(Mode.PATROL, null, func(g): g.patrol())
	.state(Mode.CHASE, func(g): g.start_chase(), func(g): g.chase(), func(g): g.stop_chase())
	.state(Mode.ATTACK, null, func(g): g.attack()))


func _ready() -> void:
	Simulated.on(tick, _think)
	Simulated.changed_local("mode", _show_mode)


func _think(_delta: float) -> void:
	machine.run(self)


func patrol() -> void:
	if sees_player:
		mode = Mode.CHASE


func start_chase() -> void:
	speed = 6.0


func chase() -> void:
	speed += 0.1
	if machine.ticks_in(self) >= 60:
		mode = Mode.ATTACK


func stop_chase() -> void:
	speed = 0.0


func attack() -> void:
	if not sees_player:
		mode = Mode.PATROL


# On this machine only: sounds, animations, UI
func _show_mode(_was: Mode, now: Mode) -> void:
	if now == Mode.CHASE:
		(get_node("Alarm") as AudioStreamPlayer3D).play()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Guard.cs" %}
```csharp
public partial class Guard : SimulatedIdentity
{
    public enum State { Patrol, Chase, Attack }

    public State CurrentState;
    public bool SeesPlayer;
    public float Speed;
    [Export] public AudioStreamPlayer3D Alarm;

    static readonly StateMachine<Guard, State> Machine = StateMachine<Guard, State>.Of(g => g.CurrentState)
        .State(State.Patrol, simulate: g => g.Patrol())
        .State(State.Chase, enter: g => g.StartChase(), simulate: g => g.Chase(), exit: g => g.StopChase())
        .State(State.Attack, simulate: g => g.Attack());

    [Simulate]
    void Think()
    {
        Machine.Run(this);
    }

    void Patrol()
    {
        if (SeesPlayer) CurrentState = State.Chase;
    }

    void StartChase() => Speed = 6f;

    void Chase()
    {
        Speed += 0.1f;
        if (Machine.TicksIn(this) >= 60) CurrentState = State.Attack;
    }

    void StopChase() => Speed = 0f;

    void Attack()
    {
        if (!SeesPlayer) CurrentState = State.Patrol;
    }

    // On this machine only: sounds, animations, UI
    [OnChanged(nameof(CurrentState)), Local]
    void ShowState(State was, State now)
    {
        if (now == State.Chase) Alarm.Play();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { local, onChanged, Simulated, StateMachine, simulate } from "@purrnet/cheetah";
import { alarm } from "./ui.js";

export enum Mode { Patrol, Chase, Attack }

export class Guard extends Simulated {
    mode: Mode = Mode.Patrol;
    seesPlayer = false;
    speed = 0;

    static readonly machine = StateMachine.of<Guard, Mode>(g => g.mode)
        .state(Mode.Patrol, { simulate: g => g.patrol() })
        .state(Mode.Chase, { enter: g => g.startChase(), simulate: g => g.chase(), exit: g => g.stopChase() })
        .state(Mode.Attack, { simulate: g => g.attack() });

    @simulate
    think(): void {
        Guard.machine.run(this);
    }

    patrol(): void {
        if (this.seesPlayer) this.mode = Mode.Chase;
    }

    startChase(): void {
        this.speed = 6;
    }

    chase(): void {
        this.speed += 0.1;
        if (Guard.machine.ticksIn(this) >= 60) this.mode = Mode.Attack;
    }

    stopChase(): void {
        this.speed = 0;
    }

    attack(): void {
        if (!this.seesPlayer) this.mode = Mode.Patrol;
    }

    // On this machine only: sounds, animations, UI
    @onChanged("mode") @local
    showMode(was: Mode, now: Mode) {
        if (now === Mode.Chase) alarm.play();
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Guard.h" %}
```cpp
UENUM(BlueprintType)
enum class EGuardMode : uint8 { Patrol, Chase, Attack };

UCLASS()
class AGuard : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() EGuardMode Mode = EGuardMode::Patrol;
	UPROPERTY() bool bSeesPlayer = false;
	UPROPERTY() float Speed = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Alarm;

	SIMULATE() void Think() { Machine.Run(this); }

	void Patrol()
	{
		if (bSeesPlayer) Mode = EGuardMode::Chase;
	}

	void StartChase() { Speed = 600; }

	void Chase()
	{
		AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
		if (Machine.TicksIn(this) >= 60) Mode = EGuardMode::Attack;
	}

	void StopChase() { Speed = 0; }

	void Attack()
	{
		if (!bSeesPlayer) Mode = EGuardMode::Patrol;
	}

	// On this machine only: sounds, animations, UI
	ON_CHANGED(Mode, Local) UFUNCTION() void ShowMode(EGuardMode Was, EGuardMode Now)
	{
		if (Now == EGuardMode::Chase) UGameplayStatics::PlaySoundAtLocation(this, Alarm, GetActorLocation());
	}

	// Each state's methods, in order: Enter, Simulate, Exit. nullptr for none
	static inline const TStateMachine<AGuard, EGuardMode> Machine = TStateMachine(&AGuard::Mode)
		.State(EGuardMode::Patrol, nullptr, &AGuard::Patrol)
		.State(EGuardMode::Chase, &AGuard::StartChase, &AGuard::Chase, &AGuard::StopChase)
		.State(EGuardMode::Attack, nullptr, &AGuard::Attack);
};
```
{% endcode %}

In a Blueprint, use the **State Machine** node, under Cheetah > Match. Wire a variable of an enum to **State**. Each state has a pin that runs while the Actor is in it. Tick **Enter** and **Exit** in Details to add those pins.
{% endtab %}
{% endtabs %}

Each state has up to three methods. You can leave out any of them:

| Method | When it runs |
|---|---|
| Enter | Once, when the object enters the state |
| Simulate | Every tick while the object is in the state |
| Exit | Once, when the object leaves the state |

They are simulated code: they run in the match, on every machine.

## Change state

Set the field, from any simulated code. To change another object's state, set its field.

The change happens the next time the machine runs. That run does everything in order:

1. The old state's exit.
2. The new state's enter.
3. The new state's simulate.

{% hint style="info" %}
If an enter or a simulate sets the state, the new state starts on the **next** tick. One tick never goes through several states.
{% endhint %}

The first run enters the state the field starts with, so its enter runs too.

## Restart a state

Setting the state the object is already in does nothing. To run its exit and enter again, restart it:

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
Machine.Restart(this);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
machine.restart(self)
```
{% endtab %}
{% tab title="Three.js" %}
```ts
Guard.machine.restart(this);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
Machine.Restart(this);
```

In a Blueprint, use the **Restart State Machine** node.
{% endtab %}
{% endtabs %}

## Leave a state after a time

The machine counts the ticks since the state was entered. It is 0 on the tick the state was entered. The guard above uses it to attack after 60 ticks of chasing.

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
if (Machine.TicksIn(this) >= 60) state = State.Attack;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
if machine.ticks_in(self) >= 60:
	mode = Mode.ATTACK
```
{% endtab %}
{% tab title="Three.js" %}
```ts
if (Guard.machine.ticksIn(this) >= 60) this.mode = Mode.Attack;
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
if (Machine.TicksIn(this) >= 60) Mode = EGuardMode::Attack;
```

In a Blueprint, use the **Ticks In State** node.
{% endtab %}
{% endtabs %}

## Play sounds and animations

Don't play a sound in an enter. Enter is part of the match, and the match can replay a tick. Use one of these instead:

* **Once, when the state changes:** a local field-change handler, like the one that plays the guard's alarm. It gets the old state and the new one. It runs once for each change, even if the tick is replayed.
* **Once, after the server has confirmed the change:** the same handler, marked verified. Use it for things you can't take back, such as a death screen. See [Reacting when a field changes](../simulated-code/views.md#reacting-when-a-field-changes).
* **Every frame:** read the state in a [view](../simulated-code/views.md#update-the-ui-every-frame), like any other field.

{% hint style="warning" %}
The handler isn't called for the state an object spawns in, or when you restart a state, because the field didn't change. To play an effect then too, call a [view call](../simulated-code/views.md#reuse-an-effect-from-several-places) from the state's enter instead.
{% endhint %}

Local code can't ask the machine for the ticks in a state. Copy them to a field in simulated code, and read that field.

## All the calls

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | What it does |
|---|---|
| `StateMachine<T, TState>.Of(g => g.field)` | Makes the machine for the enum field that holds the state |
| `.State(value, enter:, simulate:, exit:)` | Gives a state its methods, each written `g => g.Method()` |
| `Machine.Run(this)` | Changes state if the field was set, then runs the state's simulate. Call it once a tick |
| `Machine.Restart(this)` | Enters the same state again at the next run |
| `Machine.TicksIn(this)` | Ticks since the state was entered |

* Declare the machine as a `static readonly` field, in one expression.
* The methods take no parameters and aren't virtual.
* An enum inside a class keeps its own name in the match. If two classes each declare an enum called `State`, you are asked to rename one.
{% endtab %}
{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `StateMachine.of(func(g): return g.field)` | Makes the machine for the enum field that holds the state |
| `.state(value, enter, simulate, exit)` | Gives a state its functions, each written `func(g): g.function()`, or `null` for none |
| `machine.run(self)` | Changes state if the field was set, then runs the state's simulate. Call it once a tick |
| `machine.restart(self)` | Enters the same state again at the next run |
| `machine.ticks_in(self)` | Ticks since the state was entered |

* Declare the machine as a `static var`, in one expression. Put it in parentheses to use several lines.
* Give the field that holds the state one of the script's enums as its type.
* The functions take no parameters. A script that extends this one can't write them again, and they can't also be a signal's handler.
{% endtab %}
{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `StateMachine.of<T, S>(g => g.field)` | Makes the machine for the enum field that holds the state |
| `.state(value, { enter, simulate, exit })` | Gives a state its methods, each written `g => g.method()` |
| `Guard.machine.run(this)` | Changes state if the field was set, then runs the state's simulate. Call it once a tick |
| `Guard.machine.restart(this)` | Enters the same state again at the next run |
| `Guard.machine.ticksIn(this)` | Ticks since the state was entered |

* Declare the machine as a `static readonly` field, in one expression.
* The methods take no parameters. A class that extends this one can't override them.
{% endtab %}
{% tab title="Unreal" %}
| Call | What it does |
|---|---|
| `TStateMachine(&AGuard::Mode)` | Makes the machine for the enum field that holds the state |
| `.State(Value, Enter, Simulate, Exit)` | Gives a state its methods. Leave out the last ones, or pass `nullptr` for none |
| `Machine.Run(this)` | Changes state if the field was set, then runs the state's Simulate. Call it once a tick |
| `Machine.Restart(this)` | Enters the same state again at the next run |
| `Machine.TicksIn(this)` | Ticks since the state was entered |

* Declare the machine as a `static inline const`, below the methods it names.
* The methods take no parameters.
{% endtab %}
{% endtabs %}

The machine, its field and its methods belong to one class. A class can have several machines, each with its own field.

{% tabs %}
{% tab title="Unity" %}
## Coming from PurrDiction

In PurrDiction, each state is a `PredictedStateNode` component. In Cheetah, the states are methods of one class.

| PurrDiction | Cheetah |
|---|---|
| `Enter()`, `Exit()` | `enter:`, `exit:` |
| `StateSimulate(...)` | `simulate:` |
| `ViewEnter(false)`, `ViewExit(false)` | `[OnChanged(nameof(state)), Local]` |
| `ViewEnter(true)`, `ViewExit(true)` | `[OnChanged(nameof(state)), Local, Verified]` |
| `StateUpdateView(...)` | A `[View]` method that checks `state` |
| `machine.SetState(node)` | `state = State.Chase` |
| `machine.Next()`, `machine.Previous()` | Set the field to the state you want |
| The state's own data struct | Fields of the class |
| The list of states in the Inspector | The machine's `.State(...)` lines |

`ViewEnter` also runs for the first state. `[OnChanged]` doesn't: call a `[ViewCall]` method from that state's `enter:`.
{% endtab %}
{% endtabs %}

## Details

* The state, and when it was entered, are part of the match. They are rolled back and replayed with it, and checked every tick.
* If the field holds a state with no `.State(...)` line, the old state's exit runs, and then nothing runs until the state changes again.

## Next

* [Behavior trees](behavior-trees.md): AI that picks between actions by priority.
* [Animation that affects gameplay](animation.md): an animation state machine inside the match.
* [Showing the match on screen](../simulated-code/views.md): sounds, animations and UI.
