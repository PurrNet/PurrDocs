---
description: Give an object states, with code that runs on enter, every tick and on exit.
---

# State machines

A state machine runs different code depending on what an object is doing. Use it for enemies, doors, weapons and round phases.

Write it as you would in a single-player game. The state is an ordinary field, so the match rolls it back and replays it for you. There are two ways:

* [An enum](#use-an-enum): the simplest, in every engine.
* [A class for each state](#use-a-class-for-each-state): when states have fields of their own. Unity and Godot C#.

## Use an enum

This zombie wanders until it sees a player, then chases. `ChangeMood` does what leaving the old state and entering the new one need:

{% tabs %}
{% tab title="Unity" %}
{% code title="Zombie.cs" %}
```csharp
public partial class Zombie : SimulatedIdentity
{
    public enum Mood { Wander, Chase }

    public Mood mood;
    public bool seesPlayer;
    public float speed;
    public AudioSource growl;

    [Simulate]
    void Think()
    {
        switch (mood)
        {
            case Mood.Wander:
                if (seesPlayer) ChangeMood(Mood.Chase);
                break;
            case Mood.Chase:
                transform.localPosition += transform.localRotation * Vector3.forward * speed * Match.deltaTime;
                if (!seesPlayer) ChangeMood(Mood.Wander);
                break;
        }
    }

    public void ChangeMood(Mood next)
    {
        if (mood == Mood.Chase) speed = 0f;       // leaving
        mood = next;
        if (mood == Mood.Chase)                   // entering
        {
            speed = 6f;
            PlayGrowl();
        }
    }

    [ViewCall] void PlayGrowl() => growl.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="zombie.gd" %}
```gdscript
class_name Zombie
extends SimulatedIdentity

enum Mood { WANDER, CHASE }

var mood: Mood = Mood.WANDER
var sees_player := false
var speed := 0.0


func _ready() -> void:
	Simulated.on(tick, _think)
	Simulated.view_call(_play_growl)


func _think(_delta: float) -> void:
	match mood:
		Mood.WANDER:
			if sees_player:
				change_mood(Mood.CHASE)
		Mood.CHASE:
			speed += 0.1
			if not sees_player:
				change_mood(Mood.WANDER)


func change_mood(next: Mood) -> void:
	if mood == Mood.CHASE: # leaving
		speed = 0.0
	mood = next
	if mood == Mood.CHASE: # entering
		speed = 6.0
		_play_growl()


func _play_growl() -> void:
	(get_node("Growl") as AudioStreamPlayer3D).play()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Zombie.cs" %}
```csharp
public partial class Zombie : SimulatedIdentity
{
    public enum Mood { Wander, Chase }

    public Mood CurrentMood;
    public bool SeesPlayer;
    public float Speed;
    [Export] public AudioStreamPlayer3D Growl;

    [Simulate]
    void Think()
    {
        switch (CurrentMood)
        {
            case Mood.Wander:
                if (SeesPlayer) ChangeMood(Mood.Chase);
                break;
            case Mood.Chase:
                Speed += 0.1f;
                if (!SeesPlayer) ChangeMood(Mood.Wander);
                break;
        }
    }

    public void ChangeMood(Mood next)
    {
        if (CurrentMood == Mood.Chase) Speed = 0f;    // leaving
        CurrentMood = next;
        if (CurrentMood == Mood.Chase)                // entering
        {
            Speed = 6f;
            PlayGrowl();
        }
    }

    [ViewCall] void PlayGrowl() => Growl.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Simulated, simulate, viewCall } from "@purrnet/cheetah";
import { growl } from "./sounds.js";

export enum Mood { Wander, Chase }

export class Zombie extends Simulated {
    mood: Mood = Mood.Wander;
    seesPlayer = false;
    speed = 0;

    @simulate
    think(): void {
        if (this.mood === Mood.Wander) {
            if (this.seesPlayer) this.changeMood(Mood.Chase);
        } else if (this.mood === Mood.Chase) {
            this.speed += 0.1;
            if (!this.seesPlayer) this.changeMood(Mood.Wander);
        }
    }

    changeMood(next: Mood): void {
        if (this.mood === Mood.Chase) this.speed = 0;    // leaving
        this.mood = next;
        if (this.mood === Mood.Chase) {                  // entering
            this.speed = 6;
            this.playGrowl();
        }
    }

    @viewCall playGrowl(): void {
        growl.play();
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Zombie.h" %}
```cpp
UENUM(BlueprintType)
enum class EZombieMood : uint8 { Wander, Chase };

UCLASS()
class AZombie : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() EZombieMood Mood = EZombieMood::Wander;
	UPROPERTY() bool bSeesPlayer = false;
	UPROPERTY() float Speed = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Growl;

	SIMULATE() void Think()
	{
		switch (Mood)
		{
		case EZombieMood::Wander:
			if (bSeesPlayer) ChangeMood(EZombieMood::Chase);
			break;
		case EZombieMood::Chase:
			AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
			if (!bSeesPlayer) ChangeMood(EZombieMood::Wander);
			break;
		}
	}

	void ChangeMood(EZombieMood Next)
	{
		if (Mood == EZombieMood::Chase) Speed = 0;    // leaving
		Mood = Next;
		if (Mood == EZombieMood::Chase)               // entering
		{
			Speed = 600;
			PlayGrowl();
		}
	}

	VIEW_CALL() UFUNCTION() void PlayGrowl() { UGameplayStatics::PlaySoundAtLocation(this, Growl, GetActorLocation()); }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

The growl is a [view call](../simulated-code/views.md#reuse-an-effect-from-several-places): simulated code calls it, and each machine plays it once, even if the tick is replayed. Do the same for animations and UI.

## Use a class for each state

In Unity and Godot C#, each state can be a plain class with its own fields and its own enter, tick and exit. The base class is your code, so add whatever your game needs:

{% tabs %}
{% tab title="Unity" %}
{% code title="WolfState.cs" %}
```csharp
public abstract class WolfState
{
    public virtual void Enter(Wolf wolf) { }
    public virtual void Tick(Wolf wolf) { }
    public virtual void Exit(Wolf wolf) { }
}

public class WanderState : WolfState
{
    public override void Tick(Wolf wolf)
    {
        if (wolf.seesPrey) wolf.ChangeState(new HuntState());
    }
}

public class HuntState : WolfState
{
    public float time;

    public override void Enter(Wolf wolf)
    {
        wolf.speed = 6f;
        wolf.Howl();
    }

    public override void Tick(Wolf wolf)
    {
        time += Match.deltaTime;
        if (time > 3f) wolf.ChangeState(new WanderState());
    }

    public override void Exit(Wolf wolf) => wolf.speed = 0f;
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="WolfState.cs" %}
```csharp
public abstract class WolfState
{
    public virtual void Enter(Wolf wolf) { }
    public virtual void Tick(Wolf wolf) { }
    public virtual void Exit(Wolf wolf) { }
}

public class WanderState : WolfState
{
    public override void Tick(Wolf wolf)
    {
        if (wolf.SeesPrey) wolf.ChangeState(new HuntState());
    }
}

public class HuntState : WolfState
{
    public float Time;

    public override void Enter(Wolf wolf)
    {
        wolf.Speed = 6f;
        wolf.Howl();
    }

    public override void Tick(Wolf wolf)
    {
        Time += Match.DeltaTime;
        if (Time > 3f) wolf.ChangeState(new WanderState());
    }

    public override void Exit(Wolf wolf) => wolf.Speed = 0f;
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

The wolf holds its state, and passes itself to it:

{% tabs %}
{% tab title="Unity" %}
{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public bool seesPrey;
    public float speed;
    public AudioSource howl;
    WolfState state;

    [On<Events.EarlySpawned>] void Begin() => ChangeState(new WanderState());

    [Simulate] void Think() => state.Tick(this);

    public void ChangeState(WolfState next)
    {
        state?.Exit(this);
        state = next;
        state.Enter(this);
    }

    [ViewCall] public void Howl() => howl.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public bool SeesPrey;
    public float Speed;
    [Export] public AudioStreamPlayer3D HowlSound;
    WolfState state;

    [On<Events.EarlySpawned>] void Begin() => ChangeState(new WanderState());

    [Simulate] void Think() => state.Tick(this);

    public void ChangeState(WolfState next)
    {
        state?.Exit(this);
        state = next;
        state.Enter(this);
    }

    [ViewCall] public void Howl() => HowlSound.Play();
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

To play an effect, a state calls a view call on the object, as `Howl` is here.

{% hint style="warning" %}
`ChangeState` replaces the state object at once. Using the old state's fields after it is an error: `return` right after the change, or do that work before it.
{% endhint %}

The state classes can't have type parameters, such as `State<T>`.

## Use a Blueprint (Unreal)

Use the **State Machine** node, under **Cheetah > Match**:

1. Wire a variable of an enum to **State**. Each state gets a pin that runs while the Actor is in it.
2. To add **Enter** and **Exit** pins, tick them in the node's Details.
3. Set the variable to change state. The change happens the next time the node runs.

**Restart State Machine** enters the same state again. **Ticks In State** is how many ticks the Actor has been in its state.

## Play sounds and animations

Don't play a sound directly when you enter a state. Entering is part of the match, and the match can replay a tick. Use one of these instead:

* **From the code that enters the state:** call a [view call](../simulated-code/views.md#reuse-an-effect-from-several-places), as the examples above do.
* **When the state field changes:** a local field-change handler. It gets the old state and the new one, and runs once for each change. Mark it verified for things you can't take back, such as a death screen. See [Reacting when a field changes](../simulated-code/views.md#reacting-when-a-field-changes).
* **Every frame:** read the state in a [view](../simulated-code/views.md#update-the-ui-every-frame), like any other field.

The field-change handler isn't called for the state an object spawns in, because the field didn't change.

{% tabs %}
{% tab title="Unity" %}
## Coming from PurrDiction

In PurrDiction, each state is a `PredictedStateNode` component. In Cheetah, it is a plain class, or a value of an enum.

| PurrDiction | Cheetah |
|---|---|
| `Enter()`, `Exit()` | Methods your `ChangeState` calls |
| `StateSimulate(...)` | A method your `[Simulate]` method calls |
| `ViewEnter(false)`, `ViewExit(false)` | A `[ViewCall]` method, called as you enter or leave |
| `ViewEnter(true)`, `ViewExit(true)` | `[OnChanged(nameof(state)), Local, Verified]` on an enum field |
| `StateUpdateView(...)` | A `[View]` method that checks the state |
| `machine.SetState(node)` | `ChangeState(new HuntState())` |
| The state's own data struct | Fields of the state's class |
{% endtab %}
{% endtabs %}

## Next

* [Behavior trees](behavior-trees.md): AI that picks between actions by priority.
* [Animation that affects gameplay](animation.md): an animation state machine inside the match.
* [Showing the match on screen](../simulated-code/views.md): sounds, animations and UI.
