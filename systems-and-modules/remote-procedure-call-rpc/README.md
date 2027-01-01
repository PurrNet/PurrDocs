---
icon: phone-flip
description: Call a method on another machine with an RPC. Ask the server for a shot, show a hit to every player or send one player a message.
---

# Remote Procedure Calls

An RPC (remote procedure call) is a method that you call on one machine and that runs on another. Use one when something happens: a player fires, a door opens, a chat line arrives. For a value that players should always have, such as health, use a [SyncVar](../network-modules/sync-types/syncvar.md).

{% embed url="https://youtu.be/h2YRwb0RhcA" %}

## Send your first RPCs

Put an attribute on a method of a [NetworkBehaviour](../network-identity/networkbehaviour.md), then call it like any other method. Here the owner asks the server for a shot, and the server shows it to everyone:

```csharp
using PurrNet;
using UnityEngine;

public class Weapon : NetworkBehaviour
{
    [SerializeField] private ParticleSystem muzzleFlash;
    [SerializeField] private int ammo = 30;

    private void Update()
    {
        if (isOwner && Input.GetMouseButtonDown(0))
            Shoot();
    }

    // The owner calls it, the server runs it
    [ServerRpc]
    private void Shoot()
    {
        if (ammo <= 0) return;

        ammo--;
        ShowShot();
    }

    // The server calls it, every player runs it
    [ObserversRpc]
    private void ShowShot()
    {
        muzzleFlash.Play();
    }
}
```

## Choose who runs it

| Attribute | Runs on | Who can call it |
|---|---|---|
| `[ServerRpc]` | The server | The [owner](../network-identity/ownership.md) of the object |
| `[ObserversRpc]` | Every player who sees the object | The server |
| `[TargetRpc]` | The player you name | The server |

To let every player call one method, add `requireOwnership: false` to a `ServerRpc`, or `requireServer: false` to the other two. The `Unsafe` [network rules](../network-manager/network-rules.md) let every player call all of them.

## Send a message to one player

The first parameter of a `TargetRpc` is the player who runs it:

```csharp
[SerializeField] private AudioSource hitSound;

private void OnHit(PlayerID shooter, int damage)
{
    ShowHit(shooter, damage);
}

[TargetRpc]
private void ShowHit(PlayerID target, int damage)
{
    hitSound.Play();
    Debug.Log($"You hit for {damage}");
}
```

Parameters can be numbers, strings, vectors, lists, your own structs and classes, players and spawned objects. See [Send your own types](../bitpacker-serialization/networking-custom-classes-structs-and-types.md).

## Find out who sent it

Add an `RPCInfo` as the last parameter, with `default` as its value. Lion fills it in:

```csharp
private readonly HashSet<PlayerID> _ready = new();

[ServerRpc(requireOwnership: false)]
public void SetReady(RPCInfo info = default)
{
    _ready.Add(info.sender);
}
```

## The options you'll use most

```csharp
[ObserversRpc(runLocally: true, bufferLast: true)]
private void SetDoorOpen(bool open)
{
    animator.SetBool("open", open);
}
```

| Option | What it does |
|---|---|
| `runLocally: true` | Also runs the method on the machine that calls it, right away |
| `bufferLast: true` | Players who join later get the last call too (`ObserversRpc` and `TargetRpc`) |
| `channel: Channel.Unreliable` | Faster, but a call can get lost. Good for data you send all the time |

[More about RPCs](details.md) lists every option.

## Good to know

* **Check what a player asks for.** A changed client can call any `ServerRpc` with any values. Check cooldowns, distances and costs in the method, on the server.
* **The object has to be spawned.** Before that, a call only logs an error. `OnSpawned` is the first place where you can send one.
* **Late joiners miss earlier calls.** Use `bufferLast`, or a [sync type](../network-modules/sync-types/README.md) for state.
* **On a host, a `ServerRpc` is an ordinary call.** It runs right away, as the server is on the same machine.

## Next

* [More about RPCs](details.md): every option, several targets, and methods that only run on the server.
* [Awaitable RPC](awaitable-rpc.md): wait for an answer from the server.
* [Static RPC](static-rpc.md): send an RPC without a networked object.
* [SyncVar](../network-modules/sync-types/syncvar.md): keep a value the same for every player.
