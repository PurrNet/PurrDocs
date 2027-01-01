---
description: Every system in PurrNet Lion, and the page that explains it.
---

# 🖥️ Systems and modules

Each part of PurrNet Lion has its own page here. If Lion is new to you, do the [Minimal Setup](../getting-started/getting-started.md) first.

## Start here

Almost every game uses these:

* [Network Manager](network-manager/README.md): starts the server and the client, and holds your settings
* [NetworkBehaviour](network-identity/networkbehaviour.md): the class your networked scripts inherit from
* [Spawning & Despawning](network-identity/spawning-and-despawning/README.md): create and destroy objects for everyone
* [Ownership](network-identity/ownership.md): decide which player controls an object
* [Remote Procedure Calls](remote-procedure-call-rpc/README.md): call a method on another machine
* [SyncVar](network-modules/sync-types/syncvar.md): keep a value the same for everyone

## Find a system

| You want to | Page |
| --- | --- |
| Choose how players connect | [Transports](transports/README.md) |
| Decide what clients may do | [Network Rules](network-manager/network-rules.md) |
| Check who may join | [Authentication](network-manager/authentication.md) |
| React when a player joins or leaves | [Connection & Player Events](network-manager/connection-and-player-events.md) |
| Send players only the objects near them | [Network Visibility](network-manager/network-visibility/README.md) |
| Sync lists, dictionaries, timers or input | [Sync Types](network-modules/sync-types/README.md) |
| Send large data, such as a texture | [SyncBigData](network-modules/syncbigdata/README.md) |
| Send a message without a networked object | [Broadcasts](broadcast.md) |
| Load and change scenes | [Scene Management](scene-module.md) |
| Spawn prefabs from Addressables | [Addressables](addressables/README.md) |
| Reach a manager script from anywhere | [Instance Handler](instance-handler.md) |
| Check a shot against where the target was | [Collider Rollback](collider-rollback.md) |
| Send your own types | [BitPacker](bitpacker-serialization/README.md) |
| Keep server code out of client builds | [Code stripping](code-stripping.md) |
| See what uses your bandwidth | [Bandwidth Profiler](bandwidth-profiler.md) |
| Add players without a connection | [Bots](bots.md) |
| Keep playing when the host leaves | [Host Migration](host-migration/README.md) |
