---
description: What Mirror's commands, ClientRpcs, SyncVars and spawning become in PurrNet Lion, with the code side by side.
---

# Converting from Mirror

Your code keeps its shape when you move from Mirror to PurrNet Lion. Most of the work is renaming attributes and removing spawn calls. Work on a copy of your project, so you can compare the two.

## What is called what

| Mirror | Lion |
| --- | --- |
| `[Command]` | `[ServerRpc]` |
| `[ClientRpc]` | `[ObserversRpc]` |
| `[TargetRpc]` | `[TargetRpc]` |
| `[SyncVar] int health` | `SyncVar<int> health = new()` |
| `NetworkConnection` | [`PlayerID`](../../terminology/playerid-client-connection.md) |
| `NetworkIdentity` component | None: each [networked script](../../systems-and-modules/network-identity/README.md) has its own identity |
| `NetworkManager` with its list of spawnable prefabs | `NetworkManager` with a [Network Prefabs](../../systems-and-modules/network-manager/network-prefabs.md) asset, which fills itself |

Start with the [minimal setup](../getting-started.md) to get a Network Manager into your scene.

## Spawn and despawn

In Mirror, you create an object and then spawn it:

```csharp
GameObject go = Instantiate(myPrefab);
NetworkServer.Spawn(go, connectionToClient);

NetworkServer.Destroy(go);
```

In Lion, `Instantiate` and `Destroy` are enough:

```csharp
var identity = Instantiate(myIdentityPrefab);
identity.GiveOwnership(ownerPlayer);

Destroy(identity.gameObject);
```

What you set on the object right after `Instantiate`, such as its owner, arrives together with the spawn.

## SyncVars

In Mirror, a SyncVar is an attribute with a hook:

```csharp
[SyncVar(hook = nameof(OnNameChange))]
private string playerName;

private void Rename(string newName) => playerName = newName;

private void OnNameChange(string oldName, string newName) { }
```

In Lion, it is a field with a `value` and an event:

```csharp
private SyncVar<string> playerName = new();

private void Awake() => playerName.onChangedWithOld += OnNameChange;

private void Rename(string newName) => playerName.value = newName;

private void OnNameChange(string oldName, string newName) { }
```

Use `onChanged` if you only need the new value. A SyncVar can also be changed by the player who owns the object: see [Owner Auth](../../terminology/owner-auth.md).

## What works differently

* **Your rules decide who may call an RPC.** With the `ServerStrict` rules, RPCs work as in Mirror. With `Unsafe`, any client can send any RPC directly. See [Network Rules](../../systems-and-modules/network-manager/network-rules.md).
* **Each component can have a different owner,** because the identity isn't shared by the whole object.
* **You can nest networked prefabs,** and move objects to another parent while the game runs.
* **RPCs can do more.** They can be [generic](../../systems-and-modules/remote-procedure-call-rpc/generic-rpc.md) or [static](../../systems-and-modules/remote-procedure-call-rpc/static-rpc.md), and [return a value](../../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md).

## Next

* [Remote Procedure Calls](../../systems-and-modules/remote-procedure-call-rpc/README.md): the options each kind of RPC has.
* [Sync types](../../systems-and-modules/network-modules/sync-types/README.md): lists, dictionaries, timers and more.
* [Setting up a player](../../guides/setting-up-a-player.md): a character that only its owner can move.
