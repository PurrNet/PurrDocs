---
description: "API reference of Cheetah for Godot. The match's 3D physics: bodies, colliders, joints, cars and queries."
---

# 3D physics

To learn how to use this, read [Physics](../../world/physics/README.md).

{% version range=">=0.52.0" %}
## PurrCar

`class PurrCar extends SimulatedComponent`

Drives the VehicleBody3D it is a child of. In simulated code, give it the pedals each tick: `car.throttle`, `car.steer`, `car.brake`, `car.handbrake`. It tells the car's wheels the rest, so leave the car's own `engine_force`, `steering` and `brake` alone. The engine drives the wheels with Use As Traction, and the ones with Use As Steering steer.

It has everything [`SimulatedComponent`](match.md#simulatedcomponent) has, and:

| Property | What it is |
|---|---|
| `top_speed = 40.0` | How fast the car goes at most, in meters a second. 40 is 144 km/h. |
| `reverse_speed = 10.0` | How fast the car goes backwards at most. |
| `acceleration = 8.0` | How quickly the car gains speed from standing. It gains less the closer it is to its top speed. |
| `braking = 12.0` | How quickly the brake takes speed off, as far as the tires hold. |
| `steer_angle = 35.0` | How far the wheels steer when the car stands. |
| `steer_angle_at_top_speed = 8.0` | How far the wheels steer at top speed. Less keeps a fast car from spinning. |
| `steer_speed = 150.0` | How quickly the wheels turn there, in degrees a second. |
| `anti_roll = 0.5` | How much the car resists leaning in a turn: 0 only by its springs, 1 twice as much. |
| `downforce = 0.0` | What presses the car onto the road at top speed: 1 is its own weight again. |
| `throttle = 0.0` | -1 to 1. Below 0 the car brakes while it still goes forward, and then goes backwards. |
| `steer = 0.0` | -1 to 1. Above 0 is to the left, as VehicleBody3D's steering is. |
| `brake = 0.0` | 0 to 1. |
| `handbrake = false` | Locks the wheels that don't steer, so the tail slides out. |
| `speed = 0.0` | How fast the car goes forward, in meters a second: below 0 backwards. Read it anywhere, for a dashboard or a sound. |
{% endversion %}

## PurrJoint3D

`class PurrJoint3D extends Node`

Makes a Godot `Joint3D` breakable, or rigid with `fixed`. Add a `PurrJoint3D` as a child of the joint, or set the metadata `purr_break_force` and `purr_break_torque` on it. When it breaks, both bodies get [`SimulatedRigidBody3D.joint_broke`](match.md#simulatedrigidbody3d) (GDScript) or `[On&lt;Events.JointBroke&gt;]` (C#).

| Property | What it is |
|---|---|
| `break_force: float = 0.0` | Force in newtons that breaks the joint. 0 never breaks. |
| `break_torque: float = 0.0` | Torque in newton-meters that breaks the joint. 0 never breaks. |
| `fixed: bool = false` | Makes the parent joint fully rigid. |

## PurrMeshCollider

`class PurrMeshCollider extends Object`

Sets a 3D triangle mesh collider from simulated code.

```gdscript
PurrMeshCollider.set_mesh(self, mesh)
PurrMeshCollider.set_triangles(self, vertices, indices)
PurrMeshCollider.clear(self)
```

| Method | What it does |
|---|---|
| `static set_mesh(target: Node, mesh: Geometry.MeshData) -> void` | `target` collides as this mesh from now on. Simulated code only. |
| `static set_triangles(target: Node, vertices: Array[Vector3], indices: Array[int]) -> void` | `target` collides as these triangles from now on: three indices into `vertices` each. Simulated code only. |
| `static clear(target: Node) -> void` | Removes the mesh, so nothing collides with it. Simulated code only. |
