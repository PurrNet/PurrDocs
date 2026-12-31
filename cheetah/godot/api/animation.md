---
description: "API reference of Cheetah for Godot. Animations that are part of the match."
---

# Animation

To learn how to use this, read [Animation that affects gameplay](../../world/animation.md).

## PurrAnimator

`class PurrAnimator extends Node`

The match's animator, the same on every machine. Add it as a child of a simulated node and read it with `@onready var anim: PurrAnimator = $PurrAnimator`, or take an `anim: PurrAnimator` parameter in a [`SimulatedSystem`](match.md#simulatedsystem) function. Simulated code drives it. This machine's own code (`_process`, view lambdas) reads what the match shows this frame. What it would change (`set_float`, `play`, `speed`) stays as the match has it, with an error that says so.

| Property | What it is |
|---|---|
| `animation_tree: NodePath` | The `AnimationTree` to use. It needs an `AnimationNodeStateMachine`. Leave it empty to use a child or sibling `AnimationTree`. |
| `apply_root_motion = false` | Moves the node by the animation's own movement. |
| `speed = 1.0` | How fast the animator plays. 1 is normal, 0 stops it. |
| `triggers: PackedStringArray = []` | Parameters to treat as triggers, which reset when a transition uses them. Parameters passed to `set_trigger("...")` in simulated code are added automatically. |
| `blend_parameters: Dictionary = {}` | Maps BlendSpace1D/2D state names to parameter names, e.g. `{"Move": "Speed"}`. A 2D one has two, across then up: `{"Strafe": "x,y"}`. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `layer_count: int` | How many layers it has. |
| `parameter_count: int` | How many parameters it has. |
| `is_initialized: bool` | Whether the match shows this node, with its animator |
{% endversion %}

{% version range="<0.47.0" %}
| Property | What it is |
|---|---|
| `layer_count: int = 0` | How many layers it has. |
| `parameter_count: int = 0` | How many parameters it has. |
| `is_initialized: bool = true` | Whether the match shows this node, with its animator |
{% endversion %}

| Method | What it does |
|---|---|
| `static string_to_hash(name: String) -> int` | The number for a name, which every method here also takes. Keep it in a `const` or `static var` instead of passing the name each tick. |
| `set_float(param: Variant, value: float, damp_time = 0.0, delta_time := 0.0) -> void` | Sets a float parameter. With `damp_time`, moves it smoothly toward the value in about that many seconds: call it every tick, with the tick's `delta`. Simulated code only. |
| `set_bool(param: Variant, value: bool) -> void` | Sets a bool parameter. Simulated code only. |
| `set_integer(param: Variant, value: int) -> void` | Sets an int parameter. Simulated code only. |
| `set_trigger(param: Variant) -> void` | Sets a trigger, which stays on until a transition uses it. Simulated code only. |
| `reset_trigger(param: Variant) -> void` | Turns a trigger off before a transition uses it. Simulated code only. |
| `get_float(param: Variant) -> float` | A float parameter's value, or 0 if there is none by that name. |
| `get_bool(param: Variant) -> bool` | A bool parameter's value, or false if there is none by that name. |
| `get_integer(param: Variant) -> int` | An int parameter's value, or 0 if there is none by that name. |
| `get_layer_weight(layer: int) -> float` | How much a layer shows, from 0 to 1. |
| `set_layer_weight(layer: int, weight: float) -> void` | Sets how much a layer shows, from 0 to 1. Simulated code only. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `get_layer_index(layer_name: String) -> int` | A layer's index, or -1 if there is none by that name. |
{% endversion %}

| Method | What it does |
|---|---|
| `get_layer_name(layer: int) -> String` | A layer's name. |
| `get_current_state_info(layer = 0) -> StateInfo` | The state a layer is in. |
| `get_next_state_info(layer = 0) -> StateInfo` | The state a layer is changing to. Empty when it isn't changing. |
| `get_transition_info(layer = 0) -> TransitionInfo` | The transition a layer is in. Empty when it isn't in one. |
| `is_in_transition(layer = 0) -> bool` | Whether a layer is changing from one state to another. |
| `has_state(layer: int, state: Variant) -> bool` | Whether a layer has this state. |
| `play(state: Variant, layer = -1, normalized_time := NAN) -> void` | Goes to a state right away. `normalized_time` is where to start in it, from 0 to 1. Simulated code only. |
| `cross_fade(state: Variant, duration: float, layer = -1, normalized_offset := NAN) -> void` | Blends to a state. The time it takes is a part of the current state's length: 0.25 is a quarter of it. Simulated code only. |
| `cross_fade_in_fixed_time(state: Variant, duration: float, layer = -1, normalized_offset := NAN) -> void` | Blends to a state in this many seconds. Simulated code only. |
| `rebind() -> void` | Puts the animator back to its first states and its parameters to their defaults. Simulated code only. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `set_ik_position(bone: String, position: Vector3) -> void` | Has the match put a bone at a place in the world, by turning it and the two bones above it: a hand or a foot, by its name in the `Skeleton3D`. Give it a weight too, with `set_ik_position_weight`. |
| `set_ik_position_weight(bone: String, weight: float) -> void` | How far the bone goes to its place, from 0 (where the animation has it) to 1. |
| `set_ik_rotation(bone: String, rotation: Quaternion) -> void` | Turns the bone to a rotation in the world. Give it a weight too, with `set_ik_rotation_weight`. |
| `set_ik_rotation_weight(bone: String, weight: float) -> void` | How far the bone turns to its rotation, from 0 (as the animation has it) to 1. |
| `set_ik_hint_position(bone: String, position: Vector3) -> void` | Where in the world the limb's elbow or knee points. `bone` is the limb's end, as in `set_ik_position`. |
| `set_ik_hint_position_weight(bone: String, weight: float) -> void` | How far the elbow or knee turns to its hint, from 0 to 1. |
| `set_look_at_position(position: Vector3) -> void` | Has the head look at a place in the world. Give it a weight too, with `set_look_at_weight`. |
| `set_look_at_weight(weight: float, body_weight = 0.0, head_weight := 1.0, eyes_weight := 0.0, clamp_weight := 0.5) -> void` | How far the head turns to look, and how much of it the body, the head and the eyes take, each from 0 to 1. `clamp_weight` is how much of a half turn it never makes. |
| `set_look_at_head(bone: String) -> void` | The bone that looks, on a skeleton whose head isn't named `Head`. It looks along its skeleton's +Z. |
{% endversion %}

{% version range="<0.47.0" %}
| Method | What it does |
|---|---|
| `get_layer_index(name: String) -> int` | A layer's index, or -1 if there is none by that name. |
{% endversion %}

### PurrAnimator.StateInfo

`class PurrAnimator.StateInfo extends RefCounted`

A layer's current or next state.

| Property | What it is |
|---|---|
| `short_name_hash: int = 0` | The hash of the state's name, without its layer. |
| `full_path_hash: int = 0` | The hash of the state's whole name, with its layer. |
| `normalized_time: float = 0.0` | How far it has played: 0.5 is half way, and 1.5 is half way through the second loop. |
| `length: float = 0.0` | How long the state lasts, in seconds. |
| `speed: float = 1.0` | The state's own speed. 1 is normal. |
| `speed_multiplier: float = 1.0` | What a parameter multiplies the state's speed by. 1 if none does. |
| `tag_hash: int = 0` | The hash of the state's tag. |
| `loop: bool = false` | Whether the state starts over at its end. |

| Method | What it does |
|---|---|
| `is_name(state_name: String) -> bool` | Whether this is the state's name, with or without its layer. |
| `is_tag(tag: String) -> bool` | Whether this is the state's tag. |

### PurrAnimator.TransitionInfo

`class PurrAnimator.TransitionInfo extends RefCounted`

An active transition.

| Property | What it is |
|---|---|
| `name_hash: int = 0` | The same as `user_name_hash`. |
| `user_name_hash: int = 0` | The hash of the transition's name. |
| `normalized_time: float = 0.0` | How far the transition is, from 0 to 1. |
| `duration: float = 0.0` | How long it takes, in seconds. |
| `any_state: bool = false` | Whether it can start from any state. |

| Method | What it does |
|---|---|
| `is_user_name(tr_name: String) -> bool` | Whether this is the transition's name. |
