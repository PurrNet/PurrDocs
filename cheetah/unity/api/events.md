---
description: "API reference of Cheetah for Unity. What a match can tell your code, and how to hear it."
---

# Events

To learn how to use this, read [Events](../../simulated-code/events.md).

## Events

`static class Events`

Built-in simulation events, handled with `[On<Events.Spawned>]`.

### Events.Connected

`struct Events.Connected`

This machine joined a match. Local event.

### Events.Destroyed

`struct Events.Destroyed`

Sent to each entity when it is destroyed.

### Events.Disabled

`struct Events.Disabled`

The object or this script was disabled, like Unity's `OnDisable`. Also sent when it is destroyed while enabled.

### Events.Disconnected

`struct Events.Disconnected`

This machine left a match or was removed from it. Local event.

| Property | What it is |
|---|---|
| `DisconnectReason reason` | Why it left. |
| `string message` | Why, in words to show the player. "" if there is nothing to add. |

### Events.EarlySpawned

`struct Events.EarlySpawned`

Sent to each entity when it is spawned or its scene loads, before `Spawned`.

### Events.Enabled

`struct Events.Enabled`

The object or this script was enabled, like Unity's `OnEnable`. Also sent when it spawns enabled.

### Events.Forgotten

`struct Events.Forgotten`

Sent to local handlers when a match entity's local fields are about to be removed. Release what they hold here.

### Events.Hidden

`struct Events.Hidden`

Sent when an entity is no longer visible to this machine.

### Events.Hit

`struct Events.Hit`

Two bodies hit each other faster than the physics hit speed. Sent to both objects every tick they keep hitting that fast.

| Property | What it is |
|---|---|
| `GameObject other` | The other object. |
| `Vector3 point` | Where they hit, in world space. |
| `Vector3 normal` | The direction this object was pushed. |
| `float speed` | How fast they approached each other, in meters per second. |

### Events.Hit2D

`struct Events.Hit2D`

Two 2D bodies hit each other faster than the physics hit speed. Sent to both objects.

| Property | What it is |
|---|---|
| `GameObject other` | The other object. |
| `Collider2D collider` | The other object's collider. |
| `Collider2D thisCollider` | This object's collider. Unity's Collision2D calls it `otherCollider`. |
| `Vector2 point` | Where they hit, in world space. |
| `Vector2 normal` | The direction from this body to the other. |
| `float speed` | How fast they approached each other, in meters per second. |

### Events.JointBroke

`struct Events.JointBroke`

A joint on this object broke, like Unity's `OnJointBreak`. The joint is still there this tick.

| Property | What it is |
|---|---|
| `Joint joint` | The joint that broke. |
| `GameObject other` | The other object on the joint. |
| `Vector3 force` | The force on the joint when it broke, in world space, in newtons. |
| `Vector3 torque` | The torque on the joint when it broke, in newton meters. |

### Events.Listed

`struct Events.Listed`

The answer to Storage.List, sent in a later tick to the entity you named or to the match. `keys` has up to 1,024 sorted keys that start with `prefix`. If `more` is true, list again after the last one. If `failed` is true, the storage could not be listed.

| Property | What it is |
|---|---|
| `string prefix` | What the keys start with. |
| `string after` | The key they come after, or `""`. |
| `List<string> keys` | Up to 1,024 keys, sorted. |
| `bool more` | Whether there are more keys after the last one. |
| `bool failed` | Whether the keys couldn't be listed. |

### Events.Loaded

`struct Events.Loaded`

The answer to Storage.Load, sent in a later tick to the entity you named or to the match. `found` is false if nothing is saved under the key. `failed` is true if it could not be read: something may still be saved, so do not overwrite it.

| Property | What it is |
|---|---|
| `string key` | The key that was loaded. |
| `List<byte> bytes` | What was saved under it. |
| `bool found` | Whether anything is saved under it. |
| `bool failed` | Whether it couldn't be read. Something may still be saved, so don't overwrite it. |

### Events.Parted

`struct Events.Parted`

Two colliders stopped touching, or one left a trigger. It combines `OnCollisionExit` and `OnTriggerExit`.

| Property | What it is |
|---|---|
| `GameObject other` | The other object, or none if it was destroyed. |
| `Collider collider` | The other object's collider. |
| `Collider thisCollider` | This object's collider. |
| `bool trigger` | Whether one of the two colliders is a trigger. |

### Events.Parted2D

`struct Events.Parted2D`

Two 2D colliders stopped touching, or one left a trigger. It combines `OnCollisionExit2D` and `OnTriggerExit2D`.

| Property | What it is |
|---|---|
| `GameObject other` | The other object, or none if it was destroyed. |
| `Collider2D collider` | The other object's collider. |
| `Collider2D thisCollider` | This object's collider. Unity's Collision2D calls it `otherCollider`. |
| `bool trigger` | Whether one of the two colliders is a trigger. |

### Events.PlayerJoined

`struct Events.PlayerJoined`

Sent to the match when a player joins.

| Property | What it is |
|---|---|
| `PlayerID player` | Who joined. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `bool rejoined` | Whether they were in this match before. False for somebody new, even one given the number of a player who left. |
{% endversion %}

### Events.PlayerLeft

`struct Events.PlayerLeft`

Sent to the match when a player leaves.

| Property | What it is |
|---|---|
| `PlayerID player` | Who left. |

### Events.Shown

`struct Events.Shown`

Sent when an entity becomes visible to this machine.

### Events.Spawned

`struct Events.Spawned`

Sent to each entity after every `EarlySpawned` handler of the entities spawned with it has run.

### Events.Touched

`struct Events.Touched`

Two colliders started touching, or one entered a trigger. It combines `OnCollisionEnter` and `OnTriggerEnter`, and is sent to both objects once per pair of colliders.

| Property | What it is |
|---|---|
| `GameObject other` | The other object. |
| `Collider collider` | The other object's collider. |
| `Collider thisCollider` | This object's collider. |
| `bool trigger` | Whether one of the two colliders is a trigger. |
| `Vector3 relativeVelocity` | The other object's velocity minus this one's, at the start of the tick. |
| `ContactPoint[] contacts` | The points where the two colliders touch. |

### Events.Touched2D

`struct Events.Touched2D`

Two 2D colliders started touching, or one entered a trigger. It combines `OnCollisionEnter2D` and `OnTriggerEnter2D`, and is sent to both objects once per pair of colliders.

| Property | What it is |
|---|---|
| `GameObject other` | The other object. |
| `Collider2D collider` | The other object's collider. |
| `Collider2D thisCollider` | This object's collider. Unity's Collision2D calls it `otherCollider`. |
| `bool trigger` | Whether one of the two colliders is a trigger. |
| `Vector2 relativeVelocity` | The other object's velocity minus this one's, at the start of the tick. |
| `ContactPoint2D[] contacts` | The points where the two colliders touch. |

## PurrEvents

`static class PurrEvents`

Subscribes plain C# to match events on this machine. Handlers run as soon as an event is predicted, or with `verified: true`, once the server confirms it. Subscribe in `OnEnable` and unsubscribe in `OnDisable`.

| Method | What it does |
|---|---|
| `void Subscribe<T>(Action<T> handler, bool verified = false)`<br>`void Subscribe<T>(Action handler, bool verified = false)` | Calls `handler` for each `T` sent in the match. |
| `void Unsubscribe<T>(Action<T> handler, bool verified = false)`<br>`void Unsubscribe<T>(Action handler, bool verified = false)` | Stops calling `handler` for `T`. |

## IEvent

`interface IEvent`

Marks a struct as an event. Send it with `Send`, and handle it with `[On<T>]`.

## Stages

`enum Stages`

Points in the tick for [`BeforeAttribute`](attributes.md#before) and [`AfterAttribute`](attributes.md#after), like `[Simulate, After(Stages.Physics)]`.

| Value | What it means |
|---|---|
| `Tick` | Every normal `[Simulate]` method. `After(Stages.Tick)` replaces `LateUpdate`. |
| `Physics` | The tick's 3D and 2D physics steps. |

{% version range=">=0.57.0" %}
| Value | What it means |
|---|---|
| `Animation` | The animators' step, before the physics. After it, bones are where this tick's animation has them, and a bone you move there stays moved for the tick. |
{% endversion %}
