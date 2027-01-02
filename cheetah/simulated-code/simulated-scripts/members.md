---
description: The fields and methods that every simulated object already has.
---

# What every simulated object has

Every simulated object already has these. Give your own fields and methods other names.

{% tabs %}
{% tab title="Unity" %}
| Name | What it is |
|---|---|
| `owner` | The player who owns the object, or `default` for nobody ([Ownership](../ownership.md)) |
| `isOwner` | True on the owner's machine, false on the others. For views and plain scripts |
| `GiveOwnership(player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(value)` | Sends an event to this object ([Events](../events.md)) |
| `entity` | The object's ID in the match |
{% endtab %}
{% tab title="Godot" %}
| Name | What it is |
|---|---|
| `owner_id` | The player who owns the node, or 0 for nobody ([Ownership](../ownership.md)) |
| `is_owner` | True on the owner's machine, false on the others. For views and plain scripts |
| `give_ownership(player)`, `remove_ownership()` | Change the owner, in simulated code |
| `alive` | Whether the node is still in the match. For views and plain scripts |
| `entity` | The node's ID in the match. Empty until the match has the node |

It also has these signals:

| Signal | When it is emitted |
|---|---|
| `early_spawned` | The node was created, before its first tick |
| `spawned` | Everything spawned with it is ready |
| `destroyed` | The node was destroyed |
| `shown`, `hidden` | This machine starts or stops showing it ([Hiding state from players](../../multiplayer/hiding-state.md)) |
| `joint_broke` | A joint on it broke. Only on `SimulatedRigidBody3D`, `SimulatedAnimatableBody3D` and `SimulatedVehicleBody3D`, and after 0.60.0 on `SimulatedRigidBody2D` and `SimulatedAnimatableBody2D` ([Joints](../../world/physics/joints.md)) |

A `SimulatedComponent` has `owner_id`, `is_owner`, `alive` and `entity` too.

**To check a node in simulated code,** write `if target:`. It is true while the node is still in the match. Use `alive` in a view, where a destroyed node is only hidden until the server confirms it.
{% endtab %}
{% tab title="Godot C#" %}
| Name | What it is |
|---|---|
| `OwnerId` | The player who owns the node, or `default` for nobody ([Ownership](../ownership.md)) |
| `IsOwner` | True on the owner's machine, false on the others. For views and plain scripts |
| `GiveOwnership(player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(value)` | Sends an event to this node ([Events](../events.md)) |
| `Alive` | Whether the node is still in the match |
| `Entity` | The node's ID in the match |
{% endtab %}
{% tab title="Three.js" %}
| Name | What it is |
|---|---|
| `owner` | The player who owns the object, or `noPlayer` for nobody ([Ownership](../ownership.md)) |
| `isOwner` | True on the owner's machine, false on the others. For the page and `@local` handlers |
| `giveOwnership(player)`, `removeOwnership()` | Change the owner, in simulated code |
| `snap()` | Shows it at its new place instantly, without sliding there ([Teleport](../spawning/teleporting.md)) |
| `destroy()` | Destroys it, in simulated code |
| `alive` | Whether it is still in the match: `if (!this.target?.alive) return;` |
{% endtab %}
{% tab title="Unreal" %}
| Name | What it is |
|---|---|
| `OwnerId` | The player who owns the Actor, or `FPlayerID()` for nobody ([Ownership](../ownership.md)). It isn't Unreal's `Owner` |
| `IsOwner()` | True on the owner's machine, false on the others. For local code |
| `GiveOwnership(Player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(Event)` | Sends an event to this Actor ([Events](../events.md)) |
| `SendCommand<&AClass::Method>(...)` | Sends a [command](../commands.md) |
{% endtab %}
{% endtabs %}

## Next

* [Ownership](../ownership.md): who controls an object.
* [Find other objects](../spawning/finding-objects.md): work with another object.
