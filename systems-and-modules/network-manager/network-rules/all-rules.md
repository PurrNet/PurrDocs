---
description: Every option of a Network Rules asset in PurrNet Lion, and what it changes.
---

# All network rules

Every option of a [Network Rules](../network-rules.md) asset, in the order of the inspector.

**Server**, **Owner** and **Observer** say who may do something. An observer is any other player who sees the object. Leave **Server** ticked, or the server may not do it either.

## Host migration

Used only with [Host Migration](../../host-migration/README.md).

| Option | What it does |
| --- | --- |
| **Migrate As Host** | The player who takes over is a server and a client. Off: a server only. |
| **Share Player Cookies With Peers** | The new host recognizes returning players, so they keep their `PlayerID`. |

## Spawn

| Option | What it does |
| --- | --- |
| **Spawn Auth** | Who may spawn objects: the server, or everyone. |
| **Despawn Auth** | Who may destroy them. |
| **Default Owner** | **Spawner If Client Only**: a player owns what they spawn. **None**: nobody does until you give it to someone. |
| **Propagate Ownership By Default** | A new owner also owns the object's children. |
| **Despawn If Owner Disconnects** | A player's objects are destroyed when that player leaves. |
| **Cleanup Spawned Objects** | On disconnect, removes everything that was spawned during the session. |
| **Include Instantiated Scene Objects** | Counts root objects your code creates during scene setup as part of the scene. See [the details](../network-rules.md#include-instantiated-scene-objects). |
| **Auto Spawn On Instantiate** | `Instantiate` spawns a network prefab for everyone. |
| **Auto Spawn On Instantiate Async** | The same for `InstantiateAsync`. |

## RPC

| Option | What it does |
| --- | --- |
| **Ignore Require Server Attribute** | Clients may call every `ObserversRpc` and `TargetRpc`, without `requireServer: false`. |
| **Ignore Require Owner Attribute** | Clients may call every `ServerRpc`, also on objects they don't own, without `requireOwnership: false`. |
| **Target Rpcs Can Target Server** | A client can send a `TargetRpc` to the server. |

## Ownership

| Option | What it does |
| --- | --- |
| **Assign Auth** | Who may give an owner to an object that has none. |
| **Transfer Auth** | Who may give an object that has an owner to someone else. |
| **Remove Auth** | Which clients may take the owner away. They need **Transfer Auth** too. |
| **Override When Propagating** | A new owner also replaces the owners the children already have. |

{% hint style="warning" %}
In an asset you create yourself, **Remove Auth** starts as **None**. A player then can't give up an object they own, only hand it to someone else. Tick **Owner** if they should.
{% endhint %}

## Scene

| Option | What it does |
| --- | --- |
| **Remove Player From Scene On Disconnect** | A player who comes back starts without the scenes they were in. |
| **Scene Cleanup Mode On Disconnect** | **Off** keeps every scene loaded. **Online Only** unloads the scenes loaded through the network and loads the first scene again. **All** unloads everything and loads the first scene. |
| **Always Include Dont Destroy On Load Scene** | Networks the objects in `DontDestroyOnLoad`. See [Don't destroy on load](../../network-identity/dont-destroy-on-load.md). |

## Other

| Option | What it does |
| --- | --- |
| **Receive Rpcs When Disabled** | Disabled components still receive RPCs. |
| **Change Parent Auth** | Who may move an object to another parent. |
| **Synced Tick Update Interval** | Seconds between two corrections of the clients' synced tick. |
| **Version Mismatch Behaviour** | When a client runs another version than the server: **Warning** logs it, **Deny** refuses the client. |

The **Addressable** rules only matter if you spawn from [Addressables](../../addressables/README.md):

| Option | What it does |
| --- | --- |
| **Sync Load State** | Clients tell the server which Addressable prefabs they have loaded. |
| **Wait For Load Before Observer** | A client gets the object only once its prefab is loaded, so no RPC arrives too soon. |
| **Release When Last Despawned** | Frees the prefab's memory when its last instance is destroyed. |
| **Release Delay** | Seconds to wait before freeing it. |
