---
description: What FishNet's NetworkObject, NetworkConnection, RPCs, SyncTypes and callbacks become in PurrNet Lion.
---

# Converting from FishNet

RPCs and SyncTypes have the same names in FishNet and PurrNet Lion, so most of your code stays as it is. The [Conversion Tool](../../tools/conversion-tool/README.md) does the renaming for you, in code, prefabs and scenes. Work on a copy of your project, so you can compare the two.

## What is called what

| FishNet | Lion |
| --- | --- |
| `NetworkObject` component | None: each [networked script](../../systems-and-modules/network-identity/README.md) has its own identity |
| `NetworkConnection` | [`PlayerID`](../../terminology/playerid-client-connection.md) |
| `LocalConnection` | `localPlayer` |
| `Owner`, `IsOwner` | `owner`, `isOwner` |
| `IsServerInitialized`, `IsClientInitialized` | `isServer`, `isClient` |
| `OnStartServer`, `OnStartClient` | `OnSpawned(bool asServer)` |
| `OnStopServer`, `OnStopClient` | `OnDespawned(bool asServer)` |
| `[ServerRpc]`, `[ObserversRpc]`, `[TargetRpc]` | The same |
| `RequireOwnership`, `ExcludeOwner`, `RunLocally`, `BufferLast` | `requireOwnership`, `excludeOwner`, `runLocally`, `bufferLast` |
| `SyncVar<T>` with `Value` and `OnChange` | [`SyncVar<T>`](../../systems-and-modules/network-modules/sync-types/syncvar.md) with `value` and `onChanged` |
| `SyncList`, `SyncHashSet`, `SyncDictionary`, `SyncTimer` | [The same](../../systems-and-modules/network-modules/sync-types/README.md) |
| `InstanceFinder` | `InstanceHandler` |

| FishNet transport | Lion transport |
| --- | --- |
| Tugboat | [UDP Transport](../../systems-and-modules/transports/udp-transport.md) |
| Yak | [Local Transport](../../systems-and-modules/transports/local-transport.md) |
| FishySteamworks | [Steam Transport](../../systems-and-modules/transports/steam-transport.md) |
| Multipass | [Composite Transport](../../systems-and-modules/transports/composite-transport.md) |

## Network Manager

FishNet's Network Manager object holds a component for each job: Server Manager, Client Manager, Time Manager and so on. In Lion, that object needs only two components: the [Network Manager](../../systems-and-modules/network-manager/README.md) and a transport. Events such as `onPlayerJoined` and `onTick` are on the Network Manager itself.

The [minimal setup](../getting-started.md) shows how to add one.

## Spawn and despawn

In FishNet, you create an object and then spawn it:

```csharp
GameObject go = Instantiate(_yourPrefab);
InstanceFinder.ServerManager.Spawn(go, ownerConnection);
```

In Lion, `Instantiate` is enough, and `Destroy` despawns the object:

```csharp
var identity = Instantiate(myIdentityPrefab);
identity.GiveOwnership(ownerPlayer);
```

What you set on the object right after `Instantiate`, such as its owner, arrives together with the spawn.

## A host has two IDs

A host runs a server and a client. In Lion, each has its own `PlayerID`: the server's ID is `0`, and the host's client has an ID like any other client.

So `info.sender.isServer` is `false` when the host's own client calls an RPC. To ask whether your code runs on the server, use `info.asServer`:

```csharp
[ServerRpc(requireOwnership: false)]
private void MyRpc(RPCInfo info = default)
{
    // True on a dedicated server and on the server side of a host
    bool runningOnServer = info.asServer;

    // Who called it. The host's own client is a client here
    PlayerID sender = info.sender;
}
```

## What works differently

* **Your rules decide who may call an RPC.** With the `ServerStrict` rules, RPCs work as in FishNet. With `Unsafe`, any client can send any RPC directly. See [Network Rules](../../systems-and-modules/network-manager/network-rules.md).
* **Each component can have a different owner,** because the identity isn't shared by the whole object.
* **The owner can change sync types directly,** without asking the server, if you allow it. See [Owner Auth](../../terminology/owner-auth.md).
* **RPCs can do more.** They can be [generic](../../systems-and-modules/remote-procedure-call-rpc/generic-rpc.md) or [static](../../systems-and-modules/remote-procedure-call-rpc/static-rpc.md), and [return a value](../../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md).
* **Plain classes can sync too.** Put shared logic in a [Network Module](../../systems-and-modules/network-modules/README.md) and use it in any networked script.

## Next

* [Conversion Tool](../../tools/conversion-tool/README.md): convert a whole project and see what is left to do.
* [Setting up a player](../../guides/setting-up-a-player.md): a character that only its owner can move.
