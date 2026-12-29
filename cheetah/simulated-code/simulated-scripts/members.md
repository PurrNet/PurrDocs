---
description: The fields and methods that every simulated object already has.
---

# What every simulated object has

These names are taken, so give your own fields and methods other names.

{% tabs %}
{% tab title="Unity" %}
| Name | What it is |
|---|---|
| `owner` | The player who owns the object. `default` for nobody |
| `isOwner` | Whether this machine's player owns it. For views and plain C# |
| `GiveOwnership(player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `entity` | Its entity: the object as the match knows it |
{% endtab %}
{% tab title="Godot" %}
| Name | What it is |
|---|---|
| `owner_id` | The player who owns the node, or 0 for nobody ([Ownership](../ownership.md)) |
| `is_owner` | Whether this machine's player owns it. For plain code and views |
| `alive` | For plain code and views. A destroyed node is hidden first because a correction can bring it back. In simulated code, use `is_instance_valid(target)` to check for a nonempty reference |
| `entity` | Which of the match's entities the node shows. Empty until the match makes it |
| `give_ownership(player)`, `remove_ownership()` | Change the owner, in simulated code |
| `tick` | The signal of every tick. `#@simulate` runs a function on it |
| `early_spawned`, `spawned`, `destroyed` | Signals: the node is made (before its first tick), is in the match, is gone |
| `shown`, `hidden` | Signals: this machine starts or stops showing it ([Hiding state from players](../../multiplayer/hiding-state.md)) |
| `joint_broke` | A signal of `SimulatedRigidBody3D` and `SimulatedAnimatableBody3D`: a joint on it broke ([Physics](../../world/physics/README.md)) |

A `SimulatedComponent` has `owner_id`, `is_owner`, `alive` and `entity` too.
{% endtab %}
{% tab title="Godot C#" %}
| Name | What it is |
|---|---|
| `OwnerId` | The player who owns the node, `default` for nobody ([Ownership](../ownership.md)) |
| `IsOwner` | Whether this machine's player owns it. For plain code and views |
| `Alive` | Whether the node is still in the match |
| `Entity` | Which of the match's entities the node shows |
| `GiveOwnership(player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(value)` | Sends an event to this node ([Events](../events.md)) |
{% endtab %}
{% tab title="Three.js" %}
| Name | What it is |
|---|---|
| `owner` | The player who owns the object. `noPlayer` for nobody |
| `isOwner` | Whether this machine's player owns it. For the page and `@local` handlers |
| `giveOwnership(player)`, `removeOwnership()` | Change the owner, in simulated code |
| `snap()` | Show it at its new place at once ([Teleport](../spawning/teleporting.md)) |
| `destroy()` | Remove it from the match |
{% endtab %}
{% tab title="Unreal" %}
| Name | What it is |
|---|---|
| `OwnerId` | The player who owns the Actor. `FPlayerID()` for nobody. `AActor` already has an `Owner` of its own |
| `IsOwner()` | Whether this machine's player owns it. For local code |
| `GiveOwnership(Player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(Event)` | Sends an event to this Actor ([Events](../events.md)) |
| `SendCommand<&AClass::Method>(...)` | Sends a [command](../commands.md) |
{% endtab %}
{% endtabs %}

## Next

* [Ownership](../ownership.md): who controls an object.
* [Find other objects](../spawning/finding-objects.md): work with another object.
