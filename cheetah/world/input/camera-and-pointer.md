---
description: Aim through the owner's camera and pointer in simulated code, and read fingers on a touch screen.
---

# The camera, the pointer and touch

Aiming with the mouse means asking a camera where the pointer is in the world. The camera belongs to one player's
machine, and every player's screen is a different size, so the simulation can't simply read it on every machine.
Instead, the owner's machine works the answer out each frame and sends it as part of that player's input. Every other
machine uses what was sent, so an object aims the same way everywhere.

You still write the camera calls you know. This page shows which ones work and what to write when one is refused.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
In Three.js, simulated code doesn't ask a camera. Read the mouse, the pointer and the first finger in your input
class's `sample` method (`devices.mouse.position`, `devices.pointer`), and send what they mean in its fields. See
[Your own input type](your-own-input.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Aiming through the camera

```csharp
public class Turret : SimulatedIdentity
{
    public Vector3 target;
    public Quaternion facing;

    [Simulate, With(typeof(Owner))]
    void OnTick()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        facing = Quaternion.LookRotation(ray.direction);
        if (Physics.Raycast(ray, out RaycastHit hit)) target = hit.point;
    }
}
```

**In simulated code, `Camera.main` is Unity's main camera on the machine of the object's owner.** Unity picks it by the
**MainCamera** tag. Giving a player ownership doesn't switch cameras.

What your code asks of it (a ray through the pointer, a place in the world under it, a fraction of the screen) is
worked out by Unity on that player's machine every frame, and sent as that player's input. Every other machine uses
what the owner's machine sent, so the turret turns the same way everywhere. The raycast after it is the simulation's
own, against the simulation's bodies.

This works for any expression made of:

- `Camera.main`;
- the pointer: `Input.mousePosition`, `Mouse.current.position`, `Pointer.current.position`;
- the screen's size: `Screen.width`, `Screen.height`;
- what a camera works out: `ScreenPointToRay`, `ScreenToWorldPoint`, `ScreenToViewportPoint`, `WorldToScreenPoint`,
  and the viewport versions;
- numbers and Unity's vector math.

Keep the answer in a local and use it however you like. You add nothing to your scene for this, and it works the same
in a player build. The same expression written twice is sent once.

## A camera the player turns

Turn the camera in a plain script, every frame. The camera isn't part of the match, so it never waits for a tick, and a
correction never moves its aim:

{% code title="PlayerCamera.cs" %}
```csharp
public class PlayerCamera : MonoBehaviour              // plain Unity, on the camera tagged MainCamera
{
    public float sensitivity = 2f;
    float yaw, pitch;

    void LateUpdate()
    {
        yaw += Input.GetAxisRaw("Mouse X") * sensitivity;
        pitch = Mathf.Clamp(pitch - Input.GetAxisRaw("Mouse Y") * sensitivity, -89f, 89f);
        transform.rotation = Quaternion.Euler(pitch, yaw, 0f);
    }
}
```
{% endcode %}

Simulated code reads where it looks from `Camera.main.transform`:

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;
    public Vector3 aim;

    [Simulate, With(typeof(Owner))]
    void OnTick()                                       // the owner's camera, sent as their input
    {
        Quaternion facing = Quaternion.Euler(0f, Camera.main.transform.eulerAngles.y, 0f);
        Vector3 move = new Vector3(Input.GetAxisRaw("Horizontal"), 0f, Input.GetAxisRaw("Vertical"));
        transform.localPosition += facing * move.normalized * speed * Match.deltaTime;
        transform.localRotation = facing;
        aim = Camera.main.transform.forward;
    }
}
```

You can read `position`, `rotation`, `eulerAngles`, `forward`, `right`, `up`, their `local` forms and the scales, and
call `TransformDirection` and `InverseTransformDirection`. `Transform cam = Camera.main.transform;` works too, in a
local or in a field set in `Start`.

**Only what your code reads is sent.** The camera's rotation goes as angles, once, however many ways you read it:
`eulerAngles.y` is one number, `forward` is two, and any mix with `rotation`, `right` or `up` is three. The vectors are
worked out from those angles on every machine. `position` adds three numbers more, so leave it out when you only need
the direction.

## When there is no camera yet

Keep the player's camera active, enabled and tagged **MainCamera**. While `Camera.main` is unavailable, positions read
zero and directions point along Z. If sampling finds no camera in two frames in a row, Cheetah warns once per Play
session.

When a guest joins, the match can run ticks before the first camera sample arrives. Zero angles give a forward
direction of +Z. If a lobby camera is still tagged **MainCamera**, the first samples can point wherever that camera
looks. Even a verified tick with fire held can carry the lobby camera's aim.

How you deal with that depends on the game:

- **If a glider shoots straight ahead and its camera simply follows it**, use `Vector3 forward = transform.forward;` in
  the glider's simulation, after applying that tick's turn. The shot follows the glider from its first tick, including
  after a respawn. Keep the camera switch in the local view.
- **If the player can aim independently**, keep using camera input, and enable firing only once the intended camera is
  active and selected as `Camera.main` on the owner's machine. Neither a fixed delay in ticks nor a test against +Z
  tells you which camera supplied a sample.

## What is refused

Each of these is an error that tells you what to write instead:

- **A pixel position kept in a field** (`at = Input.mousePosition;`). Another player's screen is a different size.
  Keep what the position means: a place in the world, a ray, or a fraction of the screen
  (`Input.mousePosition.x / Screen.width`). A pixel position read in a tick and kept in a local is fine.
- **A camera held in a field** (`public Camera eye;`) that is any camera but `Camera.main`. Ask `Camera.main` instead.
  A field your code only ever gives `Camera.main` (`cam = Camera.main;` in `Start`, or
  `if (cam == null) cam = Camera.main;`) is that camera, and compiles. A field the Inspector shows needs
  `cam = Camera.main;` in an `[On<Events.EarlySpawned>]` or `[On<Events.Spawned>]` method, as a statement of its own,
  which replaces the Inspector's camera. A camera of each object's own belongs in plain C# (a MonoBehaviour), which can
  call a `[Command]` with what it found.
- **The camera in a `[Command]`.** A command runs with what a player sent. Ask the camera where you call the command,
  and send the answer as a parameter.
- **The camera in a coroutine, or in a method run later by `Invoke`.** Input belongs to a tick. Keep what the coroutine
  needs in a field that a `[Simulate]` method sets.
- **Changing the camera** (`Camera.main.transform.position = ...;`). It is Unity's object. Do it in a plain script, a
  `[View]` method or `View(() => ...)`.
- **The rest of its Transform** (`parent`, `TransformPoint` of a simulated value). The error gives the line to write.

## Touch

Fingers on a touch screen are read with Unity's touch calls, and like keys they are the owner's:

```csharp
public class Swiper : SimulatedIdentity
{
    public Vector2 dragged;
    public int taps;
    public Vector3 aim;

    [Simulate, With(typeof(Owner))]
    void OnTick()
    {
        if (Input.touchCount > 0)
        {
            Touch touch = Input.GetTouch(0);
            if (touch.phase == TouchPhase.Moved) dragged += touch.deltaPosition;
        }
        foreach (Touch each in Input.touches)
            if (each.phase == TouchPhase.Began) taps++;
        Ray ray = Camera.main.ScreenPointToRay(Input.GetTouch(0).position);
        aim = ray.direction;
    }
}
```

| You write | The simulation reads |
|---|---|
| `Input.touchCount`, `Input.touches.Length` | The fingers on the owner's screen this tick, counting one that is lifting |
| `Input.GetTouch(n)`, `Input.touches[n]`, `foreach (Touch t in Input.touches)` | The nth finger, the first to touch coming first |
| A touch's `phase`, `deltaPosition`, `fingerId` | Began, Moved, Stationary or Ended this tick; how far it moved since the last tick, in pixels; its slot, 0 to 9, which stays the same while it touches |
| `Input.touchSupported` | Whether the owner's machine has a touch screen |
| `Touchscreen.current.primaryTouch.press.wasPressedThisFrame`, `.delta.ReadValue()`, `.touchId`, `.phase`, `touches[i]` | The same, by the Input System's names |

**A finger's position** is on the owner's screen, like the mouse's. Asked of `Camera.main` (a ray, a place in the
world), it is worked out on the owner's machine and sent. That works for a finger chosen by a number you write
(`Input.GetTouch(0)`, or a local given that number) or for the primary touch. A `[View]` method reads the position as
it is.

### What is refused

- **A finger's `tapCount`, `pressure`, `radius`, `type` or `deltaTime`.** These aren't sent. Count taps in a field of
  your own (`if (touch.phase == TouchPhase.Began) taps++;`).
- **A finger's position by a number worked out at run time** (`Input.GetTouch(i).position` in a loop), or a slot's
  (`Touchscreen.current.touches[i].position`). Ask it of a finger chosen by a number you write, or of the primary touch.
- **A finger as a value** (handed to a method, kept in a field). Read what you need of it where you use it, or name it
  with a local (`Touch touch = Input.GetTouch(0);`).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Aiming through the camera

**In simulated code, the viewport's camera is the camera of the player who owns the node**, on that player's machine,
and the viewport's mouse position is that player's pointer. A node nobody owns reads the host's camera.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="aimer.gd" %}
```gdscript
class_name Aimer
extends SimulatedIdentity

var target := Vector3.ZERO


func _ready() -> void:
	Simulated.on(tick, _aim)


func _aim(_delta: float) -> void:
	var camera := get_viewport().get_camera_3d()
	var mouse := get_viewport().get_mouse_position()
	var from := camera.project_ray_origin(mouse)
	var to := from + camera.project_ray_normal(mouse) * 100.0
	var space := get_world_3d().direct_space_state
	var hit := space.intersect_ray(PhysicsRayQueryParameters3D.create(from, to))
	if hit:
		target = hit.position
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Aimer.cs" %}
```csharp
public partial class Aimer : SimulatedIdentity
{
    public Vector3 AimFrom, AimAlong;
    public Vector2 Share;

    [Simulate, With(typeof(Owner))]
    void Aim()
    {
        var camera = GetViewport().GetCamera3D();
        var mouse = GetViewport().GetMousePosition();
        AimFrom = camera.ProjectRayOrigin(mouse);
        AimAlong = camera.ProjectRayNormal(mouse);
        Share = mouse / GetViewport().GetVisibleRect().Size;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
What your code asks of the camera and the pointer (a ray through the pointer, a place in the world under it, a
fraction of the screen) is worked out on the owner's machine every frame and sent as the owner's input. Every other
machine uses what the owner's machine sent, so the node aims the same way everywhere. A query after it is the match's
own, against the match's bodies.

This works for any expression made of the viewport's camera, the pointer, the screen's size, what a camera works out,
the camera's own numbers (its field of view, a 2D camera's zoom), numbers and Godot's vector math. Keep the answer in a
local and use it however you like. You add nothing to your scene for this, and it works the same in an exported game.
The same expression written twice is sent once.

Make the camera that shows the player's view current. In a scene with no current camera the values read zero, and the
Output panel says so once.

On a delayed join, the server can run the player's first ticks before it receives any camera input. Even with a
current camera, the ray direction can then be zero. If you save the first aim, wait for a nonzero direction before you
set the flag that marks it as recorded. The ray origin alone can't tell you when to start, because a camera can sit at
the world origin.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
| What you ask | How you write it |
|---|---|
| The camera and the pointer | `get_viewport().get_camera_3d()`, `get_viewport().get_mouse_position()` |
| The screen's size | `get_viewport().get_visible_rect().size`, `get_viewport_rect().size` |
| What a camera works out | `project_ray_origin`, `project_ray_normal`, `project_position`, `unproject_position`, `is_position_behind`, a 2D camera's `get_screen_center_position` |
| The camera's numbers | `fov`, `zoom` |
| The pointer in the 2D world | `get_global_mouse_position()`, through the owner's `Camera2D` |

## What is refused

Each of these is an error that tells you what to write instead:

- **A pixel position kept in a variable of the node** (`at = get_viewport().get_mouse_position()`). Another player's
  screen is a different size. Keep what it means: a place in the world (`camera.project_position(mouse, 10.0)`), a
  ray, or a fraction of the screen (`mouse / get_viewport().get_visible_rect().size`). A pixel position kept in a local
  is fine.
- **Something the match holds, asked of the camera** (`camera.unproject_position(position)`). The owner's machine works
  the camera out before the tick, so you can only ask it about numbers and about what the camera and the pointer say.
  Ask about the world position the other way around, or show it in a view.
- **Godot's own members of the camera node** (`camera.global_position`). The camera belongs to the player's machine.
  Use what it works out (`project_ray_origin`), or read it in a view.
- **The camera in a handler for the whole match** (`Simulated.player_joined`), **after an `await`**, or **in a
  command**. None of these is one player's tick. Ask the camera in a tick, or where you send the command, and pass the
  answer along.
{% endtab %}
{% tab title="Godot C#" %}
| What you ask | How you write it |
|---|---|
| The camera and the pointer | `GetViewport().GetCamera3D()`, `GetViewport().GetMousePosition()` |
| The screen's size | `GetViewport().GetVisibleRect().Size`, `GetViewportRect().Size` |
| What a camera works out | `ProjectRayOrigin`, `ProjectRayNormal`, `ProjectPosition`, `UnprojectPosition`, `IsPositionBehind`, a 2D camera's `GetScreenCenterPosition` |
| The camera's numbers | `Fov`, `Zoom`, and `Mathf` over them |
| The pointer in the 2D world | `GetGlobalMousePosition()`, through the owner's `Camera2D` |

## What is refused

Each of these is an error that tells you what to write instead:

- **A pixel position kept in a field** (`At = GetViewport().GetMousePosition();`). Another player's screen is a
  different size. Keep a place in the world (`camera.ProjectPosition(mouse, 10f)`), a ray, or a fraction of the
  screen. A pixel position kept in a local is fine.
- **The camera in a `[Command]`.** Ask the camera where you call the command, and send the answer as a parameter.
- **The camera node's other members** (`camera.GlobalPosition`). The camera belongs to the player's machine. Use what
  it works out, or read it in a `[View]`.
{% endtab %}
{% endtabs %}

## Next

- [Your own input type](your-own-input.md): send exactly the values you choose, worked out by your own code.
- [Taps, holds and late input](presses-and-holds.md): what can happen to a press on its way to the server.
