---
description: Give an enemy, a door or a round its states, with code for entering, leaving and every tick.
---

# State machines

A state machine runs different code depending on what an object is doing. A zombie wanders, then sees a player and chases.

Write it as you would in a single-player game. The state is an ordinary field of your class.

## Use an enum

{% tabs %}
{% tab title="Unity" %}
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
                var step = Vector3.forward * (speed * Match.deltaTime);
                transform.localPosition += transform.localRotation * step;
                if (!seesPlayer) ChangeMood(Mood.Wander);
                break;
        }
    }

    void ChangeMood(Mood next)
    {
        mood = next;
        speed = next == Mood.Chase ? 6 : 0;
        if (next == Mood.Chase) PlayGrowl();
    }

    [ViewCall]
    void PlayGrowl() => growl.Play();
}
```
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


#@simulate
func _think(delta: float) -> void:
	match mood:
		Mood.WANDER:
			if sees_player:
				change_mood(Mood.CHASE)
		Mood.CHASE:
			position += basis * Vector3.FORWARD * speed * delta
			if not sees_player:
				change_mood(Mood.WANDER)


func change_mood(next: Mood) -> void:
	mood = next
	speed = 6.0 if next == Mood.CHASE else 0.0
	if next == Mood.CHASE:
		_play_growl()


#@view_call
func _play_growl() -> void:
	($Growl as AudioStreamPlayer3D).play()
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
                Position += Basis * Vector3.Forward * Speed * Match.DeltaTime;
                if (!SeesPlayer) ChangeMood(Mood.Wander);
                break;
        }
    }

    void ChangeMood(Mood next)
    {
        CurrentMood = next;
        Speed = next == Mood.Chase ? 6 : 0;
        if (next == Mood.Chase) PlayGrowl();
    }

    [ViewCall]
    void PlayGrowl() => Growl.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="zombie.ts" %}
```ts
import { Match, Simulated, simulate, Vec3, viewCall } from "@purrnet/cheetah";
import { growl } from "./sounds.js";

export enum Mood { Wander, Chase }

export class Zombie extends Simulated {
    mood: Mood = Mood.Wander;
    seesPlayer = false;
    speed = 0;

    @simulate think() {
        switch (this.mood) {
            case Mood.Wander:
                if (this.seesPlayer) this.changeMood(Mood.Chase);
                break;
            case Mood.Chase:
                this.position = this.position.add(
                    Vec3.forward.scale(this.speed * Match.deltaTime));
                if (!this.seesPlayer) this.changeMood(Mood.Wander);
                break;
        }
    }

    changeMood(next: Mood) {
        this.mood = next;
        this.speed = next === Mood.Chase ? 6 : 0;
        if (next === Mood.Chase) this.playGrowl();
    }

    @viewCall playGrowl() {
        growl.play();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Zombie.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Zombie.generated.h"

UENUM(BlueprintType)
enum class EMood : uint8 { Wander, Chase };

UCLASS()
class AZombie : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() EMood Mood = EMood::Wander;
	UPROPERTY() bool bSeesPlayer = false;
	UPROPERTY() float Speed = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Growl;

	SIMULATE() void Think()
	{
		switch (Mood)
		{
		case EMood::Wander:
			if (bSeesPlayer) ChangeMood(EMood::Chase);
			break;
		case EMood::Chase:
			AddActorWorldOffset(
				GetActorForwardVector() * Speed * Match::DeltaTime());
			if (!bSeesPlayer) ChangeMood(EMood::Wander);
			break;
		}
	}

	void ChangeMood(EMood Next)
	{
		Mood = Next;
		Speed = Next == EMood::Chase ? 600 : 0;
		if (Next == EMood::Chase) PlayGrowl();
	}

	VIEW_CALL() UFUNCTION() void PlayGrowl()
	{
		UGameplayStatics::PlaySoundAtLocation(
			this, Growl, GetActorLocation());
	}
};
```
{% endcode %}

## In a Blueprint

Use the **State Machine** node, under **Cheetah > Match**:

1. Connect an enum variable to **State**. Each state gets a pin that runs every tick while the Actor is in it.
2. In the node's Details, tick **Enter** and **Exit** to get pins for those too.
3. Set the variable to change the state. The node enters it the next time it runs.

**Restart State Machine** enters the same state again. **Ticks In State** is how many ticks the Actor has been in its state.
{% endtab %}
{% endtabs %}

## Play a sound when the state changes

The growl above is a [view call](../simulated-code/views/reuse-an-effect.md). Your simulated code calls it, and it plays once for each player. Animations and UI work the same way.

You can also react from the other side:

* **When the field changes:** use a [local handler for the field](../simulated-code/views/field-changes.md). It gets the old state and the new one.
* **Every frame:** read the state in a [view](../simulated-code/views.md), like any other field.

## Next

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
* [A class for each state](state-machines/a-class-for-each-state.md): for states with their own fields.
{% endtab %}
{% endtabs %}

* [Behavior trees](behavior-trees.md): AI that chooses between actions by priority.
* [Animation that affects gameplay](animation.md): an Animator inside the match.
