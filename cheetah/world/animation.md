---
description: Run an animation state machine inside the match with PurrAnimator, so hits, bones, root motion and clip events agree on every machine.
---

# Animation the match depends on

Most animation is only for looks. A run cycle or an idle sway doesn't change the outcome of the match, so play it from
this machine's code with your engine's own animation system, exactly as you always have (see
[What only this machine shows](../simulated-code/views.md)).

Sometimes, though, the match depends on the animation: a sword that hits on a certain frame, a hand bone that carries a
hitbox, a step that moves the character forward. Those need `PurrAnimator`. It runs the animation state machine inside
the match, so it is rolled back and replayed with everything else, it follows the match's time scale, and the bones you
see on screen follow the match's pose.

## Setting it up

{% tabs %}
{% tab title="Unity" %}
1. Select the model (`.fbx` or `.dae`) in the Project window. Under **Rig**, choose **Generic** or **Humanoid**, set
   **Avatar Definition** to **Create From This Model**, then click **Apply**. Expand the model and check that it has an
   Avatar.
2. On the model instance, replace Unity's `Animator` with `PurrAnimator` (right-click > **Make Simulated**). Put the
   simulated script that drives it on the same GameObject. Assign the model's Avatar and your Animator Controller.
3. For a fighter you spawn from a prefab field, if saving the instance directly would make a Prefab Variant, use
   **Unpack Completely** on it first and then save it as a regular prefab. Keep the Avatar reference pointing to the
   model.

### Where the Avatar comes from

The exporter samples the bone hierarchy from the Avatar's asset. That has two consequences:

- A loose Avatar has no hierarchy, so it can't be used.
- An Avatar stored inside the gameplay prefab itself is a local reference the bake can't follow.

For a rig made in the editor, save the bone hierarchy as a **separate model prefab**, add the Avatar made by
`AvatarBuilder.BuildGenericAvatar` to it with `AssetDatabase.AddObjectToAsset`, then save and reimport it. Assign that
prefab's Avatar to the fighter.

### A simple model made in code

For a clip that only sets timing, you can make a simple model without an FBX. In an editor script, start with a
temporary GameObject called `model` with a child named `Arm`, an Animator Controller called `controller`, and a
separate gameplay object with a `PurrNet.Cheetah.PurrAnimator` called `animator`. Use a new asset path, and import
`UnityEditor` and `UnityEngine`.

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

In the Inspector, the same setting is **Apply Root Motion**. Leave it off for in-place playback. Save the gameplay
object in your scene or prefab. A constant position curve on `Arm` can set the length of a clip that only needs to send
events. If you recreate the model, assign the Avatar again before saving.

### Clip paths

For Generic clips, each Transform path is read from the imported model's root. For example, `Pelvis/Hand` needs a child
named `Pelvis` with a child named `Hand`. If the importer made `Pelvis` the root, the path is now just `Hand`.

Every Transform path a clip animates must exist, even if other bones move correctly. The empty path targets the root.
For example, an editor script can animate forward travel on a Generic clip with
`clip.SetCurve("", typeof(Transform), "m_LocalPosition.z", zCurve);`.

Rigs can share a clip when each one has all the paths the clip animates. If a path is missing, choose the matching
Avatar, keep the original hierarchy on import, or update the clip's paths. Humanoid muscle animation uses Unity's Avatar
mapping.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Under your simulated node, add an `AnimationPlayer`, an `AnimationTree` and a `PurrAnimator`, all as direct
   children. Add the `Skeleton3D` there too if the bones matter. `PurrAnimator` is a node from the addon, listed in the
   **Add Child Node** dialog.
2. Build the states in the `AnimationTree` as a state machine (`AnimationNodeStateMachine`), with 1D blend spaces if
   you need them. A state named `Any` holds the transitions that can start from every state.
3. Transitions can use advance conditions, advance expressions and **Switch Mode: At End**.
4. In the `PurrAnimator`'s Inspector, **Blend Parameters** names the parameter each blend space reads (`{"Move":
   "Speed"}` means the `Move` state blends by `Speed`). **Triggers** lists the parameters that reset once a transition
   uses them. The ones your code sets with a trigger call are added for you.

Godot's own playback is turned off for these nodes, and the bones follow the match.
{% endtab %}
{% tab title="Three.js" %}
Write the state machine in code with `AnimatorController.define`, and give the entity a `PurrAnimator` that uses it. A
state's clip can come from a `.glb` or `.gltf` file (`clips: "./knight.glb"` on the controller, `clip: "Swing"` on the
state), and the bones of the Three.js model follow the match.

The full controller for the example below is in the next section.
{% endtab %}
{% endtabs %}

## Driving it from simulated code

Set the animator's parameters and read its state from simulated code, just as you would with the engine's own
animator. This automaton walks according to its speed, swings when a player asks, and counts the hits its swing lands:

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

Take `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method, or get it with `GetComponent<PurrAnimator>()`
(or keep it in a field set in `Awake()`). Its members are those of Unity's `Animator`: `SetFloat`, `SetBool`,
`SetInteger`, `SetTrigger`, `ResetTrigger`, `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo`,
`GetAnimatorTransitionInfo`, `IsInTransition`, `Play`, `CrossFade` and the layer weights.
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

Read the child with `@onready var anim: PurrAnimator = $PurrAnimator`, or take an `anim: PurrAnimator` parameter in a
`SimulatedSystem` function. It has `set_float`, `set_bool`, `set_integer`, `set_trigger`, `reset_trigger`,
`get_current_state_info`, `get_next_state_info`, `get_transition_info`, `is_in_transition`, `play`, `cross_fade` and
the layer weights.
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

Take `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method, or keep it in a field set with
`GetNode<PurrAnimator>("PurrAnimator")` when the node spawns. It has `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`,
`ResetTrigger`, `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo`, `GetAnimatorTransitionInfo`,
`IsInTransition`, `Play`, `CrossFade` and the layer weights.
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

Take `PurrAnimator` as a parameter of a `@simulate`, `@on` or `@command` method, and spawn the entity with
`AutomatonEntity.spawn({ automaton: {} })`. It has `setFloat`, `setBool`, `setInteger`, `setTrigger`, `resetTrigger`,
`getCurrentStateInfo`, `getNextStateInfo`, `getTransitionInfo`, `isInTransition`, `play`, `crossFade` and the layer
weights.
{% endtab %}
{% endtabs %}

The swing is a [command](../simulated-code/commands.md), so a button on a player's machine can ask for it, and the hit
is a match [event](../simulated-code/events.md) sent by the clip, as the next section explains.

## Clip events

A clip event sends a match event at a chosen moment of an animation, on every machine, when the match's animation
crosses that moment. Use it for the frame a blade connects, a footstep that matters, or the instant a projectile
leaves the hand.

{% tabs %}
{% tab title="Unity" %}
Add an `AnimationEvent` to a clip whose **Function** is the name of a `public struct MyEvent : IEvent`. The
`[On<MyEvent>]` methods on that object run when the match crosses the event's time. The event's float, int and string
go into the struct's one field of each kind.
{% endtab %}
{% tab title="Godot" %}
A **Call Method** track key that names one of your script's signals emits that signal in the match, so
`Simulated.on(swing_hit, _on_swing_hit)` runs at that frame on every machine.
{% endtab %}
{% tab title="Godot C#" %}
A **Call Method** track key that names one of your `IEvent` structs sends it in the match, so its `[On<T>]` methods run
at that frame on every machine.
{% endtab %}
{% tab title="Three.js" %}
Each entry of a state's `events` names a `MatchEvent` class and a `time` in seconds into the state. The event's `@on`
methods on that entity run when the match crosses that time. An event can also carry a `float`, an `int` and a
`string`.
{% endtab %}
{% endtabs %}

### When exactly an event fires

During forward playback, each step includes its ending time. It includes its starting time only when the state is
entered. On a looping clip, time zero and the clip's end are the same point, so an event at either one fires on entry at
zero and again on each wrap. Put it at only one end so it isn't sent twice.

Playback carries rounding forward, so the small error from adding one tick doesn't build up loop after loop. Events,
poses and root motion all use the same playback time. At 60 ticks per second, a marker halfway through a one-second loop
at normal speed fires on the 30th step, then every 60 steps after that.

Changing the speed, blending or interrupting a state can change when a marker fires. For a beat that must keep going
regardless of the animation, schedule it by match tick instead (see
[Waiting in the match's time](../simulated-code/waiting-and-timers.md)).

{% tabs %}
{% tab title="Unity" %}
### Worked timing examples

For the example above, add a trigger named `swing` and an Idle to Swing transition conditioned on it. Turn off **Has
Exit Time**, set the duration and the offset to zero, and put `SwingHit` at 0.25 seconds on a half-second Swing clip. At
normal speed and 40 ticks per second, if `Drive` sets the trigger before the animator steps on tick 30, Swing starts at
time zero on tick 30 and `OnSwingHit` runs on tick 40. If another system queues the swing after `Drive`, the trigger
waits until tick 31 and the hit lands on tick 41.

A direct `CrossFade` before the animator steps can advance the destination state on that same tick. For example, at
60 Hz with normal speed and a zero start offset, a marker at 0.25 seconds needs 15 steps. If the fade starts on tick 30,
that tick counts as step one and the marker fires on tick 44. A zero-duration trigger transition selected on tick 30
starts at time zero and reaches the same marker on tick 45. On a looping clip with markers at both ends, the time-zero
marker is delivered first when both fire on the same tick.

A trigger set inside a clip event handler has to wait for the next animator step. For example, take an Any State
transition with **Can Transition To Self** enabled, zero duration and zero offset. If a marker on tick 26 triggers the
same clip, the clip restarts at time zero on tick 27. A marker that takes 24 steps to reach then fires again on tick
51. A zero-duration transition replaces the outgoing clip before the animator collects events, so the old clip's
remaining markers are skipped.

That zero duration applies once the transition starts. During an active blend, the animator skips Any State
transitions. If you need to cancel the blend at once, call `anim.Play("Idle", 0, 0f)` on the simulated animator before
it steps. This starts Idle on layer 0 at time zero. Test the cut both before and after the marker, to check that an
action already triggered stays counted.

To check a triggered clip's timing, record `Match.tick` at `SetTrigger` and in the handler, and assert the difference
for your clip.

### Clips made by an editor script

For a standalone `.anim` clip created by an editor script, save the clip as an asset before setting its events. In an
`Editor` folder, with `using UnityEditor;` and `using UnityEngine;`, set the full event list. This replaces any markers
the clip already had.

```csharp
AnimationUtility.SetAnimationEvents(clip, new[] {
    new AnimationEvent { time = 0.25f, functionName = "SwingHit" }
});
EditorUtility.SetDirty(clip);
AssetDatabase.SaveAssets();
```

In a fresh editor process, load it with `AssetDatabase.LoadAssetAtPath<AnimationClip>("Assets/Swing.anim")` and check
`clip.events` for the expected function and time. If the build says nothing sends the event, check the saved clip and
the controller's motion first.

### Testing a clip event

In a [PlayMode test](../testing/README.md), wait for the handler's counter with a timeout. For example, with `fighter`
bound to the `Automaton` above in a running local match, use this inside a `[UnityTest]` coroutine with NUnit
assertions:

```csharp
var before = fighter.swingHits;
fighter.Swing();
var deadline = UnityEngine.Time.realtimeSinceStartup + 5f;
while (fighter.swingHits == before && UnityEngine.Time.realtimeSinceStartup < deadline)
    yield return null;
Assert.AreEqual(before + 1, fighter.swingHits);
```
{% endtab %}
{% endtabs %}

## Bones and time

- **Bones.** The model's bones are placed from the match's pose every frame, so what a player sees is what the match's
  hitboxes saw, rollbacks included.
- **Time.** `PurrAnimator` advances by the match's scaled tick length, so pausing the match (a time scale of `0`)
  freezes animations and clip events on every machine. See
  [The match clock, pausing and slow motion](../simulated-code/time-scale.md).
