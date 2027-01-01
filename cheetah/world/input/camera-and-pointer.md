---
description: Aim with the owner's camera and mouse in simulated code, and read fingers on a touch screen.
---

# Camera, pointer and touch

{% tabs %}
{% tab title="Unity" %}
In simulated code, `Camera.main` and `Input.mousePosition` are those of the player who owns the object. Their machine sends the ray or the direction your code asks for, so everyone sees the same aim.

## Aim with the mouse

This turret looks at whatever is under its owner's mouse:

```csharp
public class Turret : SimulatedIdentity
{
    [Simulate]
    void Aim()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        if (!Physics.Raycast(ray, out RaycastHit hit)) return;
        Vector3 way = hit.point - transform.localPosition;
        transform.localRotation = Quaternion.LookRotation(way);
    }
}
```

## Move where the camera looks

This character walks in the direction its owner's camera faces:

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;

    [Simulate]
    void Move()
    {
        float yaw = Camera.main.transform.eulerAngles.y;
        transform.localRotation = Quaternion.Euler(0f, yaw, 0f);

        float x = Input.GetAxisRaw("Horizontal"), z = Input.GetAxisRaw("Vertical");
        Vector3 way = transform.localRotation * new Vector3(x, 0f, z).normalized;
        transform.localPosition += way * speed * Match.deltaTime;
    }
}
```

Turn the camera itself in an ordinary script, in `LateUpdate`. It then follows the mouse instantly, and a [correction](../../how-it-works.md) never moves it.

## Read touches

```csharp
public class Swiper : SimulatedIdentity
{
    public Vector2 dragged;
    public int taps;

    [Simulate]
    void OnTick()
    {
        if (Input.touchCount == 0) return;
        Touch touch = Input.GetTouch(0);
        if (touch.phase == TouchPhase.Began) taps++;
        if (touch.phase == TouchPhase.Moved) dragged += touch.deltaPosition;
    }
}
```

`Touchscreen.current` works too. To aim with a finger, pass its position to the camera: `Camera.main.ScreenPointToRay(Input.GetTouch(0).position)`.
{% endtab %}
{% tab title="Godot" %}
In simulated code, the viewport's camera and mouse are those of the player who owns the node. Their machine sends the ray your code asks for, so everyone sees the same aim.

## Aim with the mouse

This node finds the place under its owner's mouse:

{% code title="aimer.gd" %}
```gdscript
class_name Aimer
extends SimulatedIdentity

var target := Vector3.ZERO


#@simulate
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

In 2D, `get_global_mouse_position()` gives you the place right away.

## What you can read

| What | How you write it |
|---|---|
| The camera | `get_viewport().get_camera_3d()` |
| The mouse, in pixels | `get_viewport().get_mouse_position()` |
| The mouse in the 2D world | `get_global_mouse_position()` |
| The screen's size | `get_viewport_rect().size`, `get_viewport().get_visible_rect().size` |
| From the screen to the world | The camera's `project_ray_origin`, `project_ray_normal`, `project_position` |
| From the world to the screen | The camera's `unproject_position`, `is_position_behind` |
| The camera's own values | `fov`, and a 2D camera's `zoom` and `get_screen_center_position()` |

You can combine them with numbers and vector math.
{% endtab %}
{% tab title="Godot C#" %}
In simulated code, the viewport's camera and mouse are those of the player who owns the node. Their machine sends the ray your code asks for, so everyone sees the same aim.

## Aim with the mouse

This node finds the place under its owner's mouse:

{% code title="Aimer.cs" %}
```csharp
public partial class Aimer : SimulatedIdentity
{
    public Vector3 Target;

    [Simulate]
    void Aim()
    {
        var camera = GetViewport().GetCamera3D();
        var mouse = GetViewport().GetMousePosition();
        var from = camera.ProjectRayOrigin(mouse);
        var to = from + camera.ProjectRayNormal(mouse) * 100f;
        var query = PhysicsRayQueryParameters3D.Create(from, to);
        var hit = GetWorld3D().DirectSpaceState.IntersectRay(query);
        if (hit.Count > 0) Target = hit["position"].AsVector3();
    }
}
```
{% endcode %}

In 2D, `GetGlobalMousePosition()` gives you the place right away.

## What you can read

| What | How you write it |
|---|---|
| The camera | `GetViewport().GetCamera3D()` |
| The mouse, in pixels | `GetViewport().GetMousePosition()` |
| The mouse in the 2D world | `GetGlobalMousePosition()` |
| The screen's size | `GetViewportRect().Size`, `GetViewport().GetVisibleRect().Size` |
| From the screen to the world | The camera's `ProjectRayOrigin`, `ProjectRayNormal`, `ProjectPosition` |
| From the world to the screen | The camera's `UnprojectPosition`, `IsPositionBehind` |
| The camera's own values | `Fov`, and a 2D camera's `Zoom` and `GetScreenCenterPosition()` |

You can combine them with numbers, `Mathf` and vector math.
{% endtab %}
{% tab title="Three.js" %}
Your camera is on the page, not in the match. So find the place under the mouse on the page, and send it as input.

## Aim with the mouse

This turret turns toward a point:

{% code title="turret.ts" %}
```ts
import { absolute, Input, Quat, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Aim extends Input {
    @absolute target = Vec3.forward;
}

export class Turret extends Simulated {
    @simulate look(aim: Aim) {
        this.rotation = Quat.lookRotation(aim.target.sub(this.position));
    }
}
```
{% endcode %}

The page finds the point on the ground with Three.js's own `Raycaster`:

{% code title="aim.ts" %}
```ts
import * as THREE from "three";
import { Vec3, type Simulation } from "@purrnet/cheetah";
import { Aim } from "./turret.js";

export function aimWithMouse(sim: Simulation, camera: THREE.Camera) {
    const aim = new Aim();
    const raycaster = new THREE.Raycaster();
    const ground = new THREE.Plane(new THREE.Vector3(0, 1, 0));
    const hit = new THREE.Vector3();

    addEventListener("pointermove", (e) => {
        const x = (e.clientX / innerWidth) * 2 - 1;
        const y = 1 - (e.clientY / innerHeight) * 2;
        raycaster.setFromCamera(new THREE.Vector2(x, y), camera);
        if (!raycaster.ray.intersectPlane(ground, hit)) return;
        aim.target = new Vec3(hit.x, hit.y, hit.z);
        sim.setInput(aim);
    });
}
```
{% endcode %}

Call `aimWithMouse(sim, camera)` once, after your game has loaded. `@absolute` keeps the last target while no new one arrives. [Your own input type](your-own-input.md) explains it.

## Read a finger

In your input class's `sample` method, `devices.pointer` is the mouse or the first finger:

```ts
sample(devices: Devices) {
    this.tap = devices.pointer.press.down;
    this.drag = devices.pointer.delta;
}
```

For more fingers, use the page's own touch events and `sim.setInput`.
{% endtab %}
{% tab title="Unreal" %}
See [Input in Unreal](../../unreal/input.md#aim-with-the-camera) for the camera, the mouse and fingers.
{% endtab %}
{% endtabs %}

## Good to know

* **Don't store a position in pixels.** Every player's screen has a different size. Store a place in the world or a direction.

{% tabs %}
{% tab title="Unity" %}
* **Tag the player's camera `MainCamera`,** and keep it enabled. Without one, positions are zero and directions point along Z.
* **A joining player's camera can be missing for the first few ticks.** For a shot that goes straight ahead, use `transform.forward` instead of the camera.
* **In a [view](../../simulated-code/views.md),** `Camera.main` is this player's own camera.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Make the player's camera current.** Without a current camera, the values are zero.
* **A joining player's camera can be missing for the first few ticks.** The ray's direction is then zero, so check for that before you use the aim.
{% endtab %}
{% endtabs %}

## Next

* [Your own input type](your-own-input.md): send values that your own script calculates.
* [More about the camera and touch](camera-and-pointer/details.md): errors and special cases.
* [Raycasts and queries](../physics/queries.md): find what a ray hits.
