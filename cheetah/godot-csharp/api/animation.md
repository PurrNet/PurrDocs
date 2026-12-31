---
description: "API reference of Cheetah for Godot C#. Animations that are part of the match."
---

# Animation

To learn how to use this, read [Animation that affects gameplay](../../world/animation.md).

## PurrAnimator

`class PurrAnimator : Node`

The match's animator, the same on every machine. In simulated code, take it as a parameter (`[Simulate] void Drive(PurrAnimator anim)`) or use `GetComponent<PurrAnimator>()`. This machine's own code (`_Process`, a `[View]`) reads what the match shows this frame. What it would change (`SetFloat`, `Play`, `speed`) stays as the match has it, with an error that says so.

| Property | What it is |
|---|---|
| `NodePath AnimationTree` | The `Godot.AnimationTree` to use. It needs an `Godot.AnimationNodeStateMachine`. Leave it empty to use a child or sibling `Godot.AnimationTree`. |
| `bool applyRootMotion` | Moves the node by the animation's own movement. |
| `float speed` | How fast the animator plays. 1 is normal, 0 stops it. |
| `string[] Triggers` | Parameters to treat as triggers, which reset when a transition uses them. Parameters passed to `PurrAnimator.SetTrigger` are added automatically. |
| `string[] BlendParameters` | Maps BlendSpace1D/BlendSpace2D states to parameters, e.g. "State=param" or "State=paramX,paramY". |
| `bool isInitialized` | Whether the match shows this node, with its animator. |
| `int layerCount` | How many layers it has. |
| `int parameterCount` | How many parameters it has. |

| Method | What it does |
|---|---|
| `static int StringToHash(string name)` | The number for a name, which every method here also takes. Keep it in a `static readonly` field instead of passing the name each tick. |
| `float GetFloat(string name)`<br>`float GetFloat(int id)` | A float parameter's value, or 0 if there is none by that name. |
| `bool GetBool(string name)`<br>`bool GetBool(int id)` | A bool parameter's value, or false if there is none by that name. |
| `int GetInteger(string name)`<br>`int GetInteger(int id)` | An int parameter's value, or 0 if there is none by that name. |
| `void SetFloat(string name, float value)`<br>`void SetFloat(int id, float value)` | Sets a float parameter. Simulated code only. |
| `void SetFloat(string name, float value, float dampTime, float deltaTime)`<br>`void SetFloat(int id, float value, float dampTime, float deltaTime)` | Moves a float parameter smoothly toward a value, in about `dampTime` seconds. Call it every tick, with [`Match.DeltaTime`](match.md#match). Simulated code only. |
| `void SetBool(string name, bool value)`<br>`void SetBool(int id, bool value)` | Sets a bool parameter. Simulated code only. |
| `void SetInteger(string name, int value)`<br>`void SetInteger(int id, int value)` | Sets an int parameter. Simulated code only. |
| `void SetTrigger(string name)`<br>`void SetTrigger(int id)` | Sets a trigger, which stays on until a transition uses it. Simulated code only. |
| `void ResetTrigger(string name)`<br>`void ResetTrigger(int id)` | Turns a trigger off before a transition uses it. Simulated code only. |
| `string GetLayerName(int layerIndex)` | A layer's name. |
| `int GetLayerIndex(string layerName)` | A layer's index, or -1 if there is none by that name. |
| `float GetLayerWeight(int layerIndex)` | How much a layer shows, from 0 to 1. |
| `void SetLayerWeight(int layerIndex, float weight)` | Sets how much a layer shows, from 0 to 1. Simulated code only. |
| `AnimatorStateInfo GetCurrentAnimatorStateInfo(int layerIndex = 0)` | The state a layer is in. |
| `AnimatorStateInfo GetNextAnimatorStateInfo(int layerIndex = 0)` | The state a layer is changing to. Empty when it isn't changing. |
| `AnimatorTransitionInfo GetAnimatorTransitionInfo(int layerIndex = 0)` | The transition a layer is in. Empty when it isn't in one. |
| `bool IsInTransition(int layerIndex = 0)` | Whether a layer is changing from one state to another. |
| `bool HasState(int layerIndex, int stateID)` | Whether a layer has the state with this hash. |
| `void Play(string stateName, int layer = -1, float normalizedTime = -Infinity)`<br>`void Play(int stateNameHash, int layer = -1, float normalizedTime = -Infinity)` | Goes to a state right away. `normalizedTime` is where to start in it, from 0 to 1. Simulated code only. |
| `void PlayInFixedTime(string stateName, int layer = -1, float fixedTime = -Infinity)`<br>`void PlayInFixedTime(int stateNameHash, int layer = -1, float fixedTime = -Infinity)` | Goes to a state right away. `fixedTime` is where to start in it, in seconds. Simulated code only. |
| `void CrossFade(string stateName, float normalizedTransitionDuration, int layer = -1, float normalizedTimeOffset = -Infinity, float normalizedTransitionTime = 0)`<br>`void CrossFade(int stateHashName, float normalizedTransitionDuration, int layer = -1, float normalizedTimeOffset = -Infinity, float normalizedTransitionTime = 0)` | Blends to a state. The time it takes is a part of the current state's length: 0.25 is a quarter of it. Simulated code only. |
| `void CrossFadeInFixedTime(string stateName, float fixedTransitionDuration, int layer = -1, float fixedTimeOffset = 0, float normalizedTransitionTime = 0)`<br>`void CrossFadeInFixedTime(int stateHashName, float fixedTransitionDuration, int layer = -1, float fixedTimeOffset = 0, float normalizedTransitionTime = 0)` | Blends to a state in this many seconds. Simulated code only. |
| `void Rebind()` | Puts the animator back to its first states and its parameters to their defaults. Simulated code only. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `void SetIKPosition(string bone, Vector3 position)` | Has the match put a bone at a place in the world, by turning it and the two bones above it: a hand or a foot, by its name in the `Skeleton3D`. Give it a weight too, with `PurrAnimator.SetIKPositionWeight`. |
| `void SetIKPositionWeight(string bone, float weight)` | How far the bone goes to its place, from 0 (where the animation has it) to 1. |
| `void SetIKRotation(string bone, Quaternion rotation)` | Turns the bone to a rotation in the world. Give it a weight too, with `PurrAnimator.SetIKRotationWeight`. |
| `void SetIKRotationWeight(string bone, float weight)` | How far the bone turns to its rotation, from 0 (as the animation has it) to 1. |
| `void SetIKHintPosition(string bone, Vector3 position)` | Where in the world the limb's elbow or knee points. `bone` is the limb's end, as in `PurrAnimator.SetIKPosition`. |
| `void SetIKHintPositionWeight(string bone, float weight)` | How far the elbow or knee turns to its hint, from 0 to 1. |
| `void SetLookAtPosition(Vector3 position)` | Has the head look at a place in the world. Give it a weight too, with `PurrAnimator.SetLookAtWeight`. |
| `void SetLookAtWeight(float weight, float bodyWeight, float headWeight, float eyesWeight, float clampWeight)` | How far the head turns to look, and how much of it the body, the head and the eyes take, each from 0 to 1. `clampWeight` is how much of a half turn it never makes. |
| `void SetLookAtWeight(float weight)` | How far the head turns to look, from 0 to 1. |
| `void SetLookAtWeight(float weight, float bodyWeight)` | How far the head turns to look, and how much of it the body takes, each from 0 to 1. |
| `void SetLookAtWeight(float weight, float bodyWeight, float headWeight)` | How far the head turns to look, and how much of it the body and the head take, each from 0 to 1. |
| `void SetLookAtWeight(float weight, float bodyWeight, float headWeight, float eyesWeight)` | How far the head turns to look, and how much of it the body, the head and the eyes take, each from 0 to 1. |
| `void SetLookAtHead(string bone)` | The bone that looks, on a skeleton whose head isn't named `Head`. It looks along its skeleton's +Z. |
{% endversion %}

## AnimatorStateInfo

`struct AnimatorStateInfo`

A layer's current or next state on a [`PurrAnimator`](#purranimator).

| Property | What it is |
|---|---|
| `int fullPathHash` | The hash of the state's whole name, with its layer. |
| `int nameHash` | The same as `fullPathHash`. |
| `int shortNameHash` | The hash of the state's name, without its layer. |
| `float normalizedTime` | How far it has played: 0.5 is half way, and 1.5 is half way through the second loop. |
| `float length` | How long the state lasts, in seconds. |
| `float speed` | The state's own speed. 1 is normal. |
| `float speedMultiplier` | What a parameter multiplies the state's speed by. 1 if none does. |
| `int tagHash` | The hash of the state's tag. |
| `bool loop` | Whether the state starts over at its end. |

| Method | What it does |
|---|---|
| `bool IsName(string name)` | Whether this is the state's name, with or without its layer. |
| `bool IsTag(string tag)` | Whether this is the state's tag. |

## AnimatorTransitionInfo

`struct AnimatorTransitionInfo`

An active transition on a [`PurrAnimator`](#purranimator).

| Property | What it is |
|---|---|
| `int userNameHash` | The hash of the transition's name. |
| `float normalizedTime` | How far the transition is, from 0 to 1. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `float duration` | How long it takes, in seconds. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool anyState` | Whether it can start from any state. |

| Method | What it does |
|---|---|
| `bool IsUserName(string name)` | Whether this is the transition's name. |
