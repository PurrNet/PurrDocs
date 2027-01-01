---
description: Chat boxes, keys chosen in the Inspector, gamepads and errors, for keys and buttons in simulated code.
---

# More about keys and buttons

Look things up here. [Keys, buttons and actions](../keys-and-buttons.md) shows the basics.

{% tabs %}
{% tab title="Unity" %}
## Choose a key in the Inspector

A field can hold the key, the button or the tag an object uses, so each object can have its own:

```csharp
public class Door : SimulatedIdentity
{
    public KeyCode useKey = KeyCode.E;
    public string slamButton = "Fire1";
    public string letIn = "Player";
    public Door visitor;
    public int opened, slams, passing;

    [Simulate]
    void OnTick()
    {
        if (Input.GetKeyDown(useKey)) opened++;
        if (Input.GetButtonDown(slamButton)) slams++;
        if (visitor.CompareTag(letIn)) passing++;
    }
}
```

The build collects every key that your code, your prefabs and your scenes give the field, and players send only those. So your code can change the key only to one you write out: `useKey = KeyCode.F;`.

**For a key the player can rebind,** read it in a `MonoBehaviour` and send a [command](../../../simulated-code/commands.md) or [your own input](../your-own-input.md).

**A tag field** also works in `GameObject.FindWithTag(letIn)` and `FindGameObjectsWithTag(letIn)`. It can hold any tag that your code names somewhere. A HUD reads the Inspector's value, not one the match changed.

## Typing in a chat box

The match also reads the keyboard while a player types, so a "w" in a chat message makes them walk. This script lets go of all keys while the text field is selected. Put it on an object in the match's scene:

{% code title="ChatFocus.cs" %}
```csharp
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.UI;

public class ChatFocus : MonoBehaviour
{
    public InputField field; // or a TMP_InputField
    PurrRunner runner;

    void Start() // in OnEnable, the runner may not be there yet
    {
        runner = PurrRunner.current;
        if (runner != null) runner.editInput += LetGo;
    }

    void OnDestroy()
    {
        if (runner != null) runner.editInput -= LetGo;
    }

    void LetGo(ref PurrEmbedInput input)
    {
        if (!field.isFocused) return;
        foreach (string key in PurrInputReader.Keys) input.Hold(key, false);
    }
}
```
{% endcode %}

The mouse and the gamepad still work.

**With the Input System's actions,** turn their map off instead: call `InputSystem.actions.FindActionMap("Player").Disable()` when the field is selected, and `Enable()` when it isn't any more.

## Gamepads without the Input System package

If **Active Input Handling** is **Input Manager**, Cheetah adds eight entries to your Input Manager, named "Purr Joystick X Axis" and so on. Commit `ProjectSettings/InputManager.asset` to keep them. If the file is read-only, the Console warns you and the sticks read 0.

Joystick axes have the numbers of an Xbox gamepad on Windows, on every machine:

| Axis | What it is |
|---|---|
| X and Y | Left stick |
| 3rd | Both triggers |
| 4th and 5th | Right stick |
| 6th and 7th | D-pad |
| 9th and 10th | Each trigger |

On macOS and Linux, Unity can number them differently. The Input System package works the same everywhere.

## If you get an error

| What you wrote | What to do |
|---|---|
| A name that isn't in your Input Manager | Pick one from the list in the error, or add it |
| `Input.GetButton("Horizontal")`, an axis read as a button | `Input.GetAxisRaw("Horizontal") > 0` |
| An entry for joystick 2 or above | Set its **Joy Num** to **Get Motion from all Joysticks** |
| `useKey = key;` with a key chosen while playing | Write the key out, or let the player rebind it as shown above |
| `Enable()` or `Disable()` of an action in simulated code | Call it in `Awake` or in your menu's code |
| `context.time`, `context.duration`, `context.control` | Count ticks while the action `IsPressed()` |
| Another object's action, such as `other.jump.IsPressed()` | Read it in that object's own script |
| `void OnMove(InputValue value)` of the PlayerInput component | Read the action instead |
{% endtab %}
{% tab title="Godot" %}
## If you get an error

| What you wrote | What to do |
|---|---|
| An action that isn't in the Input Map (`PGD0027`) | Add it in **Project Settings > Input Map** |
| An action bound only to the mouse wheel (`PGD0027`) | Read the wheel in a plain script, and send it as [your own input](../your-own-input.md) |
| `is_action_just_pressed` of an action bound only to a stick or trigger | Read `is_action_pressed` or its strength |
| A key or mouse button in a variable (`PGD0024`) | Write the constant in the call: `KEY_W` |
| Another method of `Input` (`PGD0025`) | Read an action, an axis, a vector or a key |

## Details

* **`KEY_SHIFT`, `KEY_CTRL` and `KEY_ALT`** are true for the left and the right one.
* **`get_vector` has one round deadzone.** It is the one you pass, or the average of the four actions'.
{% endtab %}
{% tab title="Godot C#" %}
## If you get an error

| What you wrote | What to do |
|---|---|
| An action that isn't in the Input Map (`PGC0006`) | Add it in **Project Settings > Input Map** |
| An action bound only to the mouse wheel (`PGC0006`) | Read the wheel in a plain script, and send it as [your own input](../your-own-input.md) |
| `IsActionJustPressed` of an action bound only to a stick or trigger | Read `IsActionPressed` or its strength |
| A key, a mouse button or a deadzone in a variable (`PCS0522`) | Write the constant in the call: `Key.W` |
| Another method of `Input` | Use one of those the error lists |

## Details

* **`Key.Shift`, `Key.Ctrl` and `Key.Alt`** are true for the left and the right one.
* **`GetVector` has one round deadzone.** It is the one you pass, or the average of the four actions'.
* **In a test without a window,** press keys with `Input.ParseInputEvent`. See [Pressing keys](../../../testing/pressing-keys.md).
{% endtab %}
{% tab title="Three.js" %}
* **`down` never misses a quick press.** If a player taps Space twice, on two ticks in a row, you get two `down`s.
* **Holding a key gives one `down`,** even though the browser repeats the key.
* **To use a device that isn't in `devices`,** such as an on-screen joystick, read it on the page and send it with `sim.setInput`. See [Your own input type](../your-own-input.md).
{% endtab %}
{% tab title="Unreal" %}
See [More about input in Unreal](../../../unreal/input/details.md).
{% endtab %}
{% endtabs %}

## Next

* [Keys, buttons and actions](../keys-and-buttons.md): the basics.
* [Taps, holds and late input](../presses-and-holds.md): count presses reliably.
