---
description: Look up the calls of PurrAnimator, when exactly a clip event runs, and how to make rigs and clips in editor scripts.
---

# More about animation

Start with [Animation that affects gameplay](../animation.md). This page is for looking things up.

## Calls

{% tabs %}
{% tab title="Unity" %}
| Call | What it does |
|---|---|
| `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`, `ResetTrigger` | Set a parameter |
| `Play`, `CrossFade` | Change the state yourself |
| `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo` | Read the state, such as `.IsName("Idle")` |
| `IsInTransition`, `GetAnimatorTransitionInfo` | Read the transition |
| `SetLayerWeight`, `GetLayerWeight` | Change or read a layer |

Take the `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method, keep it in a field, or call `GetComponent<PurrAnimator>()`. To search the children too, call `GetComponentInChildren<PurrAnimator>()`.
{% endtab %}
{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `set_float`, `set_bool`, `set_integer`, `set_trigger`, `reset_trigger` | Set a parameter |
| `play`, `cross_fade` | Change the state yourself |
| `get_current_state_info`, `get_next_state_info` | Read the state, such as `.is_name("Idle")` |
| `is_in_transition`, `get_transition_info` | Read the transition |
| `set_layer_weight`, `get_layer_weight` | Change or read a layer |

Get it with `@onready var anim: PurrAnimator = $PurrAnimator`.
{% endtab %}
{% tab title="Godot C#" %}
| Call | What it does |
|---|---|
| `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`, `ResetTrigger` | Set a parameter |
| `Play`, `CrossFade` | Change the state yourself |
| `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo` | Read the state, such as `.IsName("Idle")` |
| `IsInTransition`, `GetAnimatorTransitionInfo` | Read the transition |
| `SetLayerWeight`, `GetLayerWeight` | Change or read a layer |

Take the `PurrAnimator` as a parameter of a `[Simulate]` or `[On<T>]` method, or keep it in a field that you set with `GetNode<PurrAnimator>("PurrAnimator")` when the node spawns.
{% endtab %}
{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `setFloat`, `setBool`, `setInteger`, `setTrigger`, `resetTrigger` | Set a parameter |
| `play`, `crossFade` | Change the state yourself |
| `getCurrentStateInfo`, `getNextStateInfo` | Read the state, such as `.isName("Idle")` |
| `isInTransition`, `getTransitionInfo` | Read the transition |
| `setLayerWeight`, `getLayerWeight` | Change or read a layer |

Take the `PurrAnimator` as a parameter of a `@simulate`, `@on` or `@command` method.
{% endtab %}
{% tab title="Unreal" %}
| Call | What it does |
|---|---|
| `SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`, `ResetTrigger` | Set a variable of the Animation Blueprint. `SetInteger` works for an enum too |
| `Play`, `CrossFade` | Change the state yourself |
| `GetCurrentAnimatorStateInfo`, `GetNextAnimatorStateInfo` | Read the state, such as `.IsName(TEXT("Idle"))` |
| `IsInTransition`, `GetAnimatorTransitionInfo` | Read the transition |
| `SetLayerWeight`, `GetLayerWeight` | Change or read a layer |
| `GetSocketLocation`, `GetSocketRotation`, `GetSocketTransform` | Read [where a bone is](bones.md) |
| `SetApplyRootMotion` | Turn root motion on or off while the game runs |

In a simulated graph, they are the nodes under **Cheetah > Animator**.
{% endtab %}
{% endtabs %}

## Read it from a HUD or a sound

{% tabs %}
{% tab title="Unity / Godot / Three.js / Unreal" %}
Ordinary scripts and views can call the same functions to read the animator. They can't change it. Send a [command](../../simulated-code/commands.md) for that.
{% endtab %}
{% tab title="Godot C#" %}
An ordinary script reads the scene's node by its GDScript names: `GetNode("Hero/PurrAnimator").Call("get_float", "speed")`. It can't change the animator. Send a [command](../../simulated-code/commands.md) for that.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Transitions in the AnimationTree

* **From any state:** put the transition on a state named `Any`.
* **With a condition:** use an advance condition, or an advance expression that compares parameters, such as `speed > 2 and not crouched`. For anything else, work it out in your script and set a parameter.
* **At the end of an animation:** use **Switch Mode: At End**. A looping animation also needs **Break Loop At End**.
* **Advance Mode** must be **Auto**. The match has no `travel()`. To change the state from code, use `play` or `cross_fade`.
* **A 2D blend space** reads two parameters, across and then up: `{"Strafe": "x,y"}`.
* **Triggers** in the Inspector lists parameters that reset once a transition uses them. The ones that your code sets as a trigger are added for you.

## Move the character by its animation

In 3D, choose the root bone's track in the `AnimationTree`'s **Root Motion > Track**, and turn on the `PurrAnimator`'s **Apply Root Motion**. A `CharacterBody3D` still stops at floors and walls.
{% endtab %}
{% tab title="Unreal" %}
## Notifies

* **A notify class with fields** fills the event's fields with the same names.
* **A notify state** sends the event when it starts.
* **Any other notify,** such as **Play Sound**, runs on this machine only.

## Not in the match

Motion Matching and Linked Anim Layers aren't in the match. A node or a transition rule that the match can't play gives an error on that node, which says what to use instead.
{% endtab %}
{% endtabs %}

## When exactly a clip event runs

The animator moves forward once per *tick*, a fixed step of the match's time. At 60 ticks per second, an event 0.25 seconds into a clip runs on the 15th step.

* **Don't put an event at both ends of a looping clip.** The start and the end are the same moment, so it would run twice.
* **A transition with no duration skips the rest of the old clip,** and its events.
* **Speed, blending and interruptions change the timing.** For a beat that never moves, use a [timer](../../simulated-code/waiting-and-timers.md).
* **A trigger that you set after the animator's step** waits for the next tick. The same is true for a trigger set in a clip event's own method.

{% tabs %}
{% tab title="Unity" %}
* **During a blend, Any State transitions wait.** To stop the blend, call `anim.Play("Idle", 0, 0f)`.
* **An `AnimationEvent` whose Function isn't one of your events is ignored,** such as the `FootStep` of a bought animation.

## Fix a rig that doesn't move

* **The Avatar must be part of the model's asset.** An Avatar that is a loose file, or that is saved inside the gameplay prefab, has no bones to read.
* **Generic clips name each bone by its path,** from the model's root. If the importer changed the root, `Pelvis/Hand` can become `Hand`. Choose the matching Avatar, or keep the original hierarchy when you import.
* **If saving your character makes a Prefab Variant,** use **Unpack Completely** first.

## Make a rig in an editor script

Save the bones as a prefab of their own, and add the Avatar to that asset. Here `model` is a GameObject with the bones, and `animator` is the `PurrAnimator` of your character:

```csharp
const string path = "Assets/KnightRig.prefab";
var avatar = AvatarBuilder.BuildGenericAvatar(model, "");
avatar.name = "KnightAvatar";
PrefabUtility.SaveAsPrefabAsset(model, path);
AssetDatabase.AddObjectToAsset(avatar, path);
AssetDatabase.SaveAssets();
AssetDatabase.ImportAsset(path);
animator.avatar = AssetDatabase.LoadAssetAtPath<Avatar>(path);
```

To add an event to a clip, save the clip as an asset first. This replaces the events it had:

```csharp
AnimationUtility.SetAnimationEvents(clip, new[] {
    new AnimationEvent { time = 0.25f, functionName = "SwingHit" }
});
EditorUtility.SetDirty(clip);
AssetDatabase.SaveAssets();
```

## Test a clip event

In a [PlayMode test](../../testing/README.md), wait for the event with a timeout:

```csharp
var before = knight.hits;
knight.Swing();
var deadline = Time.realtimeSinceStartup + 5;
while (knight.hits == before && Time.realtimeSinceStartup < deadline)
    yield return null;
Assert.AreEqual(before + 1, knight.hits);
```
{% endtab %}
{% endtabs %}

## Next

* [Bones and hitboxes](bones.md): put a hitbox on a hand, or make it reach for a ledge.
* [Pause and slow motion](../../simulated-code/time-scale.md): how animations pause.
