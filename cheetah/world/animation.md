---
description: Run an animation state machine inside the match, so hits, bones, root motion and clip events agree on every machine.
---

# Animation that affects gameplay

Use `PurrAnimator` when the match depends on an animation: a sword that hits on a certain frame, a hand bone that carries a hitbox, or a step that moves the character forward.

Most animation is only for looks, such as a run cycle or an idle sway. For that, use your engine's own animation system in local code (code that runs only on this machine). See [Showing the match on screen](../simulated-code/views.md).

This automaton walks according to its speed, swings when a player asks, and counts the hits its swing lands:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;

public struct SwingHit : IEvent { }

public class Automaton : SimulatedIdentity
{
    public float moveSpeed;
    public bool swingQueued;
    public bool idle;
    public int swingHits;

    [Command]
    public void Swing([Sender] PlayerID sender = default) => swingQueued = true;

    [Simulate]
    void Drive(PurrAnimator anim)
    {
        anim.SetFloat("speed", moveSpeed);
        if (swingQueued)
        {
            anim.SetTrigger("swing");
            swingQueued = false;
        }
        idle = anim.GetCurrentAnimatorStateInfo(0).IsName("Idle");
    }

    // An AnimationEvent on the Swing clip whose Function is "SwingHit"
    [On<SwingHit>]
    void OnSwingHit(SwingHit e)
    {
        swingHits += 1;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="automaton.gd" %}
```gdscript
class_name Automaton
extends SimulatedIdentity

@warning_ignore("unused_signal")
signal swing_hit

@onready var anim: PurrAnimator = $PurrAnimator

var move_speed := 0.0
var swing_queued := false
var idle := false
var swing_hits := 0


func _ready() -> void:
	Simulated.on(tick, _drive)
	Simulated.on(swing_hit, _on_swing_hit)
	Simulated.command(swing).with_sender()


func swing(_sender: int) -> void:
	swing_queued = true


func _drive(_delta: float) -> void:
	anim.set_float("speed", move_speed)
	if swing_queued:
		anim.set_trigger("swing")
		swing_queued = false
	idle = anim.get_current_state_info(0).is_name("Idle")


# A Call Method key on the Swing animation that names swing_hit
func _on_swing_hit() -> void:
	swing_hits += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Automaton.cs" %}
```csharp
public struct SwingHit : IEvent { }

public partial class Automaton : SimulatedIdentity
{
    public float MoveSpeed;
    public bool SwingQueued;
    public bool Idle;
    public int SwingHits;

    [Command]
    public void Swing([Sender] PlayerID sender = default) => SwingQueued = true;

    [Simulate]
    void Drive(PurrAnimator anim)
    {
        anim.SetFloat("speed", MoveSpeed);
        if (SwingQueued)
        {
            anim.SetTrigger("swing");
            SwingQueued = false;
        }
        Idle = anim.GetCurrentAnimatorStateInfo(0).IsName("Idle");
    }

    // A Call Method key on the Swing animation that names SwingHit
    [On<SwingHit>]
    void OnSwingHit(SwingHit e)
    {
        SwingHits += 1;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import {
    AnimatorController, command, defineEntity, MatchEvent, on, PurrAnimator, simulate, Simulated, type i32, type Sender,
} from "@purrnet/cheetah";

export class SwingHit extends MatchEvent {}

export const AutomatonRig = AnimatorController.define({
    params: { speed: "float", swing: "trigger" },
    layers: [{
        initial: "Idle",
        states: {
            Idle:  { duration: 1.0, loop: true },
            Walk:  { duration: 0.8, loop: true },
            Swing: { duration: 0.5, events: [{ time: 0.25, event: SwingHit }] },
        },
        transitions: [
            { from: "Idle",  to: "Walk",  when: [["speed", ">", 0.1]], duration: 0.1 },
            { from: "Walk",  to: "Idle",  when: [["speed", "<=", 0.1]], duration: 0.1 },
            { from: "*",     to: "Swing", when: ["swing"], duration: 0.05 },
            { from: "Swing", to: "Idle",  exitTime: 1.0, duration: 0.1 },
        ],
    }],
});

export class Automaton extends Simulated {
    moveSpeed = 0;
    swingQueued = false;
    idle = false;
    swingHits: i32 = 0;

    @command swing(_sender: Sender) {
        this.swingQueued = true;
    }

    @simulate drive(anim: PurrAnimator) {
        anim.setFloat("speed", this.moveSpeed);
        if (this.swingQueued) {
            anim.setTrigger("swing");
            this.swingQueued = false;
        }
        this.idle = anim.getCurrentStateInfo(0).isName("Idle");
    }

    // The Swing state's event at 0.25 s
    @on(SwingHit) onSwingHit(_e: SwingHit) {
        this.swingHits += 1;
    }
}

export const AutomatonEntity = defineEntity({
    automaton: Automaton,
    anim: new PurrAnimator({ controller: AutomatonRig }),
});
```

Spawn the entity with `AutomatonEntity.spawn({ automaton: {} })`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Automaton.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "PurrAnimator.h"
#include "Simulated.h"
#include "Automaton.generated.h"

USTRUCT() struct FSwingHit : public FMatchEvent { GENERATED_BODY() };

UCLASS()
class AAutomaton : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrAnimatorComponent> Animator;
	UPROPERTY() float MoveSpeed = 0;
	UPROPERTY() bool bSwingQueued = false;
	UPROPERTY() bool bIdle = false;
	UPROPERTY() int32 SwingHits = 0;

	AAutomaton() { Animator = CreateDefaultSubobject<UPurrAnimatorComponent>(TEXT("Animator")); }

	COMMAND(WithSender) void Swing(FPlayerID Sender) { bSwingQueued = true; }

	SIMULATE() void Drive()
	{
		Animator->SetFloat(TEXT("Speed"), MoveSpeed);    // the Animation Blueprint's own variables, by name
		if (bSwingQueued)
		{
			Animator->SetTrigger(TEXT("Swing"));     // a bool of its that one transition takes
			bSwingQueued = false;
		}
		bIdle = Animator->GetCurrentAnimatorStateInfo().IsName(TEXT("Idle"));
	}

	// An Anim Notify on the Swing animation named SwingHit
	ON(SwingHit) void OnSwingHit(const FSwingHit& Hit) { SwingHits++; }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

* **The animator runs inside the match.** You set its parameters and read its state in simulated code, the code every machine runs.
* **The swing is a [command](../simulated-code/commands.md)**, so a button on a player's machine can ask for it.
* **The hit is an [event](../simulated-code/events.md)** that the animation clip sends. See [Do something at a moment of a clip](#do-something-at-a-moment-of-a-clip).

## Set up the animator

{% tabs %}
{% tab title="Unity" %}
1. Select the model (`.fbx` or `.dae`) in the Project window.
2. Under **Rig**, choose **Generic** or **Humanoid**. Set **Avatar Definition** to **Create From This Model**, then click **Apply**.
3. Expand the model and check that it has an Avatar.
4. On the model instance, replace Unity's `Animator` with `PurrAnimator` (right-click > **Make Simulated**).
5. Put the simulated script that drives it on the same GameObject.
6. Assign the model's Avatar and your Animator Controller.

To move the object with the clips, turn on **Apply Root Motion** in the Inspector. Leave it off for in-place playback.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Under your simulated node, add an `AnimationPlayer`, an `AnimationTree` and a `PurrAnimator`, all as direct children. `PurrAnimator` is in the **Add Child Node** dialog. If the bones matter, add the `Skeleton3D` there too.
2. Build the states in the `AnimationTree` as a state machine (`AnimationNodeStateMachine`). It can have 1D blend spaces.
3. Put transitions that can start from every state on a state named `Any`. Transitions can use advance conditions, advance expressions and **Switch Mode: At End**.
4. In the `PurrAnimator`'s Inspector, fill in:
   * **Blend Parameters**: the parameter each blend space reads. `{"Move": "Speed"}` means the `Move` state blends by `Speed`.
   * **Triggers**: the parameters that reset once a transition uses them. The ones your code sets with a trigger call are added for you.

Godot's own playback is turned off for these nodes, and the bones follow the match.
{% endtab %}
{% tab title="Three.js" %}
1. Write the state machine in code with `AnimatorController.define`, as in the example above.
2. Give the entity a `PurrAnimator` that uses it.
3. To use clips from a `.glb` or `.gltf` file, put `clips: "./knight.glb"` on the controller and `clip: "Swing"` on the state.

The bones of the Three.js model follow the match.
{% endtab %}
{% tab title="Unreal" %}
1. Give the Actor a **Skeletal Mesh** component, with your **Animation Blueprint** as its **Anim Class**.
2. Add a **Purr Animator** component beside it, in the Blueprint's **Components** panel or with `CreateDefaultSubobject`.

The match plays the Animation Blueprint's **AnimGraph**: its state machines, blend spaces, layers and transitions. Its **Event Graph** doesn't run. Set the variables your graph reads from simulated code instead.

A transition's rule can compare the Animation Blueprint's own variables, or how far its state has played. If the match can't play a node or a rule, you get an error on that node. It says what to draw instead.
{% endtab %}
{% endtabs %}

## Drive it from your code

{% tabs %}
{% tab title="Unity" %}
Get the animator in one of these ways:

* take `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method,
* call `GetComponent<PurrAnimator>()`,
* keep it in a field set in `Awake()`.

Its members are those of Unity's `Animator`:

* **Parameters**: `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`, `ResetTrigger`.
* **State**: `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo`, `GetAnimatorTransitionInfo`, `IsInTransition`.
* **Playback**: `Play`, `CrossFade` and the layer weights.
{% endtab %}
{% tab title="Godot" %}
Get the animator in one of these ways:

* read the child with `@onready var anim: PurrAnimator = $PurrAnimator`,
* take an `anim: PurrAnimator` parameter in a `SimulatedSystem` function.

It has:

* **Parameters**: `set_float`, `set_bool`, `set_integer`, `set_trigger`, `reset_trigger`.
* **State**: `get_current_state_info`, `get_next_state_info`, `get_transition_info`, `is_in_transition`.
* **Playback**: `play`, `cross_fade` and the layer weights.
{% endtab %}
{% tab title="Godot C#" %}
Get the animator in one of these ways:

* take `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method,
* keep it in a field set with `GetNode<PurrAnimator>("PurrAnimator")` when the node spawns.

It has:

* **Parameters**: `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`, `ResetTrigger`.
* **State**: `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo`, `GetAnimatorTransitionInfo`, `IsInTransition`.
* **Playback**: `Play`, `CrossFade` and the layer weights.
{% endtab %}
{% tab title="Three.js" %}
Take `PurrAnimator` as a parameter of a `@simulate`, `@on` or `@command` method. It has:

* **Parameters**: `setFloat`, `setBool`, `setInteger`, `setTrigger`, `resetTrigger`.
* **State**: `getCurrentStateInfo`, `getNextStateInfo`, `getTransitionInfo`, `isInTransition`.
* **Playback**: `play`, `crossFade` and the layer weights.
{% endtab %}
{% tab title="Unreal" %}
Use the Animation Blueprint's own variables, by name:

* **Set them:** `SetFloat`, `SetBool`, `SetInteger` (for an enum too), `SetTrigger`, `ResetTrigger`.
* **Change state:** `Play`, `CrossFade` and the layer weights.
* **Read the state:** `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo`, `GetAnimatorTransitionInfo`, `IsInTransition`.
* **Find a bone or a socket:** `GetSocketLocation(TEXT("hand_r"))` is where the match has it this tick. Use it for a hit, or for what a hand throws.

In a simulated graph, they are the nodes under **Cheetah > Animator**.

A name that the Animation Blueprint doesn't have gives an error at your line (PUE0018), with the names it does have.

**Root motion** moves the Actor in the match when the Animation Blueprint's **Root Motion Mode** is **Root Motion from Everything**. To change it as the game runs, call `Animator->SetApplyRootMotion(...)`.

**From `Tick` or a HUD**, you can read the animator with the same functions, but not change it. Send a [command](../simulated-code/commands.md) for that.
{% endtab %}
{% endtabs %}

## Do something at a moment of a clip

A clip event sends an event in the match at a chosen moment of an animation, on every machine. Use it for the frame a blade connects, a footstep that matters, or the instant a projectile leaves the hand.

{% tabs %}
{% tab title="Unity" %}
1. Declare a `public struct MyEvent : IEvent`.
2. Add an `AnimationEvent` to the clip, and set its **Function** to the struct's name.
3. Write an `[On<MyEvent>]` method on that object.

The event's float, int and string go into the struct's one field of each kind.
{% endtab %}
{% tab title="Godot" %}
1. Declare a signal in your script, such as `swing_hit`.
2. Add a **Call Method** track key to the animation that names the signal.
3. Connect it with `Simulated.on(swing_hit, _on_swing_hit)`.
{% endtab %}
{% tab title="Godot C#" %}
1. Declare an `IEvent` struct, such as `SwingHit`.
2. Add a **Call Method** track key to the animation that names the struct.
3. Write an `[On<SwingHit>]` method.
{% endtab %}
{% tab title="Three.js" %}
1. Declare a class that extends `MatchEvent`.
2. Add it to the state's `events`, with a `time` in seconds into the state.
3. Write an `@on` method for it on that entity.

An event can also carry a `float`, an `int` and a `string`.
{% endtab %}
{% tab title="Unreal" %}
1. Add a **New Notify** to the animation.
2. Name it as one of your events, without the `F`: `SwingHit` for `FSwingHit`.
3. Write an `ON(SwingHit)` method on that Actor. It runs when the match crosses the notify.

* A notify of a class with fields fills the event's fields of the same names.
* A notify state sends the event as it starts.
* A notify that means nothing to the match, such as **Play Sound**, runs on this machine only.
{% endtab %}
{% endtabs %}

## Bones, time and pausing

* **Bones.** The model's bones follow the match's pose every frame. What a player sees is what the match's hitboxes saw, rollbacks included.
* **Pausing.** Animations follow the match's time scale. A time scale of `0` freezes animations and clip events on every machine. See [Pause, slow motion and the match clock](../simulated-code/time-scale.md).

## Details

{% tabs %}
{% tab title="Unreal" %}
### Hit shapes and montages

* **Hit shapes.** The bodies of the mesh's **Physics Asset** follow the match's bones. A trace meets the arm where it is, and `Hit.BoneName` says which bone it met.
* **Montages.** A montage you play on the mesh from local code shows over the match's pose, in its **Slot**. It changes nothing in the match.
* **Not read by the match:** Motion Matching and Linked Anim Layers.
{% endtab %}
{% endtabs %}

### When exactly a clip event fires

The animator moves forward once a *tick*, a fixed step of the match's time.

* **A step includes its ending time.** It includes its starting time only when the state is entered.
* **On a looping clip, time zero and the end are the same point.** An event at either one fires on entry at zero, and again on each wrap. Put it at only one end, so it isn't sent twice.
* **Timing doesn't drift.** Rounding is carried forward, so small errors don't build up loop after loop. At 60 ticks per second, a marker halfway through a one-second loop fires on the 30th step, then every 60 steps.
* **Events, poses and root motion** all use the same playback time.
* **Changing the speed, blending or interrupting a state** can change when a marker fires. For a beat that must keep going whatever the animation does, schedule it by tick. See [Timers and waiting](../simulated-code/waiting-and-timers.md).

{% tabs %}
{% tab title="Unity" %}
### Timing examples

**A trigger.** For the automaton above, set up the clip like this:

* Add a trigger named `swing`, and an Idle to Swing transition conditioned on it.
* Turn off **Has Exit Time**, and set the duration and the offset to zero.
* Put `SwingHit` at 0.25 seconds on a half-second Swing clip.

At normal speed and 40 ticks per second, `Drive` sets the trigger before the animator steps on tick 30. Swing starts at time zero on tick 30, and `OnSwingHit` runs on tick 40. If another system queues the swing after `Drive`, the trigger waits until tick 31 and the hit lands on tick 41.

**A `CrossFade`.** A direct `CrossFade` before the animator steps can advance the destination state on that same tick. At 60 Hz, normal speed and a zero start offset, a marker at 0.25 seconds needs 15 steps:

* If the fade starts on tick 30, that tick counts as step one, and the marker fires on tick 44.
* A zero-duration trigger transition selected on tick 30 starts at time zero, and reaches the same marker on tick 45.

On a looping clip with markers at both ends, the time-zero marker is delivered first when both fire on the same tick.

**A trigger set in a clip event handler** waits for the next animator step. Take an Any State transition with **Can Transition To Self** enabled, zero duration and zero offset. If a marker on tick 26 triggers the same clip, the clip restarts at time zero on tick 27. A marker that takes 24 steps to reach then fires again on tick 51.

**Skipped markers.** A zero-duration transition replaces the outgoing clip before the animator collects events, so the old clip's remaining markers are skipped.

**Cancelling a blend.** During an active blend, the animator skips Any State transitions. To cancel the blend at once, call `anim.Play("Idle", 0, 0f)` on the simulated animator before it steps. This starts Idle on layer 0 at time zero. Test the cut both before and after the marker, to check that an action already triggered stays counted.

**Checking your clip.** Record `Match.tick` at `SetTrigger` and in the handler, and assert the difference.

### Test a clip event

In a [PlayMode test](../testing/README.md), wait for the handler's counter with a timeout. Here `fighter` is the `Automaton` above in a running local match. Use this inside a `[UnityTest]` coroutine, with NUnit assertions:

```csharp
var before = fighter.swingHits;
fighter.Swing();
var deadline = UnityEngine.Time.realtimeSinceStartup + 5f;
while (fighter.swingHits == before && UnityEngine.Time.realtimeSinceStartup < deadline)
    yield return null;
Assert.AreEqual(before + 1, fighter.swingHits);
```

### Save a character as a prefab

For a fighter you spawn from a prefab field, saving the instance directly may make a Prefab Variant. If so, use **Unpack Completely** on it first, then save it as a regular prefab. Keep the Avatar reference pointing to the model.

### Where the Avatar must be

The bones are read from the Avatar's asset. So:

* A loose Avatar can't be used, because it has no hierarchy.
* An Avatar stored inside the gameplay prefab itself can't be used either. It is a local reference the bake can't follow.

For a rig made in the editor:

1. Save the bone hierarchy as a **separate model prefab**.
2. Add the Avatar made by `AvatarBuilder.BuildGenericAvatar` to it with `AssetDatabase.AddObjectToAsset`.
3. Save and reimport it.
4. Assign that prefab's Avatar to the fighter.

### Clip paths

For Generic clips, each Transform path is read from the imported model's root. `Pelvis/Hand` needs a child named `Pelvis` with a child named `Hand`. If the importer made `Pelvis` the root, the path is now `Hand`.

* Every Transform path a clip animates must exist, even if other bones move correctly.
* The empty path targets the root. An editor script can animate forward travel on a Generic clip with `clip.SetCurve("", typeof(Transform), "m_LocalPosition.z", zCurve);`.
* Rigs can share a clip when each one has all the paths the clip animates.
* If a path is missing, choose the matching Avatar, keep the original hierarchy on import, or update the clip's paths.
* Humanoid muscle animation uses Unity's Avatar mapping.

### Make a simple model in code

For a clip that only sets timing, you don't need an FBX. In an editor script that imports `UnityEditor` and `UnityEngine`, start with:

* a temporary GameObject called `model` with a child named `Arm`,
* an Animator Controller called `controller`,
* a separate gameplay object with a `PurrNet.Cheetah.PurrAnimator` called `animator`,
* a new asset path.

```csharp
const string path = "Assets/MetronomeModel.prefab";
var avatar = AvatarBuilder.BuildGenericAvatar(model, "");
avatar.name = "MetronomeAvatar";
PrefabUtility.SaveAsPrefabAsset(model, path);
UnityEngine.Object.DestroyImmediate(model);
AssetDatabase.AddObjectToAsset(avatar, path);
AssetDatabase.SaveAssets();
AssetDatabase.ImportAsset(path);
animator.avatar = AssetDatabase.LoadAssetAtPath<Avatar>(path);
animator.runtimeAnimatorController = controller;
animator.applyRootMotion = true; // Enable this if the clips should move the object in the match.
```

Save the gameplay object in your scene or prefab. If you recreate the model, assign the Avatar again before saving.

A constant position curve on `Arm` can set the length of a clip that only needs to send events.

### Make a clip in an editor script

Save a standalone `.anim` clip as an asset before you set its events. In an `Editor` folder, with `using UnityEditor;` and `using UnityEngine;`, set the full event list. This replaces any markers the clip already had:

```csharp
AnimationUtility.SetAnimationEvents(clip, new[] {
    new AnimationEvent { time = 0.25f, functionName = "SwingHit" }
});
EditorUtility.SetDirty(clip);
AssetDatabase.SaveAssets();
```

To check it, load the clip in a fresh editor process with `AssetDatabase.LoadAssetAtPath<AnimationClip>("Assets/Swing.anim")`. Look in `clip.events` for the expected function and time.

If the build says nothing sends the event, check the saved clip and the controller's motion first.
{% endtab %}
{% endtabs %}

## Next

* [Events](../simulated-code/events.md): what else can hear a clip event.
* [Pause, slow motion and the match clock](../simulated-code/time-scale.md): how time scale affects the match.
* [Showing the match on screen](../simulated-code/views.md): animation that is only for looks.
