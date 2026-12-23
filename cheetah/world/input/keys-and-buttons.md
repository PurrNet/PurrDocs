---
description: Read keys, mouse buttons, axes, gamepads and input actions in simulated code with your engine's own input calls.
---

# Keys, buttons and actions

Simulated code can read the keyboard, the mouse and the gamepad much as any other script in your engine does. When
purr builds the game, it works out exactly which keys, buttons and axes your simulated code reads, and each player's
machine sends those and nothing else. You write no input struct for this.

This page lists what you can read, and what is refused with what to write instead. Every read gives the
[owner's input](README.md#whose-input-it-is), on every machine.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
In Three.js, simulated code doesn't read devices directly. An input class reads them in its `sample` method, and your
simulated methods take that class as a parameter. See [Your own input type](your-own-input.md), which lists every key,
button and stick you can read.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Keys, buttons and axes

Read input in simulated code the way you would in any Unity script: `Input.GetKey`, `Input.GetAxisRaw("Horizontal")`,
`Keyboard.current`, `Camera.main.ScreenPointToRay(Input.mousePosition)`.

| You write | The simulation reads |
|---|---|
| `Input.GetKey(KeyCode.W)`, `GetKeyDown`, `GetKeyUp` | That key held, going down this tick, going up this tick |
| `Input.GetMouseButton(0)` to `(4)` | The mouse's buttons |
| `Input.GetAxisRaw("Horizontal")`, `Input.GetButton("Jump")`, `GetButtonDown`, `GetButtonUp` | The name's bindings in your project's Input Manager (**Project Settings > Input Manager**): its keys, buttons, mouse and joystick axes, dead zone, sensitivity and invert |
| `Input.GetAxis("Mouse X")`, `"Mouse Y"`, `"Mouse ScrollWheel"` | How far the mouse moved since the last tick, at the name's sensitivity |
| `Keyboard.current.spaceKey.isPressed`, `Mouse.current.leftButton`, `Gamepad.current.leftStick.ReadValue()` | The same, by the Input System's names |

`GetAxis` is read as `GetAxisRaw`, with no easing. A hint tells you so, and gives the one line that adds the easing
back.

A name you added in **Project Settings > Input Manager** (`"Sprint"`, `"Strafe"`) is read by its bindings, and a
default name whose keys you changed is read by the keys you gave it. Change a binding and the next build picks it up.
A name your Input Manager doesn't have is a build error that lists the names it does have.

With `using UnityEngine.InputSystem;` beside `using PurrNet.Cheetah;`, `Keyboard`, `Mouse`, `Gamepad`, `Pointer` and
`Touchscreen` are the Input System's, as in any Unity script. You need no alias.

### What is refused

Each of these is an error that tells you what to write instead:

- **An axis read as a button** (`Input.GetButton("Horizontal")`, or any name with a negative button). Read it with
  `Input.GetAxisRaw` and test the number (`> 0`).
- **An entry for joystick 2 or above.** Each player has one pad, on their own machine. Set the entry's **Joy Num** to
  **Get Motion from all Joysticks**.
- **A button or an axis the simulation's devices don't have** (a key named `"hyper"`, a joystick's 8th axis). The
  error lists the ones there are.

## The Input System's actions

Your input actions work in simulated code too. You can read them, or subscribe to `performed`, `started` and
`canceled`:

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

    [Simulate, With<Owner>]
    void OnTick()
    {
        dir = move.ReadValue<Vector2>();
        if (jump.WasPressedThisFrame()) jumps++;
    }
}
```

The C# class Unity generates from your actions works the same way (`controls.Player.Jump.IsPressed()`). So does an
input manager of your own that holds it: `InputManager.Instance.Controls.Player.Jump.IsPressed()`.

- **What you can read:** `IsPressed`, `WasPressedThisFrame`, `WasReleasedThisFrame`, `WasPerformedThisFrame`,
  `triggered`, `IsInProgress`, and `ReadValue` as a `float`, `int`, `Vector2` or `Vector3`. "This frame" means this
  tick.
- **The mouse's movement** (a Look action, for example) is everything it moved since the last tick, at any frame rate.
- **Callbacks run in the tick**, at most once per tick, so they can change simulated state. Use a method of the class
  or a lambda.
- **Bindings stay Unity's.** Composites, Hold and Tap interactions, rebinding while playing and switching action maps
  all work.

{% hint style="info" %}
Subscribe in `[On<Events.Spawned>]` when the handler changes the game. A subscription in `OnEnable` is plain Unity and
runs only on this machine, which is what you want for a sound or a menu.
{% endhint %}

### Unsubscribing

A subscription made in simulated code belongs to the object, so it ends when the object is destroyed. You don't need
an `OnDestroy` for it. While the object or its script is turned off, its handlers don't run.

To stop listening earlier, use `-=` in simulated code with the same method: `fire.action.performed -= OnFire;`. As in any
C#, a lambda can't be unsubscribed, so use a method for anything you want to turn off.

A subscription in `OnEnable` is Unity's, so unsubscribe it in `OnDisable` as usual. Every machine has a copy of every
player's object, and each copy hears this machine's keys. On a player's object, start the handler with
`if (!isOwner) return;`, or your jump sound plays once per player.

Mark at least one simulated method of the class `[With<Owner>]`, as above, so its callbacks only run on objects a
player owns.

### What is refused

Each of these is an error that tells you what to write instead:

- **`Enable()` or `Disable()` in simulated code.** Write it in `Awake`, or wherever your menu is.
- **`context.time`, `context.duration` and `context.control`.** They belong to the player's own machine. Count ticks
  while `IsPressed()` instead.
- **Another object's action** (`other.jump.IsPressed()`). Each object reads its own owner's input.
- **The PlayerInput component's messages** (`void OnMove(InputValue value)`). Read or subscribe to the action instead.

## A pad without the Input System package

With the Input System package installed, the simulation reads the gamepad itself.

Without it (**Project Settings > Player > Active Input Handling** set to **Input Manager**), Unity only gives you a
stick, a trigger or the d-pad under a name in your Input Manager. So the simulation reads them through eight entries
of its own, "Purr Joystick X Axis" and the rest. You don't need to do anything for them: the editor adds the ones your
Input Manager lacks when it loads, when Play starts and before a player build, and leaves your own entries as they are.

These entries are saved in `ProjectSettings/InputManager.asset`, so commit them with your project. A player build
carries them. With them in place, a game that reads `Input.GetAxisRaw("Horizontal")` moves with the pad's left stick
just as it does with the keys.

If the file can't be written (it is read-only, or not checked out in your version control), the Console says so once,
and a stick reads 0 until the file can be written.

## A key, a button name or a tag set in the Inspector

A field can hold the key, the Input Manager name or the tag an object uses, so each object can have its own:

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

A `KeyCode` field that you read as a key can hold the keys it is given **by name**:

- the one it is declared with;
- the ones your code gives it (`useKey = KeyCode.F;`, or `new Door { useKey = KeyCode.G }` where you make one);
- the ones the Inspector gives it on your prefabs' and scenes' objects.

purr's build finds them all, and each player's input sends those keys and no others. A prefab you add later is found
by the next build.

A `string` field you read as a tag (`CompareTag(letIn)`, `other.tag == letIn`, `tag = alarm`) works the same way, for
the tags your code names. The match keeps which of those tags it holds as a number, not as text. You can search by
such a field too:

```csharp
public string enemyTag = "Enemy";                   // "Boss" on the turrets that aim at bosses

[Simulate]
void OnTick()
{
    foreach (GameObject enemy in GameObject.FindGameObjectsWithTag(enemyTag)) { ... }
    GameObject first = GameObject.FindWithTag(enemyTag);
}
```

A search goes through each tag your code names and uses the one the field holds, so a turret set to `"Boss"` in the
Inspector finds what your code calls a boss. The objects come back in the simulation's order, which is the same on
every machine, not in Unity's order.

Plain C# (a HUD, say) that reads `enemyTag` reads the object's own value, the one the Inspector gave it, not what the
match changed it to. The Console points this out where it happens.

A `string` field you read as one of the Input Manager's names (`public string fireButton = "Fire1";` read with
`Input.GetButtonDown(fireButton)`) works the same way, for the names your Input Manager has.

### What is refused

- **A key chosen while the game runs** (`useKey = key;` in a `[Command]`, a local, `useKey++`). It could be any key,
  which would mean sending the whole keyboard every tick. A key the player rebinds belongs to their machine: keep it in
  a MonoBehaviour, read it there, and call a `[Command]`.
- **A key the simulation's devices don't have** (`KeyCode.F13`), in your code or in the Inspector. The error lists the
  keys there are: the keyboard by position, the mouse's five buttons, and the gamepad's.
- **A name chosen while the game runs** for a field read as a button name (`fireButton = picked;`). Give it a name
  written out in the code. A field set in the Inspector to a name your Input Manager doesn't have is a build error.
- **A tag field set in the Inspector to a tag your code never names.** Name it where you test for it
  (`CompareTag("Respawn")`), or give the field that tag in code.
- **A tag chosen while the game runs** for a tag field (`enemyTag = picked.ToString();`). Choose by the text among the
  tags your code names: `enemyTag = picked.ToString() == "Boss" ? "Boss" : "Enemy";`. The error writes that line for
  you.
- **A search by a local or a parameter** (`GameObject.FindWithTag(name)`). Search by each tag's name, or keep the tag
  in a field.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Actions, keys and buttons

Make your actions in **Project Settings > Input Map** and read them in a tick, as you normally would.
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


func _ready() -> void:
	Simulated.on(tick, _aim)


func _aim(_delta: float) -> void:
	var turn := Input.get_axis("move_left", "move_right")
	heading -= turn * 0.05
	if Input.is_action_just_pressed("fire"):
		shots += 1
	sprinting = Input.is_key_pressed(KEY_SHIFT)
```
{% endcode %}

| You write | The match reads |
|---|---|
| `Input.is_action_pressed("fire")`, `is_action_just_pressed`, `is_action_just_released` | The action held, going down this tick, going up this tick |
| `Input.get_action_strength("fire")` | How far the action is pressed, `0` to `1`, past its deadzone |
| `Input.get_axis("left", "right")`, `Input.get_vector("left", "right", "up", "down")` | As in Godot: two actions' strengths as one number, or four as a vector with one round deadzone (the one you give, or the average of the four actions') |
| `Input.is_key_pressed(KEY_W)`, `Input.is_physical_key_pressed(KEY_W)` | That key held |

Name an action with a string written in the call, as in `Input.is_action_pressed("jump")`. An action the Input Map
doesn't have is refused (`PGD0027`), and the error says where to add it. A key is a `KEY_` constant written in the
call.

Any other `Input` method is refused (`PGD0025`): read an action, an axis, a vector or a key instead.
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

| You write | The match reads |
|---|---|
| `Input.IsActionPressed("fire")`, `IsActionJustPressed`, `IsActionJustReleased` | The action held, going down this tick, going up this tick |
| `Input.GetActionStrength("fire")`, `GetActionRawStrength` | How far the action is pressed, `0` to `1`, past its deadzone (the raw version ignores the deadzone) |
| `Input.GetAxis("left", "right")`, `Input.GetVector("left", "right", "up", "down")` | As in Godot: two actions' strengths as one number, or four as a vector with one round deadzone (the one you give, or the average of the four actions') |
| `Input.IsKeyPressed(Key.W)`, `Input.IsPhysicalKeyPressed(Key.W)` | That key held |
| `Input.IsMouseButtonPressed(MouseButton.Left)` | That mouse button held: `Left`, `Right`, `Middle`, `Xbutton1` or `Xbutton2` |

An action the Input Map doesn't have is refused (`PGC0006`). A key, a mouse button and the deadzone of `GetVector`
must be constants written in the call (`PCS0522`). Any other `Godot.Input` method is refused, and the error lists the
ones you can use.

In a test without a window, press keys with `Input.ParseInputEvent`: see [Testing your game](../../testing/README.md).
{% endtab %}
{% endtabs %}

## Next

- [The camera, the pointer and touch](camera-and-pointer.md): aim through the owner's camera.
- [Your own input type](your-own-input.md): combine several devices into one input, or set it from your own script.
