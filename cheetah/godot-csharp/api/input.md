---
description: "API reference of Cheetah for Godot C#. A player's keys, buttons, pointer and camera, as the match has them."
---

# Input and camera

To learn how to use this, read [Player input](../../world/input/README.md).

## Devices

`struct Devices`

The player's mouse and keyboard, for simulated code.

| Property | What it is |
|---|---|
| `MouseDevice mouse` | The mouse. |
| `KeyboardDevice keyboard` | The keyboard. |

## IInput

`interface IInput`

Marks a struct as the players' input: what each player does, sent every tick. Set it with [`Session.SetInput`](session.md#session). A `[Simulate]` method that takes it as a parameter reads the input of the object's owner.

## ButtonState

`struct ButtonState`

The state of a key or button in a tick.

| Property | What it is |
|---|---|
| `bool pressed` | True while the button is held down. |
| `bool down` | True on the tick the button went down. |
| `bool up` | True on the tick the button went up. |

## InputEdges

`static class InputEdges`

Tells when a bool of an input changed.

| Method | What it does |
|---|---|
| `bool Down(this bool held)` | Whether this input was pressed this tick: true now and false in the previous tick. Simulated code only. |
| `bool Up(this bool held)` | Whether this input was released this tick: false now and true in the previous tick. Simulated code only. |

## KeyboardDevice

`struct KeyboardDevice`

A keyboard. Each key is a [`ButtonState`](#buttonstate), named by its place on a US keyboard.

`a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, `i`, `j`, `k`, `l`, `m`, `n`, `o`, `p`, `q`, `r`, `s`, `t`, `u`, `v`, `w`, `x`, `y`, `z`, `digit0`, `digit1`, `digit2`, `digit3`, `digit4`, `digit5`, `digit6`, `digit7`, `digit8`, `digit9`, `space`, `enter`, `escape`, `tab`, `backspace`, `insert`, `delete`, `home`, `end`, `pageUp`, `pageDown`, `upArrow`, `downArrow`, `leftArrow`, `rightArrow`, `leftShift`, `rightShift`, `leftCtrl`, `rightCtrl`, `leftAlt`, `rightAlt`, `capsLock`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`

## MouseDevice

`struct MouseDevice`

A mouse.

| Property | What it is |
|---|---|
| `Vector2 position` | Where the cursor is in the window. Match code can't read it. |
| `Vector2 delta` | How far it moved this tick, in pixels. |
| `ButtonState left` | The left, right and middle buttons. |
| `ButtonState right` | The left, right and middle buttons. |
| `ButtonState middle` | The left, right and middle buttons. |

## PlayerCamera

`struct PlayerCamera`

A player's camera as their input says, every tick: where it is, how it's turned and its lens. Read it in simulated code to cull or aim by what that player sees.

| Property | What it is |
|---|---|
| `Vector3 Position` | Where the camera is, to a tenth of a millimetre. |
| `Quaternion Rotation` | How it's turned, to 1/16777216 of a turn about each axis. |
| `float Fov` | The vertical field of view in degrees, to a hundredth (a camera keeping its width has it converted). |
| `float Aspect` | The viewport's width over its height, to 1/10000. |
| `float Near` | The near clip plane's distance, to the millimetre. |
| `float Far` | The far clip plane's distance, to the millimetre. |
| `bool Orthographic` | Whether the camera is orthogonal. |
| `float Size` | The orthogonal view's height, to the millimetre (a camera keeping its width has it converted). |

| Method | What it does |
|---|---|
| `static PlayerCamera Of(PlayerID player)` | The player's camera as their input in this tick says. A player who isn't in the match gives the host's. Zeros before their first input, and where their viewport has no current Camera3D. In a 2D match it's what their viewport shows of the canvas: Position is its middle and Size its height, in pixels. |
