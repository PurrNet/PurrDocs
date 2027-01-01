---
description: Read keys, mouse buttons, axes, gamepads and input actions in simulated code with your engine's own input calls.
---

# Keys, buttons and actions

In simulated code, read the keyboard, mouse and gamepad with the calls you already know. You always get the input of the object's owner. Cheetah finds the keys your code reads, and each player's machine sends only those.

{% tabs %}
{% tab title="Unity" %}
## Read keys and mouse buttons

```csharp
public class Shooter : SimulatedIdentity
{
    public int shots;
    public bool sprinting;

    [Simulate]
    void OnTick()
    {
        if (Input.GetMouseButtonDown(0)) shots++;
        sprinting = Input.GetKey(KeyCode.LeftShift);
    }
}
```

| You write | You get |
|---|---|
| `Input.GetKey(KeyCode.W)` | Whether the key is held |
| `Input.GetKeyDown`, `GetKeyUp` | Whether it was pressed or released this tick |
| `Input.GetMouseButton(0)` to `(4)` | The mouse buttons, with `Down` and `Up` too |
| `Input.GetButton("Jump")`, `Input.GetAxisRaw("Horizontal")` | Any button or axis of your Input Manager |
| `Input.GetAxisRaw("Mouse X")`, `"Mouse Y"`, `"Mouse ScrollWheel"` | How far the mouse moved since the last tick |
| `Keyboard.current`, `Mouse.current`, `Gamepad.current` | The same, with the Input System's names |

## Use the Input System's actions

Find your actions in `Awake`, and read them every tick. This character walks, sprints and jumps with the actions that every new Unity 6 project has:

{% code title="Player.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;
using UnityEngine.InputSystem;

public class Player : SimulatedIdentity
{
    public float speed = 5, sprintSpeed = 8, jumpSpeed = 6, gravity = -20;
    InputAction move, jump, sprint;
    float fall;

    void Awake()
    {
        move = InputSystem.actions.FindAction("Move");
        jump = InputSystem.actions.FindAction("Jump");
        sprint = InputSystem.actions.FindAction("Sprint");
    }

    [Simulate]
    void OnTick(CharacterController controller)
    {
        Vector2 stick = move.ReadValue<Vector2>();
        float pace = sprint.IsPressed() ? sprintSpeed : speed;

        if (controller.isGrounded)
            fall = jump.WasPressedThisFrame() ? jumpSpeed : -2;
        fall += gravity * Match.deltaTime;

        var step = new Vector3(stick.x * pace, fall, stick.y * pace);
        controller.Move(step * Match.deltaTime);
    }
}
```
{% endcode %}

`InputSystem.actions` is the asset under **Project Settings > Input System Package > Project-wide Actions**. Add a `CharacterController` to the same prefab, and [spawn one for each player](../../simulated-code/spawning.md).

An `InputActionReference` and the C# class Unity generates from your actions work too. Bindings, rebinding and action maps stay as they are in Unity.

To use a callback instead, subscribe in `[On<Events.Spawned>]`. The method then runs in the match, at most once per tick:

```csharp
[On<Events.Spawned>]
void OnSpawned() => jump.performed += OnJump;

void OnJump(InputAction.CallbackContext context) => jumps++;
```

You don't have to unsubscribe. It ends when the object is destroyed.

## Play a sound when a key is pressed

For a sound or a menu, subscribe in `OnEnable` and unsubscribe in `OnDisable`, as usual. That method runs only on this machine, but on every player's object. So check who owns it:

```csharp
void OnEnable() => jump.performed += PlayJump;
void OnDisable() => jump.performed -= PlayJump;

void PlayJump(InputAction.CallbackContext context)
{
    if (isOwner) jumpSound.Play();
}
```
{% endtab %}
{% tab title="Godot" %}
## Read actions and keys

{% code title="shooter.gd" %}
```gdscript
class_name Shooter
extends SimulatedIdentity

var shots := 0
var sprinting := false


#@simulate
func _shoot(_delta: float) -> void:
	if Input.is_action_just_pressed("fire"):
		shots += 1
	sprinting = Input.is_key_pressed(KEY_SHIFT)
```
{% endcode %}

| You write | You get |
|---|---|
| `Input.is_action_pressed("fire")` | Whether the action is held |
| `Input.is_action_just_pressed`, `is_action_just_released` | Whether it was pressed or released this tick |
| `Input.get_action_strength("fire")` | How far it is pressed, from 0 to 1 |
| `Input.get_action_raw_strength("fire")` | The same, without the deadzone |
| `Input.get_axis("left", "right")` | Two actions as one number |
| `Input.get_vector("left", "right", "up", "down")` | Four actions as a vector |
| `Input.is_key_pressed(KEY_W)`, `is_physical_key_pressed` | Whether the key is held |
| `Input.is_mouse_button_pressed(MOUSE_BUTTON_LEFT)` | Whether the mouse button is held |

Write the name of the action, the `KEY_` or the `MOUSE_BUTTON_` constant directly in the call.
{% endtab %}
{% tab title="Godot C#" %}
## Read actions and keys

{% code title="Shooter.cs" %}
```csharp
public partial class Shooter : SimulatedIdentity
{
    public int Shots;
    public bool Sprinting;

    [Simulate]
    void Shoot()
    {
        if (Input.IsActionJustPressed("fire")) Shots++;
        Sprinting = Input.IsKeyPressed(Key.Shift);
    }
}
```
{% endcode %}

| You write | You get |
|---|---|
| `Input.IsActionPressed("fire")` | Whether the action is held |
| `Input.IsActionJustPressed`, `IsActionJustReleased` | Whether it was pressed or released this tick |
| `Input.GetActionStrength("fire")` | How far it is pressed, from 0 to 1 |
| `Input.GetActionRawStrength("fire")` | The same, without the deadzone |
| `Input.GetAxis("left", "right")` | Two actions as one number |
| `Input.GetVector("left", "right", "up", "down")` | Four actions as a vector |
| `Input.IsKeyPressed(Key.W)`, `IsPhysicalKeyPressed` | Whether the key is held |
| `Input.IsMouseButtonPressed(MouseButton.Left)` | Whether the mouse button is held |

Write the name of the action, the `Key` or the `MouseButton` directly in the call.
{% endtab %}
{% tab title="Three.js" %}
## Read the devices

Read them in the `sample` method of your input class. It runs on the player's machine, once per tick:

{% code title="aim.ts" %}
```ts
import { Input, Vec2, type Devices } from "@purrnet/cheetah";

export class Aim extends Input {
    move = Vec2.zero;
    kick = false;

    sample(devices: Devices) {
        this.move = devices.gamepad.leftStick;
        this.kick = devices.keyboard.space.down || devices.mouse.left.down;
    }
}
```
{% endcode %}

| You read | What it is |
|---|---|
| `devices.keyboard.w`, `space`, `leftShift`, `upArrow`, `digit1`, `f1`, `numpad0` and the rest | A key, by its position on the keyboard |
| `devices.mouse.left`, `right`, `middle`, `back`, `forward` | The mouse buttons |
| `devices.mouse.position` | Its position on the game's element, in pixels from the bottom left |
| `devices.mouse.delta`, `scroll` | How far the mouse and the wheel moved since the last tick |
| `devices.gamepad.leftStick`, `rightStick`, `leftTrigger`, `rightTrigger` | The first gamepad's sticks and triggers |
| `devices.gamepad.buttonSouth` and the rest, `dpad.up`, `connected` | Its buttons, and whether there is one |
| `devices.pointer.position`, `delta`, `press`, `touch` | The mouse or the first finger, and whether it is a finger |

Each key and button has `pressed` (held), `down` (pressed this tick) and `up` (released this tick).
{% endtab %}
{% tab title="Unreal" %}
See [Input in Unreal](../../unreal/input.md) for keys, axes and Enhanced Input.
{% endtab %}
{% endtabs %}

## Good to know

* **When the game's window loses focus,** every held key and button is released. The player has to press it again.

{% tabs %}
{% tab title="Unity" %}
* **To let a designer pick the key,** use a `KeyCode` field. See [More about keys and buttons](keys-and-buttons/details.md).
* **Typing in a chat box also presses the game's keys.** See [Typing in a chat box](keys-and-buttons/details.md#typing-in-a-chat-box).
* **Without the Input System package,** gamepads still work. Commit `ProjectSettings/InputManager.asset`, because Cheetah adds the entries it needs there.
{% endtab %}
{% tab title="Three.js" %}
* **Several presses within one tick count as one.** If each press must count, send a [command](../../simulated-code/commands.md) for each.
* **If you load the game with the `canvas` option,** positions are measured on that element. Keys typed into a text field of the page stay in the page.
{% endtab %}
{% endtabs %}

## Next

* [Camera, pointer and touch](camera-and-pointer.md): aim through the owner's camera.
* [Your own input type](your-own-input.md): send values that your own script calculates.
* [More about keys and buttons](keys-and-buttons/details.md): chat boxes, errors and special cases.
