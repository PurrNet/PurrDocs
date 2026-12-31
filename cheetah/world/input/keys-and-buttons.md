---
description: Read keys, mouse buttons, axes, gamepads and input actions in simulated code with your engine's own input calls.
---

# Keys, buttons and actions

Read the keyboard, the mouse and the gamepad in simulated code with your engine's own input calls. You always get the input of the object's [owner](README.md#whose-input-it-is), the player it belongs to.

You don't list your keys anywhere. The build finds the keys, buttons and axes your simulated code reads, and each player's machine sends only those.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
In Three.js, simulated code doesn't read devices directly. An input class reads them in its `sample` method, and your simulated methods take that class as a parameter. [Your own input type](your-own-input.md) shows how, and lists every key, button and stick.
{% endhint %}
{% endtab %}
{% tab title="Unreal" %}
{% hint style="info" %}
For Unreal, see [Input in Unreal](../../unreal/input.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Read keys, buttons and axes

In a `[Simulate]` method, write what you would write in any Unity script. For example, `if (Input.GetKeyDown(KeyCode.Space)) jumps++;`.

A `[Simulate]` method runs once every *tick*, a fixed step of the match's time. So "down" and "up" mean during this tick.

| You write | You get |
|---|---|
| `Input.GetKey(KeyCode.W)`, `GetKeyDown`, `GetKeyUp` | That key held, going down this tick, going up this tick |
| `Input.GetMouseButton(0)` to `(4)` | The mouse's buttons |
| `Input.GetAxisRaw("Horizontal")`, `Input.GetButton("Jump")`, `GetButtonDown`, `GetButtonUp` | The name's bindings in **Project Settings > Input Manager**: its keys, buttons, mouse and joystick axes, dead zone, sensitivity and invert |
| `Input.GetAxis("Mouse X")`, `"Mouse Y"`, `"Mouse ScrollWheel"` | How far the mouse moved since the last tick, at the name's sensitivity |
| `Keyboard.current.spaceKey.isPressed`, `Mouse.current.leftButton`, `Gamepad.current.leftStick.ReadValue()` | The same, by the Input System's names |

* **`GetAxis` has no easing.** It reads as `GetAxisRaw`. A hint gives the one line that adds the easing back.
* **Your own Input Manager names work**, such as `"Sprint"`. If you change a binding, the next build uses it.
* **For the Input System**, add `using UnityEngine.InputSystem;` beside `using PurrNet.Cheetah;`. You need no alias.

To aim with the mouse, see [Camera, pointer and touch](camera-and-pointer.md).

## The Input System's actions

Your input actions work in simulated code too. Read them each tick, or subscribe to `performed`, `started` and `canceled`:

```csharp
using PurrNet.Cheetah;
using UnityEngine;
using UnityEngine.InputSystem;

public class Hero : SimulatedIdentity
{
    public InputActionReference fire;                   // set in the Inspector
    InputAction move, jump;
    public Vector2 dir;
    public int jumps, shots;

    void Awake()                                        // find your actions here, as in any Unity script
    {
        move = InputSystem.actions.FindAction("Move");
        jump = InputSystem.actions.FindAction("Jump");
    }

    [On<Events.Spawned>]
    void OnSpawned() => fire.action.performed += OnFire;

    void OnFire(InputAction.CallbackContext context) => shots++;

    [Simulate]
    void OnTick()
    {
        dir = move.ReadValue<Vector2>();
        if (jump.WasPressedThisFrame()) jumps++;
    }
}
```

* **Find your actions in `Awake`**, as in any Unity script.
* **Subscribe in `[On<Events.Spawned>]`** when the handler changes the match. The handler then runs in the tick, at most once per tick. Use a method of the class or a lambda.

You can read `IsPressed`, `WasPressedThisFrame`, `WasReleasedThisFrame`, `WasPerformedThisFrame`, `triggered`, `IsInProgress`, and `ReadValue` as a `float`, `int`, `Vector2` or `Vector3`. "This frame" means this tick.

* **The C# class Unity generates from your actions** works the same way: `controls.Player.Jump.IsPressed()`. So does your own input manager that holds it: `InputManager.Instance.Controls.Player.Jump.IsPressed()`.
* **Mouse movement**, such as a Look action, is everything the mouse moved since the last tick, at any frame rate.
* **Bindings stay Unity's.** Composites, Hold and Tap interactions, rebinding while playing and switching action maps all work.

### Example: a player that walks, sprints and jumps

This uses the actions a new Unity 6 project comes with: `Assets/InputSystem_Actions`, whose **Player** map already has Move, Jump and Sprint for the keyboard and the gamepad.

1. In **Project Settings > Input System Package**, check that your actions asset is the one set under **Project-wide Actions**. `InputSystem.actions` is that asset, and Unity turns it on for you.
2. Add a `CharacterController` and this script to your player prefab:

{% code title="Player.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;
using UnityEngine.InputSystem;

public class Player : SimulatedIdentity
{
    public float speed = 5, sprintSpeed = 8, jumpSpeed = 6, gravity = -20;
    InputAction move, jump, sprint;
    CharacterController controller;
    float fall;

    void Awake()
    {
        move = InputSystem.actions.FindAction("Move");
        jump = InputSystem.actions.FindAction("Jump");
        sprint = InputSystem.actions.FindAction("Sprint");
    }

    [On<Events.EarlySpawned>]
    void OnEarlySpawned() => controller = GetComponent<CharacterController>();

    [Simulate]
    void OnTick()
    {
        Vector2 stick = Vector2.ClampMagnitude(move.ReadValue<Vector2>(), 1f); // no faster diagonally
        float pace = sprint.IsPressed() ? sprintSpeed : speed;

        if (controller.isGrounded) fall = jump.WasPressedThisFrame() ? jumpSpeed : -2;
        fall += gravity * Match.deltaTime;

        Vector3 step = new Vector3(stick.x * pace, fall, stick.y * pace);
        controller.Move(step * Match.deltaTime);
    }
}
```
{% endcode %}

3. [Give each player one](../../simulated-code/spawning.md#give-each-player-an-object) when they join, with `GiveOwnership`.

Each player now moves their own character. You don't check who owns it: `move`, `jump` and `sprint` always give the owner's input, on every machine.

To change a key, edit its binding in the actions asset. To add an action, such as Dash, add it to the **Player** map and find it in `Awake` the same way.

### Stop listening

A subscription made in simulated code ends when the object is destroyed. You don't need an `OnDestroy`. While the object or its script is turned off, its handlers don't run.

To stop earlier, use `-=` in simulated code with the same method: `fire.action.performed -= OnFire;`. You can't unsubscribe a lambda, so use a method if you want to stop.

### Play a sound or open a menu from an action

Subscribe in `OnEnable` instead. That subscription is ordinary Unity code and runs only on this machine. Unsubscribe it in `OnDisable`, as usual.

Every machine has a copy of every player's object, and each copy hears this machine's keys. On a player's object, start the handler with `if (!isOwner) return;`. Otherwise your jump sound plays once per player.

## Typing in a chat box

The match reads the keyboard while a player types too, so a "w" in a chat message also walks. Let go of the keys while the text field has the focus. Put this script on an object in the match's scene, beside the chat box:

{% code title="ChatFocus.cs" %}
```csharp
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.UI;

public class ChatFocus : MonoBehaviour
{
    public InputField field;          // or a TMP_InputField
    PurrRunner runner;

    void Start()                      // in OnEnable the runner may not be there yet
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

This is for `Input`, `Keyboard.current` and `Devices`. The mouse and the gamepad still work.

With Input System actions, turn their map off in your UI's code when the field gets the focus: `InputSystem.actions.FindActionMap("Player").Disable()`. Call `Enable()` on it when the field loses the focus.

## Choose a key, a button or a tag in the Inspector

A field can hold the key, the Input Manager name or the tag an object uses. Each object can then have its own:

```csharp
public class Door : SimulatedIdentity
{
    public KeyCode useKey = KeyCode.E;     // each door's own, set in the Inspector
    public string letIn = "Player";        // the tag it lets in
    public Door visitor;
    public int opened, passing;

    [Simulate]
    void OnTick()
    {
        if (Input.GetKeyDown(useKey)) opened++;
        if (visitor.CompareTag(letIn)) passing++;
        if (opened == 2) useKey = KeyCode.F;
    }
}
```

**A key.** A `KeyCode` field can hold any key that is given *by name*:

* the one you declare it with;
* the ones your code gives it: `useKey = KeyCode.F;`, or `new Door { useKey = KeyCode.G }` where you make one;
* the ones the Inspector gives it, on your prefabs and in your scenes.

The build finds them all, and players send those keys and no others. If you add a prefab later, the next build finds its key.

**A button name.** A `string` field can hold any name your Input Manager has: `public string fireButton = "Fire1";`, read with `Input.GetButtonDown(fireButton)`.

**A tag.** A `string` field can hold any tag your code names. Use it with `CompareTag(letIn)`, `other.tag == letIn` or `tag = alarm`. You can also search by it:

```csharp
public string enemyTag = "Enemy";                   // "Boss" on the turrets that aim at bosses

[Simulate]
void OnTick()
{
    foreach (GameObject enemy in GameObject.FindGameObjectsWithTag(enemyTag)) { ... }
    GameObject first = GameObject.FindWithTag(enemyTag);
}
```

A turret set to `"Boss"` in the Inspector finds what your code calls a boss.

## Use a gamepad without the Input System package

With the Input System package installed, gamepads work and you have nothing to set up.

Without it, **Project Settings > Player > Active Input Handling** is **Input Manager**. Unity can then read a stick, a trigger or the d-pad only through an Input Manager entry. The editor adds the missing entries for you ("Purr Joystick X Axis" and seven more). It does so when it loads, when Play starts and before a player build. Your own entries stay as they are.

Commit `ProjectSettings/InputManager.asset`: the entries are saved there. Player builds include them.

`Input.GetAxisRaw("Horizontal")` then reads the pad's left stick as well as the keys.

If that file is read-only or not checked out in your version control, the Console warns once. A stick reads 0 until the file can be written.

## If you get an error

Each error tells you what to write instead.

### Keys, buttons and axes

* **A name your Input Manager doesn't have.** The error lists the names it has.
* **An axis read as a button** (`Input.GetButton("Horizontal")`, or any name with a negative button). Read it with `Input.GetAxisRaw` and test the number (`> 0`).
* **An entry for joystick 2 or above.** Each player has one pad, on their own machine. Set the entry's **Joy Num** to **Get Motion from all Joysticks**.
* **A button or an axis that doesn't exist in Cheetah** (a key named `"hyper"`, a joystick's 8th axis). The error lists the ones there are.

### Input System actions

* **`Enable()` or `Disable()` in simulated code.** Write it in `Awake`, or in your menu's code.
* **`context.time`, `context.duration` and `context.control`.** They belong to the player's own machine. Count ticks while `IsPressed()` instead.
* **Another object's action** (`other.jump.IsPressed()`). Each object reads its own owner's input.
* **The PlayerInput component's messages** (`void OnMove(InputValue value)`). Read the action or subscribe to it instead.

### Keys, names and tags in fields

* **A key chosen while the game runs** (`useKey = key;` in a `[Command]`, a local variable, `useKey++`). It could be any key, so the whole keyboard would have to be sent every tick. For a key the player can rebind, keep it in a MonoBehaviour, read it there and call a `[Command]`.
* **A key that doesn't exist in Cheetah** (`KeyCode.F13`), in your code or in the Inspector. The error lists the ones there are: the keyboard by position, the mouse's five buttons and the gamepad's.
* **A button name chosen while the game runs** (`fireButton = picked;`). Give it a name written out in the code.
* **A button name in the Inspector that your Input Manager doesn't have.** Pick one it has, or add it there.
* **A tag in the Inspector that your code never names.** Name it where you test for it (`CompareTag("Respawn")`), or give the field that tag in code.
* **A tag chosen while the game runs** (`enemyTag = picked.ToString();`). Choose among the tags your code names: `enemyTag = picked.ToString() == "Boss" ? "Boss" : "Enemy";`. The error writes that line for you.
* **A search by a local variable or a parameter** (`GameObject.FindWithTag(name)`). Search by each tag's name, or keep the tag in a field.

## Details about tag fields

* The match stores which of your tags the field holds as a number, not as text.
* A search returns the objects in the match's order, which is the same on every machine. It isn't Unity's order.
* Ordinary C#, such as a HUD, reads the value the Inspector gave the field, not what the match changed it to. The Console warns you where that happens.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Read actions, keys and buttons

Make your actions in **Project Settings > Input Map**. Then read them in a *tick*, a fixed step of the match's time:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="shooter.gd" %}
```gdscript
class_name Shooter
extends SimulatedIdentity

var shots := 0
var heading := 0.0
var sprinting := false


#@simulate
func _aim(_delta: float) -> void:
	var turn := Input.get_axis("move_left", "move_right")
	heading -= turn * 0.05
	if Input.is_action_just_pressed("fire"):
		shots += 1
	sprinting = Input.is_key_pressed(KEY_SHIFT)
```
{% endcode %}

| You write | You get |
|---|---|
| `Input.is_action_pressed("fire")`, `is_action_just_pressed`, `is_action_just_released` | The action held, going down this tick, going up this tick |
| `Input.get_action_strength("fire")` | How far the action is pressed, `0` to `1`, past its deadzone |
| `Input.get_axis("left", "right")` | Two actions' strengths as one number |
| `Input.get_vector("left", "right", "up", "down")` | Four actions as a vector, with one round deadzone: the one you give, or the average of the four actions' |
| `Input.is_key_pressed(KEY_W)`, `Input.is_physical_key_pressed(KEY_W)` | That key held |

Write the action's name or the `KEY_` constant directly in the call, as in `Input.is_action_pressed("jump")`.

## If you get an error

* **`PGD0027`**: the Input Map doesn't have that action. The error says where to add it.
* **`PGD0025`**: simulated code can't use that `Input` method. Read an action, an axis, a vector or a key instead.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Shooter.cs" %}
```csharp
public partial class Shooter : SimulatedIdentity
{
    public int Shots;
    public float Heading;
    public bool Sprinting, Aiming;

    [Simulate]
    void Aim()
    {
        float turn = Input.GetAxis("move_left", "move_right");
        Heading -= turn * 0.05f;
        if (Input.IsActionJustPressed("fire")) Shots++;
        Sprinting = Input.IsKeyPressed(Key.Shift);
        Aiming = Input.IsMouseButtonPressed(MouseButton.Right);
    }
}
```
{% endcode %}

| You write | You get |
|---|---|
| `Input.IsActionPressed("fire")`, `IsActionJustPressed`, `IsActionJustReleased` | The action held, going down this tick, going up this tick |
| `Input.GetActionStrength("fire")`, `GetActionRawStrength` | How far the action is pressed, `0` to `1`, past its deadzone. The raw version ignores the deadzone |
| `Input.GetAxis("left", "right")` | Two actions' strengths as one number |
| `Input.GetVector("left", "right", "up", "down")` | Four actions as a vector, with one round deadzone: the one you give, or the average of the four actions' |
| `Input.IsKeyPressed(Key.W)`, `Input.IsPhysicalKeyPressed(Key.W)` | That key held |
| `Input.IsMouseButtonPressed(MouseButton.Left)` | That mouse button held: `Left`, `Right`, `Middle`, `Xbutton1` or `Xbutton2` |

In a test without a window, press keys with `Input.ParseInputEvent`. See [Testing your game](../../testing/README.md).

## If you get an error

* **`PGC0006`**: the Input Map doesn't have that action.
* **`PCS0522`**: a key, a mouse button or the deadzone of `GetVector` isn't a constant. Write it directly in the call.
* **Any other `Godot.Input` method** gives an error that lists the ones you can use.
{% endtab %}
{% endtabs %}

## Next

* [Camera, pointer and touch](camera-and-pointer.md): aim through the owner's camera.
* [Taps, holds and late input](presses-and-holds.md): count presses reliably.
* [Your own input type](your-own-input.md): combine several devices into one input, or set it from your own script.
