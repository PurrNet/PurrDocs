---
description: Keep values, lists, timers and events the same for every player with PurrNet Lion's sync types. Find the one you need.
---

# Sync Types

A sync type is a field that Lion keeps the same for every player. You change it in one place, and everyone else gets the change. Players who join later get the current value.

## Pick one

| Type | Use it for |
|---|---|
| [SyncVar](syncvar.md) | One value: health, a score, a name |
| [Validated SyncVar](validated-syncvar.md) | A value that its owner changes right away, and that the server can refuse |
| [SyncList](synclist.md) | A list: an inventory, a scoreboard |
| [SyncArray](synclist-1.md) | A fixed number of slots: a hotbar, a board |
| [SyncDictionary](syncdictionary.md) | Values by key: a score per player |
| [SyncHashSet](synchashset.md) | A set without duplicates: opened doors, unlocked skills |
| [SyncQueue](synclist-1-1.md) | First in, first out: a build queue |
| [SyncTimer](synctimer.md) | A countdown: a round, a respawn |
| [SyncEvent](syncevent.md) | Something that happens once: a goal, an explosion |
| [SyncInput](syncinput.md) | A player's input, when the server moves the characters |
| [SyncLazyRef](synclazyref.md) | A reference to an object that may spawn later or in another scene |
| [SyncBigData](../syncbigdata/README.md) | Large data, sent bit by bit: an image, a map |

## What they all share

* **Create it where you declare it**, for example `new()` or `new(100)`. It has to exist before the object spawns.
* **The server changes it.** With `ownerAuth: true`, the [owner](../../network-identity/ownership.md) of the object changes it instead. Anyone else gets an error in the console, and nothing changes. A `ValidatedSyncVar` and a `SyncInput` are always set by the owner.
* **`ownerOnly: true` keeps it private** between the server and the owner. See [Owner Only](../owner-only.md).
* **Subscribe to its events in `OnSpawned()`.** They also run on the machine that makes the change.
* **A list sends its changes, not the whole list.** A player who joins later gets the items that are there already as changes too.
* **Late joiners get the current state.** `SyncEvent` and `SyncInput` are the exceptions, as they have nothing to keep.

Sync types are ordinary [network modules](../README.md), so you can write one yourself.

## Next

* [SyncVar](syncvar.md): the one you'll use most.
* [Owner Only](../owner-only.md): share a value with its owner alone.
* [Network Modules](../README.md): write your own sync type.
