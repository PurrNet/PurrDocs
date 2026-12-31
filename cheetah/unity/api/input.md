---
description: "API reference of Cheetah for Unity. A player's keys, buttons, pointer and camera, as the match has them."
---

# Input and camera

To learn how to use this, read [Player input](../../world/input/README.md).

## Devices

`struct Devices`

The input devices: this machine's in an input's `Sample` and in views, and the player's input in match code.

| Property | What it is |
|---|---|
| `Keyboard keyboard` | The keyboard. |
| `Mouse mouse` | The mouse. |
| `Gamepad gamepad` | The first gamepad. |
| `Touchscreen touchscreen` | The touchscreen. |
| `Pointer pointer` | The mouse or the first finger, whichever was used last. |

## IInput

`interface IInput`

Marks a struct as the players' input: what each player does, sent every tick. Set it with [`Session.SetInput`](session.md#session). A `[Simulate]` method that takes it as a parameter reads the input of the object's owner.

## Button

`struct Button`

The state of a key or button in a tick.

| Property | What it is |
|---|---|
| `bool pressed` | Whether the button was held at any time since the last tick, so quick taps aren't missed. |
| `bool down` | Whether the button was pressed this tick. |
| `bool up` | Whether the button was released this tick. |

## Dpad

`struct Dpad`

A gamepad's directional pad.

`up`, `down`, `left`, `right`

## Gamepad

`struct Gamepad`

A gamepad. The four face buttons are named by where they are.

| Property | What it is |
|---|---|
| `bool connected` | Whether there is one. |
| `float2 leftStick` | The left stick, from -1 to 1 on each axis. Up is above 0. |
| `float2 rightStick` | The right stick, from -1 to 1 on each axis. Up is above 0. |
| `float leftTrigger` | How far the left trigger is pressed, from 0 to 1. |
| `float rightTrigger` | How far the right trigger is pressed, from 0 to 1. |
| `Button buttonSouth` | The bottom face button: A on Xbox, Cross on PlayStation, B on Switch. |
| `Button buttonEast` | The right face button: B on Xbox, Circle on PlayStation, A on Switch. |
| `Button buttonWest` | The left face button: X on Xbox, Square on PlayStation, Y on Switch. |
| `Button buttonNorth` | The top face button: Y on Xbox, Triangle on PlayStation, X on Switch. |
| `Button leftShoulder` | The button above the left trigger. |
| `Button rightShoulder` | The button above the right trigger. |
| `Button leftStickButton` | The left stick, pressed in. |
| `Button rightStickButton` | The right stick, pressed in. |
| `Button start` | The right menu button: Menu on Xbox, Options on PlayStation, + on Switch. |
| `Button select` | The left menu button: View on Xbox, Share or Create on PlayStation, - on Switch. |
| `Dpad dpad` | The directional pad. |

## InputEdges

`static class InputEdges`

Tells when a bool of an input changed.

| Method | What it does |
|---|---|
| `bool Down(this bool held)` | Whether this input was pressed this tick: true now and false in the previous tick. Simulated code only. |
| `bool Up(this bool held)` | Whether this input was released this tick: false now and true in the previous tick. Simulated code only. |

## Keyboard

`struct Keyboard`

A keyboard. Each key is a [`Button`](#button), named by its place on a US keyboard.

| Property | What it is |
|---|---|
| `string text` | The text typed or pasted since the last frame. Only views can read it: it isn't sent as input. |

And: `a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, `i`, `j`, `k`, `l`, `m`, `n`, `o`, `p`, `q`, `r`, `s`, `t`, `u`, `v`, `w`, `x`, `y`, `z`, `digit0`, `digit1`, `digit2`, `digit3`, `digit4`, `digit5`, `digit6`, `digit7`, `digit8`, `digit9`, `space`, `enter`, `escape`, `tab`, `backspace`, `insert`, `delete`, `home`, `end`, `pageUp`, `pageDown`, `upArrow`, `downArrow`, `leftArrow`, `rightArrow`, `leftShift`, `rightShift`, `leftCtrl`, `rightCtrl`, `leftAlt`, `rightAlt`, `capsLock`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`, `minus`, `equals`, `leftBracket`, `rightBracket`, `backslash`, `semicolon`, `quote`, `comma`, `period`, `slash`, `backquote`, `numpad0`, `numpad1`, `numpad2`, `numpad3`, `numpad4`, `numpad5`, `numpad6`, `numpad7`, `numpad8`, `numpad9`, `numpadEnter`, `numpadPlus`, `numpadMinus`, `numpadMultiply`, `numpadDivide`, `numpadPeriod`

## Mouse

`struct Mouse`

A mouse.

| Property | What it is |
|---|---|
| `float2 position` | Where the cursor is, in window pixels from the bottom left. Match code can't read it. |
| `float2 delta` | How far it moved this tick, or this frame in a view, in pixels. |
| `float2 scroll` | How far the wheel turned this tick, or this frame in a view. `y` is above 0 when it turns away from the player. |
| `Button left` | The left button. |
| `Button right` | The right button. |
| `Button middle` | The middle button, or the wheel pressed. |
| `Button back` | The back button, on its side. |
| `Button forward` | The forward button, on its side. |

## Pointer

`struct Pointer`

The mouse or the first finger, whichever was used last.

| Property | What it is |
|---|---|
| `float2 position` | Where it is, in window pixels from the bottom left. Match code can't read it. |
| `float2 delta` | How far it moved this tick, or this frame in a view, in pixels. |
| `Button press` | The mouse's left button, or the finger. |
| `bool touch` | Whether it is a finger. |

## Touch

`struct Touch`

A finger on a touchscreen.

| Property | What it is |
|---|---|
| `Button press` | Whether the finger touches the screen. |
| `int id` | The touch's number, the same until the finger lifts. 0 if there is no touch. |
| `float2 position` | Where the finger is, in window pixels from the bottom left. Match code can't read it. |
| `float2 delta` | How far the finger moved this tick, or this frame in a view, in pixels. |
| `float2 startPosition` | Where the finger touched first, in window pixels from the bottom left. Match code can't read it. |

## Touchscreen

`struct Touchscreen`

A touchscreen and the fingers on it.

| Property | What it is |
|---|---|
| `bool connected` | Whether there is one. |
| `Touch primaryTouch` | The first finger. |
| `Touch[] touches` | Up to 10 fingers. A finger keeps its place in the list until it lifts. In Purr, `Touch[10]`. |

## PlayerCamera

`struct PlayerCamera`

A player's camera as their input says, every tick: where it is, how it's turned and its lens. Read it in simulated code and native views to cull or draw what that player sees.

| Property | What it is |
|---|---|
| `Vector3 position` | Where the camera is, to a tenth of a millimetre. |
| `Quaternion rotation` | How it's turned, to 1/16777216 of a turn about each axis. |
| `float fieldOfView` | The vertical field of view in degrees, to a hundredth. |
| `float aspect` | Width over height, to 1/10000. |
| `float nearClipPlane` | The near clip plane's distance, to the millimetre. |
| `float farClipPlane` | The far clip plane's distance, to the millimetre. |
| `bool orthographic` | Whether the camera is orthographic. |
| `float orthographicSize` | Half the orthographic view's height, to the millimetre. |

| Method | What it does |
|---|---|
| `static PlayerCamera Of(PlayerID player)` | The player's camera as their input in this tick says. A player who isn't in the match gives the host's. Zeros before their first input, and where no camera is tagged MainCamera on their machine. |
