---
description: Aim with the owner's camera and mouse in simulated code, and read fingers on a touch screen.
---

# Camera, pointer and touch

Aim with the mouse, move where the camera looks, and read fingers on a touch screen, all from simulated code. You write the camera calls you already know.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
In Three.js, simulated code doesn't ask a camera. Read the mouse, the pointer and the first finger in your input class's `sample` method (`devices.mouse.position`, `devices.pointer`). Send what they mean in its fields. See [Your own input type](your-own-input.md).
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
## Aim with the mouse

This turret points at what is under its player's mouse:

```csharp
public class Turret : SimulatedIdentity
{
    public Vector3 target;
    public Quaternion facing;

    [Simulate]
    void OnTick()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        facing = Quaternion.LookRotation(ray.direction);
        if (Physics.Raycast(ray, out RaycastHit hit)) target = hit.point;
    }
}
```

**In simulated code, `Camera.main` is the main camera of the player who owns the object.** That player's machine works out the ray every frame and sends it with their input. Every other machine uses the ray that was sent, so the turret points the same way everywhere.

The raycast after it runs in the match, against the match's bodies.

You add nothing to your scene for this. It works the same in a player build. Unity finds the main camera by its **MainCamera** tag, so tag the player's camera. Giving a player ownership doesn't switch cameras.

## Turn the camera with the mouse

Turn the camera in a plain script, every frame. The camera isn't part of the match, so it never waits, and a correction never moves its aim:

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

## Move where the camera looks

Read the camera's direction from `Camera.main.transform` in simulated code:

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;
    public Vector3 aim;

    [Simulate]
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

You can read:

* `position`, `rotation`, `eulerAngles`, `forward`, `right`, `up`, their `local` forms, and the scales;
* `TransformDirection` and `InverseTransformDirection`.

`Transform cam = Camera.main.transform;` works too, in a local variable or in a field set in `Start`.

## Read touches

Read fingers with Unity's touch calls. Like keys, they are the owner's:

```csharp
public class Swiper : SimulatedIdentity
{
    public Vector2 dragged;
    public int taps;
    public Vector3 aim;

    [Simulate]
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

| You write | You get |
|---|---|
| `Input.touchCount`, `Input.touches.Length` | The fingers on the owner's screen this *tick* (a fixed step of the match's time), counting one that is lifting |
| `Input.GetTouch(n)`, `Input.touches[n]`, `foreach (Touch t in Input.touches)` | The nth finger. The first to touch comes first |
| A touch's `phase` | Began, Moved, Stationary or Ended this tick |
| A touch's `deltaPosition` | How far it moved since the last tick, in pixels |
| A touch's `fingerId` | Its slot, 0 to 9, which stays the same while it touches |
| `Input.touchSupported` | Whether the owner's machine has a touch screen |
| `Touchscreen.current.primaryTouch.press.wasPressedThisFrame`, `.delta.ReadValue()`, `.touchId`, `.phase`, `touches[i]` | The same, by the Input System's names |

**To aim with a finger**, give its position to `Camera.main`, as in the example. Choose the finger with a number you write (`Input.GetTouch(0)`, or a local variable given that number), or use the primary touch.

A `[View]` method, which runs only on this machine, can read the position as it is.

## When there is no camera yet

Keep the player's camera active, enabled and tagged **MainCamera**. Without one, positions read zero and directions point along Z. If there is no camera for two frames in a row, Cheetah warns once per Play session.

**A joining player's first ticks can have the wrong aim.** The match can run ticks before their first camera values arrive. Those ticks read a direction of +Z. If a lobby camera is still tagged **MainCamera**, the first values come from that camera. This can happen even in a tick the server has confirmed, with fire held.

What to do depends on the game:

* **The shot goes straight ahead and the camera follows the player.** Use `Vector3 forward = transform.forward;` in the simulated code, after you apply that tick's turn. The shot is then right from the first tick, also after a respawn. Switch cameras in local code.
* **The player aims independently.** Keep using the camera. Allow firing only once the right camera is active and is `Camera.main` on the owner's machine. Waiting a fixed number of ticks, or testing for +Z, doesn't tell you which camera the aim came from.

## Details

You can build one expression from any of these:

* `Camera.main`;
* the pointer: `Input.mousePosition`, `Mouse.current.position`, `Pointer.current.position`;
* the screen's size: `Screen.width`, `Screen.height`;
* what a camera works out: `ScreenPointToRay`, `ScreenToWorldPoint`, `ScreenToViewportPoint`, `WorldToScreenPoint`, and the viewport versions;
* numbers and Unity's vector math.

Keep the answer in a local variable and use it as you like.

**Only what your code reads is sent**, and the same expression written twice is sent once:

* The camera's rotation is sent as angles. `eulerAngles.y` is one number, `forward` is two, and any mix with `rotation`, `right` or `up` is three.
* `position` adds three numbers. Leave it out when you only need the direction.

## If you get an error

Each error tells you what to write instead.

### The camera and the pointer

* **You keep a pixel position in a field** (`at = Input.mousePosition;`). Every player's screen has a different size. Keep a place in the world, a ray, or a fraction of the screen (`Input.mousePosition.x / Screen.width`). A pixel position in a local variable is fine.
* **You keep another camera in a field** (`public Camera eye;`). Use `Camera.main` instead. More on this below.
* **You use the camera in a `[Command]`.** Ask the camera where you call the command, and send the answer as a parameter.
* **You use the camera in a coroutine, or in a method run later by `Invoke`.** Input belongs to a tick. Set a field in a `[Simulate]` method, and read that field in the coroutine.
* **You change the camera** (`Camera.main.transform.position = ...;`). Do it in a plain script, a `[View]` method or `View(() => ...)`.
* **You use another member of its Transform** (`parent`, or `TransformPoint` of a simulated value). The error gives the line to write.

**A camera field** works when your code only ever gives it `Camera.main`: `cam = Camera.main;` in `Start`, or `if (cam == null) cam = Camera.main;`.

If the Inspector shows the field, write `cam = Camera.main;` as its own statement in an `[On<Events.EarlySpawned>]` or `[On<Events.Spawned>]` method. It replaces the Inspector's camera.

If each object has a camera of its own, keep it in a MonoBehaviour. That script can call a `[Command]` with what it found.

### Touches

* **A finger's `tapCount`, `pressure`, `radius`, `type` or `deltaTime`.** These aren't sent. Count taps in a field of your own: `if (touch.phase == TouchPhase.Began) taps++;`.
* **The position of a finger chosen at run time** (`Input.GetTouch(i).position` in a loop), or of a slot (`Touchscreen.current.touches[i].position`). Choose the finger with a number you write, or use the primary touch.
* **A finger kept in a field or passed to a method.** Read what you need where you use it, or name it with a local variable: `Touch touch = Input.GetTouch(0);`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Aim with the mouse

This node finds where its player's mouse points in the world:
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

    [Simulate]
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
**In simulated code, the viewport's camera and mouse are those of the player who owns the node.** That player's machine works out the answer every frame and sends it with their input. Every other machine uses what was sent, so the node aims the same way everywhere.

* A node nobody owns reads the host's camera.
* A physics query after it runs in the match, against the match's bodies.
* You add nothing to your scene for this. It works the same in an exported game.

Make the player's camera current. If the scene has no current camera, the values read zero, and the Output panel warns once.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## What you can ask

| What you ask | How you write it |
|---|---|
| The camera and the pointer | `get_viewport().get_camera_3d()`, `get_viewport().get_mouse_position()` |
| The screen's size | `get_viewport().get_visible_rect().size`, `get_viewport_rect().size` |
| What a camera works out | `project_ray_origin`, `project_ray_normal`, `project_position`, `unproject_position`, `is_position_behind`, a 2D camera's `get_screen_center_position` |
| The camera's numbers | `fov`, `zoom` |
| The pointer in the 2D world | `get_global_mouse_position()`, through the owner's `Camera2D` |
{% endtab %}
{% tab title="Godot C#" %}
## What you can ask

| What you ask | How you write it |
|---|---|
| The camera and the pointer | `GetViewport().GetCamera3D()`, `GetViewport().GetMousePosition()` |
| The screen's size | `GetViewport().GetVisibleRect().Size`, `GetViewportRect().Size` |
| What a camera works out | `ProjectRayOrigin`, `ProjectRayNormal`, `ProjectPosition`, `UnprojectPosition`, `IsPositionBehind`, a 2D camera's `GetScreenCenterPosition` |
| The camera's numbers | `Fov`, `Zoom`, and `Mathf` over them |
| The pointer in the 2D world | `GetGlobalMousePosition()`, through the owner's `Camera2D` |
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
You can combine these with numbers and Godot's vector math. Keep the answer in a local variable and use it as you like. The same expression written twice is sent once.

## A joining player's first aim

When a player joins late, the server can run their first *ticks* (fixed steps of the match's time) before any camera input arrives. The ray direction can then be zero, even with a current camera.

If you save the first aim, wait for a direction that isn't zero before you mark it as saved. Don't test the ray's origin: a camera can sit at the world origin.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## If you get an error

Each error tells you what to write instead.

* **You keep a pixel position in a variable of the node** (`at = get_viewport().get_mouse_position()`). Every player's screen has a different size. Keep a place in the world (`camera.project_position(mouse, 10.0)`), a ray, or a fraction of the screen (`mouse / get_viewport().get_visible_rect().size`). A pixel position in a local variable is fine.
* **You ask the camera about something in the match** (`camera.unproject_position(position)`). The owner's machine works the camera out before the tick, so it can use only numbers, the camera and the pointer. Work from the pointer to the world instead, or do it in a [view](../../simulated-code/views.md).
* **You read Godot's own members of the camera node** (`camera.global_position`). Use what it works out (`project_ray_origin`), or read it in a view.
* **You use the camera outside one player's tick**: in a handler for the whole match (`Simulated.player_joined`), after an `await`, or in a command. Ask the camera in a tick, or where you send the command, and pass the answer along.
{% endtab %}
{% tab title="Godot C#" %}
## If you get an error

Each error tells you what to write instead.

* **You keep a pixel position in a field** (`At = GetViewport().GetMousePosition();`). Every player's screen has a different size. Keep a place in the world (`camera.ProjectPosition(mouse, 10f)`), a ray, or a fraction of the screen. A pixel position in a local variable is fine.
* **You use the camera in a `[Command]`.** Ask the camera where you call the command, and send the answer as a parameter.
* **You read the camera node's other members** (`camera.GlobalPosition`). Use what the camera works out, or read it in a `[View]` method.
{% endtab %}
{% endtabs %}

## Next

* [Your own input type](your-own-input.md): send values that your own code works out.
* [Taps, holds and late input](presses-and-holds.md): what can happen to a press on its way to the server.
