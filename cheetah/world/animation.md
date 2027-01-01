---
description: Let an animation decide gameplay, such as a sword that hits at a certain frame.
---

# Animation that affects gameplay

Use `PurrAnimator` when the match depends on an animation: a sword that hits at a certain frame, a hitbox on a hand, or a step that moves the character.

Most animations are only for looks, such as an idle sway. For those, use your engine's own animations in [a view](../simulated-code/views.md).

## Swing a sword

This knight walks, swings when its player asks, and counts the hits of the swing:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct SwingHit : IEvent { }

public class Knight : SimulatedIdentity
{
    public float speed;
    public bool swingAsked;
    public int hits;

    [Command, WithOwnership]
    public void Swing() => swingAsked = true;

    [Simulate]
    void Animate(PurrAnimator anim)
    {
        anim.SetFloat("speed", speed);
        if (swingAsked) anim.SetTrigger("swing");
        swingAsked = false;
    }

    [On<SwingHit>]
    void Hit() => hits++;
}
```

`PurrAnimator` has the same calls as Unity's `Animator`. Here it is on the same GameObject as the script.

## Set it up

1. Select your model in the Project window. Under **Rig**, choose **Generic** or **Humanoid**, set **Avatar Definition** to **Create From This Model**, and click **Apply**.
2. In the scene, right-click the model's `Animator` and choose **Make Simulated**. It becomes a `PurrAnimator`.
3. Check that it has the model's Avatar and your Animator Controller.
4. To let the animation move the object, turn on **Apply Root Motion**.

**Is the `PurrAnimator` on a child?** Then keep it in a field, and drag the model into it: `public PurrAnimator anim;`.

## Hit at a moment of the swing

1. Declare an event: `public struct SwingHit : IEvent { }`.
2. Add an `AnimationEvent` to the clip, at the moment the sword connects. Set its **Function** to `SwingHit`.
3. Write an `[On<SwingHit>]` method on the same object.

The method runs on every machine when the animation reaches that moment. The event's float, int and string fill the struct's field of that type.
{% endtab %}
{% tab title="Godot" %}
{% code title="knight.gd" %}
```gdscript
class_name Knight
extends SimulatedIdentity

@warning_ignore("unused_signal")
signal swing_hit

@onready var anim: PurrAnimator = $PurrAnimator

var speed := 0.0
var swing_asked := false
var hits := 0


#@command @with_ownership
func swing() -> void:
	swing_asked = true


#@simulate
func _animate(_delta: float) -> void:
	anim.set_float("speed", speed)
	if swing_asked:
		anim.set_trigger("swing")
	swing_asked = false


#@on(swing_hit)
func _hit() -> void:
	hits += 1
```
{% endcode %}

## Set it up

1. Under your simulated node, add an `AnimationPlayer`, an `AnimationTree`, a `PurrAnimator` and the model's `Skeleton3D`, all as direct children.
2. Build the states in the `AnimationTree`, as an `AnimationNodeStateMachine`. Set **Advance Mode** to **Auto** on each transition.
3. In the `PurrAnimator`'s Inspector, name the parameter that each blend space reads under **Blend Parameters**. `{"Move": "speed"}` means that the `Move` state blends by `speed`.

The `PurrAnimator` now plays the animations, and not the `AnimationTree` itself.

## Hit at a moment of the swing

1. Declare a signal in your script, such as `swing_hit`.
2. In the animation, add a **Call Method** key at the moment the sword connects. Give it the signal's name.
3. Write `#@on(swing_hit)` above the function to run.

The function runs on every machine when the animation reaches that moment.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Knight.cs" %}
```csharp
public struct SwingHit : IEvent { }

public partial class Knight : SimulatedIdentity
{
    public float Speed;
    public bool SwingAsked;
    public int Hits;

    [Command, WithOwnership]
    public void Swing() => SwingAsked = true;

    [Simulate]
    void Animate(PurrAnimator anim)
    {
        anim.SetFloat("speed", Speed);
        if (SwingAsked) anim.SetTrigger("swing");
        SwingAsked = false;
    }

    [On<SwingHit>]
    void Hit() => Hits++;
}
```
{% endcode %}

## Set it up

1. Under your simulated node, add an `AnimationPlayer`, an `AnimationTree`, a `PurrAnimator` and the model's `Skeleton3D`, all as direct children.
2. Build the states in the `AnimationTree`, as an `AnimationNodeStateMachine`. Set **Advance Mode** to **Auto** on each transition.
3. In the `PurrAnimator`'s Inspector, name the parameter that each blend space reads under **Blend Parameters**. `{"Move": "speed"}` means that the `Move` state blends by `speed`.

The `PurrAnimator` now plays the animations, and not the `AnimationTree` itself.

## Hit at a moment of the swing

1. Declare an event: `public struct SwingHit : IEvent { }`.
2. In the animation, add a **Call Method** key at the moment the sword connects. Give it the struct's name.
3. Write an `[On<SwingHit>]` method.

The method runs on every machine when the animation reaches that moment.
{% endtab %}
{% tab title="Three.js" %}
{% code title="knight.ts" %}
```ts
import {
    AnimatorController, command, defineEntity, MatchEvent, on, PurrAnimator,
    simulate, Simulated, withOwnership, type i32,
} from "@purrnet/cheetah";

export class SwingHit extends MatchEvent {}

export const KnightRig = AnimatorController.define({
    params: { speed: "float", swing: "trigger" },
    layers: [{
        initial: "Idle",
        states: {
            Idle: { duration: 1, loop: true },
            Walk: { duration: 0.8, loop: true },
            Swing: { duration: 0.5, events: [{ time: 0.25, event: SwingHit }] },
        },
        transitions: [
            { from: "Idle", to: "Walk", when: [["speed", ">", 0.1]] },
            { from: "Walk", to: "Idle", when: [["speed", "<=", 0.1]] },
            { from: "*", to: "Swing", when: ["swing"], duration: 0.05 },
            { from: "Swing", to: "Idle", exitTime: 1, duration: 0.1 },
        ],
    }],
});

export class Knight extends Simulated {
    speed = 0;
    swingAsked = false;
    hits: i32 = 0;

    @command @withOwnership swing() {
        this.swingAsked = true;
    }

    @simulate animate(anim: PurrAnimator) {
        anim.setFloat("speed", this.speed);
        if (this.swingAsked) anim.setTrigger("swing");
        this.swingAsked = false;
    }

    @on(SwingHit) hit() {
        this.hits += 1;
    }
}

export const KnightEntity = defineEntity({
    knight: Knight,
    anim: new PurrAnimator({ controller: KnightRig }),
});
```
{% endcode %}

* **The states and transitions** are in `AnimatorController.define`.
* **The swing hits** 0.25 seconds into the `Swing` state. That's the state's `events` list. An event can also carry a `float`, an `int` and a `string`.

Spawn the knight with `KnightEntity.spawn({ knight: {} })`.

## Use the clips of a model

Add `clips: "./knight.glb"` to the controller. Each state then plays the file's animation with the same name. To use another one, add `clip: "SwordSwing"` to the state. The bones of your Three.js model follow the match.

To let the animation move the entity, add `applyRootMotion: true` to the `PurrAnimator`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Knight.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "PurrAnimator.h"
#include "Simulated.h"
#include "Knight.generated.h"

USTRUCT()
struct FSwingHit : public FMatchEvent
{
	GENERATED_BODY()
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrAnimatorComponent> Animator;
	UPROPERTY() float Speed = 0;
	UPROPERTY() bool bSwingAsked = false;
	UPROPERTY() int32 Hits = 0;

	AKnight()
	{
		Animator = CreateDefaultSubobject<UPurrAnimatorComponent>(TEXT("Animator"));
	}

	COMMAND(WithOwnership) void Swing() { bSwingAsked = true; }

	SIMULATE() void Animate()
	{
		Animator->SetFloat(TEXT("Speed"), Speed);
		if (bSwingAsked) Animator->SetTrigger(TEXT("Swing"));
		bSwingAsked = false;
	}

	ON(SwingHit) void Hit(const FSwingHit& Swing) { Hits++; }
};
```
{% endcode %}

`Speed` and `Swing` are variables of your Animation Blueprint. A wrong name gives an error that lists the right ones. In a simulated graph, use the nodes under **Cheetah > Animator**.

## Set it up

1. Give the Actor a **Skeletal Mesh** component, with your **Animation Blueprint** as its **Anim Class**.
2. Add a **Purr Animator** component beside it. The class above does this in its constructor.
3. To let the animation move the Actor, set the Animation Blueprint's **Root Motion Mode** to **Root Motion from Everything**.

The match plays the **AnimGraph**: its state machines, blend spaces, layers and transitions. The **Event Graph** doesn't run, so set your variables in simulated code.

## Hit at a moment of the swing

1. Add a **New Notify** to the animation, at the moment the sword connects.
2. Give it the name of your event, without the `F`: `SwingHit`.
3. Write an `ON(SwingHit)` method on the Actor.

The method runs on every machine when the animation reaches that moment.
{% endtab %}
{% endtabs %}

## Good to know

* **The bones on screen are the match's bones.** A hitbox on a hand is where players see the hand.
* **Animations pause with the match.** They follow its [time scale](../simulated-code/time-scale.md).
* **To play a sound with a step,** use the event with a [local method](../simulated-code/events.md#play-a-sound-or-an-effect).

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* **2D characters work the same way.** The match plays clips that move objects, not those that swap sprites.
{% endtab %}
{% tab title="Three.js" %}
* **Simulated code can read the state, not the bones.** Use the state's time or an event for a hit.
{% endtab %}
{% tab title="Unreal" %}
* **Montages are only for looks.** Play them on the mesh from local code. They show in their **Slot**, over the match's pose.
{% endtab %}
{% endtabs %}

## Next

* [Bones and hitboxes](animation/bones.md): put a hitbox on a hand, move a bone, or reach for a ledge.
* [More about animation](animation/details.md): all calls, exact timing, and rigs made in code.
