---
description: Every option of ServerRpc, ObserversRpc and TargetRpc, several targets, who can call an RPC, and methods that only run on the server.
---

# More about RPCs

Every option of an RPC, and what to know when one doesn't arrive. The basics are on [Remote Procedure Calls](README.md).

## Every option

You name the options in the attribute, for example `[ServerRpc(requireOwnership: false, channel: Channel.Unreliable)]`. `Channel` is in `PurrNet.Transports`.

| Option | On | Default | What it does |
|---|---|---|---|
| `requireOwnership` | Server | `true` | Only the owner of the object can call it |
| `requireServer` | Observers, Target | `true` | Only the server can call it. With `false`, players can too, and the server passes their calls on |
| `runLocally` | All | `false` | Also runs on the machine that calls it, right away. That machine doesn't get its own call a second time |
| `bufferLast` | Observers, Target | `false` | Keeps the last call for players who start seeing the object later, until the object despawns |
| `excludeOwner` | Observers | `false` | The object's owner doesn't get the call |
| `excludeSender` | Observers | `false` | The player who sent it doesn't get the call |
| `channel` | All | `ReliableOrdered` | How it is delivered: `ReliableOrdered`, `ReliableUnordered`, `UnreliableSequenced` or `Unreliable` |
| `compressionLevel` | All | `None` | `Fast` suits calls you send all the time, `Best` suits large and rare ones, `Balanced` is in between |
| `deltaPacked` | Observers, Target | `false` | Sends only what changed since the last call. Can't be combined with `bufferLast` |
| `mtuExceeded` | All | `NetworkManager` | What happens to an unreliable call that is too large for one packet, see below |
| `immediate` | All | `false` | Sends it at the end of the frame instead of with the next tick, and runs it as soon as it arrives. Costs a little more bandwidth |
| `asyncTimeoutInSec` | All | `5` | How long an [awaitable RPC](awaitable-rpc.md) waits for its answer |
| `stripCode` | Server | `Settings` | Whether the method's code is left out of client builds, see [Code stripping](../code-stripping.md) |

`mtuExceeded` takes one of these:

| Value | What happens |
|---|---|
| `NetworkManager` | What your Network Manager is set to |
| `UpgradeToReliable` | The call is sent reliably instead |
| `Drop` | The call isn't sent |
| `Fragment` | The call is split into several packets. If one is lost, the whole call is lost |

## Send to several players

The first parameter of a `TargetRpc` can also be a list or an array of players:

```csharp
[TargetRpc]
private void ShowTeamMessage(List<PlayerID> team, string message)
{
    Debug.Log(message);
}
```

## Who can call an RPC

Your [network rules](../network-manager/network-rules.md) decide whether the attributes count:

| Rule | When it's on |
|---|---|
| **Ignore Require Owner Attribute** | Every player can call any `ServerRpc` |
| **Ignore Require Server Attribute** | Every player can call any `ObserversRpc` and `TargetRpc` |
| **Target Rpcs Can Target Server** | A `TargetRpc` can also be sent to `PlayerID.Server` |

All three are on in the `Unsafe` rules, and off in `ServerStrict` and `ServerOwner`.

## Methods that only run on one side

These attributes don't send anything. They make an ordinary method do nothing when it's called in the wrong place:

```csharp
[Server]
private void GiveReward() { }

[Client]
private void PlayMusic() { }

[Owner]
private void OpenInventory() { }
```

By default such a call returns without a message. Under **Project Settings > Multiplayer > PurrNet**, set **Guard Failure Action** to log a warning or an error, or to throw an exception. `[GuardFailureAction]` sets it for one method.

## Good to know

* **A call that isn't allowed does nothing.** On a reliable channel it logs an error such as "Trying to send RPC 'Shoot' from 'Weapon' without ownership".
* **A dedicated server doesn't run its own `ObserversRpc`.** Add `runLocally: true` if the server needs it too.
* **A player has to see the object** to call its `ServerRpc`. See [Network Visibility](../network-manager/network-visibility/README.md).
* **RPCs with an instance** work in a `NetworkIdentity`, a `NetworkBehaviour` and a [network module](../network-modules/README.md). In other classes they have to be [static](static-rpc.md).

## Next

* [Awaitable RPC](awaitable-rpc.md): wait for the method to finish and get its result.
* [Run an RPC locally](fully-local-rpc.md): call an RPC without sending it.
* [Bandwidth Profiler](../bandwidth-profiler.md): see how much your RPCs send.
