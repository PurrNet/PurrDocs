---
description: What simulated code can read of the camera, the pointer and touches, and the errors you may see.
---

# More about the camera and touch

Look things up here. [Camera, pointer and touch](../camera-and-pointer.md) shows the basics.

{% tabs %}
{% tab title="Unity" %}
## What you can read

| What | How you write it |
|---|---|
| The mouse, in pixels | `Input.mousePosition`, `Mouse.current.position`, `Pointer.current.position` |
| The screen's size | `Screen.width`, `Screen.height` |
| From the screen to the world | The camera's `ScreenPointToRay`, `ScreenToWorldPoint`, `ViewportPointToRay` |
| From the world to the screen | The camera's `WorldToScreenPoint`, `WorldToViewportPoint` |
| Where the camera is | Its transform's `position`, `rotation`, `eulerAngles`, `forward`, `right`, `up` |
| A direction, turned by the camera | Its transform's `TransformDirection`, `InverseTransformDirection` |

You can combine them with numbers and Unity's vector math. Only the results your code uses are sent. `eulerAngles.y` sends one number, `forward` sends two and `position` sends three.

## Touches

| You write | You get |
|---|---|
| `Input.touchCount` | How many fingers are on the owner's screen |
| `Input.GetTouch(n)`, `Input.touches` | One finger, or all of them. The first to touch comes first |
| `touch.phase` | Began, Moved, Stationary or Ended this tick |
| `touch.position` | Where it is. Pass it to `Camera.main` to aim |
| `touch.deltaPosition` | How far it moved since the last tick, in pixels |
| `touch.fingerId` | Its number, 0 to 9, which stays the same while it touches |
| `Touchscreen.current.primaryTouch`, `touches[i]` | The same, with the Input System's names |

* **A lifting finger comes last.** If the first finger lifts while a second one stays, `GetTouch(0)` is the second one.
* **A canceled touch** reads as Ended.

## If you get an error

| What you wrote | What to do |
|---|---|
| `at = Input.mousePosition;` in a field | Store a place in the world, or a part of the screen: `Input.mousePosition.x / Screen.width` |
| `public Camera eye;` | Use `Camera.main`. For another camera, read it in a `MonoBehaviour` and send [your own input](../your-own-input.md) |
| The camera in a `[Command]` | Read it where you send the command, and pass the result as a parameter |
| The camera in a coroutine or an `Invoke` method | Store the result in a field in a `[Simulate]` method, and read that field |
| `Camera.main.transform.position = ...;` | Move the camera in an ordinary script or a `[View]` method |
| A finger's `tapCount`, `pressure`, `radius` or `type` | They aren't sent. Count taps yourself with `TouchPhase.Began` |
| `Input.GetTouch(i).position` in a loop | Write the number of the finger: `Input.GetTouch(0).position` |

A field can hold the camera if your code only ever sets it to `Camera.main`: `cam = Camera.main;` in `Start`.
{% endtab %}
{% tab title="Godot" %}
## If you get an error

| What you wrote | What to do |
|---|---|
| `at = get_viewport().get_mouse_position()` in a shared field | Store a place in the world (`camera.project_position(mouse, 10.0)`), or a part of the screen (`mouse / get_viewport().get_visible_rect().size`) |
| `camera.unproject_position(position)` | The camera can't be asked about the match. Do it in a [view](../../../simulated-code/views.md) |
| `camera.global_position` | Use `camera.project_ray_origin(mouse)`, or read it in a view |
| The camera in a command, after an `await` or in `player_joined` | Read it in a tick, or where you send the command, and pass the result on |
{% endtab %}
{% tab title="Godot C#" %}
## If you get an error

| What you wrote | What to do |
|---|---|
| `At = GetViewport().GetMousePosition();` in a shared field | Store a place in the world (`camera.ProjectPosition(mouse, 10f)`), or a part of the screen (`mouse / GetViewport().GetVisibleRect().Size`) |
| `camera.GlobalPosition` | Use `camera.ProjectRayOrigin(mouse)`, or read it in a `[View]` method |
| The camera in a `[Command]` | Read it where you send the command, and pass the result as a parameter |
{% endtab %}
{% tab title="Three.js" %}
* **`devices.mouse.position` and `devices.pointer.position`** are in pixels from the bottom left of the game's element. Three.js's `Raycaster` wants -1 to 1 instead.
* **Send the result, not the pixels.** Other players' screens and cameras are different from yours.
{% endtab %}
{% tab title="Unreal" %}
See [More about input in Unreal](../../../unreal/input/details.md).
{% endtab %}
{% endtabs %}

## Next

* [Camera, pointer and touch](../camera-and-pointer.md): the basics.
* [Your own input type](../your-own-input.md): send values that your own script calculates.
