---
description: "API reference of Cheetah for the web. Animations that are part of the match."
---

# Animation

To learn how to use this, read [Animation that affects gameplay](../../world/animation.md).

## PurrAnimator

`class PurrAnimator`

Deterministic match animator (`Animator.Animated`).

| Property | What it is |
|---|---|
| `controller: AnimatorController \| undefined` | The controller it plays. |
| `applyRootMotion: boolean` | Moves the entity by the animation's own movement. |
| `speed: f32` | How fast the animator plays. 1 is normal, 0 stops it. |
| `layerCount: i32` | How many layers it has. |
| `parameterCount: i32` | How many parameters it has. |
| `isInitialized: boolean` | Whether it is ready to be used. |

| Method | What it does |
|---|---|
| `static stringToHash(name: string): i32` | CRC-32 hash matching Unity's `Animator.StringToHash` and `packages/animator`. |
| `getFloat(param: string \| i32): f32` | A float parameter's value. Only in simulated code. |
| `getBool(param: string \| i32): boolean` | A bool parameter's value. Only in simulated code. |
| `getInteger(param: string \| i32): i32` | An int parameter's value. Only in simulated code. |
| `setFloat(param: string \| i32, value: f32, dampTime?: f32, deltaTime?: f32): void` | Sets a float parameter. With a damp time it moves there smoothly, in about that many seconds: call it every tick, with [`Match.deltaTime`](match.md#match). Only in simulated code. |
| `setBool(param: string \| i32, value: boolean): void` | Sets a bool parameter. Only in simulated code. |
| `setInteger(param: string \| i32, value: i32): void` | Sets an int parameter. Only in simulated code. |
| `setTrigger(param: string \| i32): void` | Sets a trigger, which stays on until a transition uses it. Only in simulated code. |
| `resetTrigger(param: string \| i32): void` | Turns a trigger off before a transition uses it. Only in simulated code. |
| `getLayerWeight(layer: i32): f32` | How much a layer shows, from 0 to 1. Only in simulated code. |
| `setLayerWeight(layer: i32, weight: f32): void` | Sets how much a layer shows, from 0 to 1. Only in simulated code. |
| `getLayerIndex(name: string): i32` | A layer's index, or -1 if there is none by that name. Only in simulated code. |
| `getCurrentStateInfo(layer?: i32): AnimatorStateInfo` | The state a layer is in. Only in simulated code. |
| `getNextStateInfo(layer?: i32): AnimatorStateInfo` | The state a layer is changing to. Empty when it isn't changing. Only in simulated code. |
| `getTransitionInfo(layer?: i32): AnimatorTransitionInfo` | The transition a layer is in. Empty when it isn't in one. Only in simulated code. |
| `isInTransition(layer?: i32): boolean` | Whether a layer is changing from one state to another. Only in simulated code. |
| `hasState(layer: i32, state: string \| i32): boolean` | Whether a layer has a state by that name. Only in simulated code. |
| `play(state: string \| i32, layer?: i32, normalizedTime?: f32): void` | Goes to a state right away, with no blend. A normalized time of 0.5 starts it half way through. Only in simulated code. |
| `crossFade(state: string \| i32, duration: f32, layer?: i32, normalizedOffset?: f32): void` | Blends to a state. The duration is a part of the current state's length: 0.25 is a quarter of it. Only in simulated code. |
| `crossFadeInFixedTime(state: string \| i32, duration: f32, layer?: i32, normalizedOffset?: f32): void` | Blends to a state over this many seconds. Only in simulated code. |
| `rebind(): void` | Starts the animator over: every layer in its first state, every parameter as it was defined. Only in simulated code. |

## PurrAnimatorOptions

`interface PurrAnimatorOptions`

What `new PurrAnimator()` takes.

| Property | What it is |
|---|---|
| `controller?: AnimatorController \| undefined` | Controller defined with `AnimatorController.define({ ... })`. |
| `applyRootMotion?: boolean` | Whether root motion is applied (default `false`). |
| `speed?: f32` | Playback speed multiplier (default `1`). |

## AnimatorBlend1DChildDef

`interface AnimatorBlend1DChildDef`

One of the clips a 1D blend tree blends.

| Property | What it is |
|---|---|
| `threshold: f32` | Parameter threshold where this child has full weight. |
| `clip?: string` | Optional clip name when paired with a `.glb`/`.gltf` clip source. |
| `duration?: f32` | Duration in seconds (default `1`, or sampled from GLB clip). |
| `loop?: boolean` | Whether this child clip loops (default `true`). |
| `speed?: f32` | Playback time scale multiplier (default `1`). |
| `events?: readonly AnimatorClipEventDef[]` | Clip events fired when playback crosses their timestamps. |

## AnimatorBlend1DDef

`interface AnimatorBlend1DDef`

Clips blended by one parameter, like walk and run by a speed.

| Property | What it is |
|---|---|
| `parameter: string` | Name of a declared float parameter driving the 1D blend tree. |
| `children: readonly AnimatorBlend1DChildDef[]` | Children blended by `parameter` (sorted ascending by `threshold`). |

## AnimatorClipEventDef

`interface AnimatorClipEventDef`

An event sent when a state or a clip has played this far.

| Property | What it is |
|---|---|
| `time: f32` | Seconds into the state/clip when the event fires. |
| `event: abstract new (...args: never[]) => unknown` | MatchEvent class to dispatch when this time is crossed. |
| `float?: f32` | A number for the event's float field. |
| `int?: i32` | A whole number for the event's int field. |
| `string?: string` | A text for the event's string field. |

## AnimatorConditionDef

`type AnimatorConditionDef = | string | readonly [string, AnimatorConditionOp, f32 | i32 | boolean]`

Condition clause: `"triggerOrBool"`, `"!bool"`, or `["param", op, value]`.

## AnimatorConditionOp

`type AnimatorConditionOp = ">" | ">=" | "<" | "<=" | "==" | "!="`

How a condition compares a parameter with its value.

## AnimatorController

`class AnimatorController`

Deterministic animator controller baked at build time by `@purrnet/vite` into `Animator.Controller`.

| Property | What it is |
|---|---|
| `definition: AnimatorControllerDef` | What it was defined with. |

| Method | What it does |
|---|---|
| `static define(definition: AnimatorControllerDef): AnimatorController` | Declares a deterministic state machine controller to pass into `new PurrAnimator({ controller })`. |

## AnimatorControllerDef

`interface AnimatorControllerDef`

What [`AnimatorController.define`](#animatorcontroller) takes: the parameters and the layers.

| Property | What it is |
|---|---|
| `clips?: string` | Optional path to a `.glb`/`.gltf` file supplying clip tracks. |
| `params?: Readonly<Record<string, AnimatorParamDef>>` | Declared animator parameters keyed by name. |
| `layers: readonly AnimatorLayerDef[]` | Animator layers (at least one). |

## AnimatorLayerDef

`interface AnimatorLayerDef`

A layer: its states and the transitions between them.

| Property | What it is |
|---|---|
| `name?: string` | Layer name (default `"Base"` for layer 0, or `"LayerN"`). |
| `weight?: f32` | Layer weight (default `1` for base layer, `1` for additional layers unless specified). |
| `blending?: "override" \| "additive"` | Blending mode: `"override"` (default) or `"additive"`. |
| `initial?: string` | Default initial state name (defaults to the first state in `states`). |
| `states: Readonly<Record<string, AnimatorStateDef>>` | States in this layer, keyed by state name. |
| `transitions?: readonly AnimatorTransitionDef[]` | Transitions between states (or from `"*"` for Any State). |

## AnimatorParamDef

```ts
type AnimatorParamDef = | AnimatorParamKind | { readonly type: AnimatorParamKind; readonly default?: f32 | i32 | boolean; }
```

A parameter: what it holds, or that with the value it starts with.

## AnimatorParamKind

`type AnimatorParamKind = "float" | "int" | "bool" | "trigger"`

What a parameter holds. A trigger is a bool that turns off when a transition uses it.

## AnimatorStateDef

`interface AnimatorStateDef`

A state of a layer: what it plays, how fast, and whether it loops.

| Property | What it is |
|---|---|
| `duration?: f32` | Duration in seconds (default `1`). |
| `loop?: boolean` | Whether the state loops (default `false`). |
| `speed?: f32` | Playback speed multiplier (default `1`). |
| `tag?: string` | Optional tag tested by `stateInfo.isTag(...)`. |
| `clip?: string` | Optional clip name when paired with a `.glb`/`.gltf` clip source. |
| `events?: readonly AnimatorClipEventDef[]` | Clip events fired when playback crosses their timestamps. |
| `blend1D?: AnimatorBlend1DDef` | Optional 1D blend tree driving this state's motion instead of a single clip. |

## AnimatorStateInfo

`interface AnimatorStateInfo`

Snapshot of a layer's current or next state on a [`PurrAnimator`](#purranimator) (`Animator.StateInfo`).

| Property | What it is |
|---|---|
| `fullPathHash: i32` | The hash of the state's name with its layer's, like `Base.Run`. |
| `shortNameHash: i32` | The hash of the state's name, without its layer. |
| `normalizedTime: f32` | How far it has played: 0.5 is half way, and 1.5 is half way through the second loop. |
| `length: f32` | How long the state lasts, in seconds. |
| `speed: f32` | The state's own speed. 1 is normal. |
| `speedMultiplier: f32` | What a parameter multiplies the state's speed by. 1 if none does. |
| `tagHash: i32` | The hash of the state's tag. |
| `loop: boolean` | Whether the state starts over at its end. |

| Method | What it does |
|---|---|
| `isName(name: string): boolean` | Whether this is the state's name, with or without its layer's: `Run` or `Base.Run`. |
| `isTag(tag: string): boolean` | Whether this is the state's tag. |

## AnimatorTransitionDef

`interface AnimatorTransitionDef`

A way from one state to another, and when it is taken.

| Property | What it is |
|---|---|
| `from: string` | Source state name, or `"*"` for Any State. |
| `to: string` | Destination state name, or `"Exit"` to exit the layer/sub-state machine. |
| `when?: readonly AnimatorConditionDef[]` | All conditions that must hold for the transition to fire. |
| `duration?: f32` | Transition blend duration in seconds (default `0`). |
| `fixedDuration?: boolean` | When `true` (default), `duration` is seconds; when `false`, normalized to source length. |
| `exitTime?: f32` | Optional normalized exit time (e.g. `1.0` to transition at end of state). |
| `offset?: f32` | Normalized offset into the destination state (default `0`). |
| `canTransitionToSelf?: boolean` | For `"*"` (Any State) transitions, whether the state can transition to itself (default `false`). |
| `name?: string` | Optional user name tested by `transitionInfo.isUserName(...)`. |

## AnimatorTransitionInfo

`interface AnimatorTransitionInfo`

Snapshot of an active transition on a [`PurrAnimator`](#purranimator) (`Animator.TransitionInfo`).

| Property | What it is |
|---|---|
| `userNameHash: i32` | The hash of the transition's name. |
| `normalizedTime: f32` | How far the transition is, from 0 to 1. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `duration: f32` | How long it takes, in seconds. |
{% endversion %}

| Property | What it is |
|---|---|
| `anyState: boolean` | Whether it can start from any state. |

| Method | What it does |
|---|---|
| `isUserName(name: string): boolean` | Whether this is the transition's name. |
