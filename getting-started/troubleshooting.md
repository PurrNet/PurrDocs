---
description: >-
  Fixes for common PurrNet Lion problems: install errors, connections that
  fail, objects that don't appear and RPCs that never run.
---

# Troubleshooting

Find your problem below. If it isn't here, ask on [Discord](https://discord.gg/NP9tP9Qx9R).

## Installing

### Unity can't add PurrNet from the Git URL

Install [Git](https://git-scm.com/), then restart both Unity and Unity Hub. If it still fails, restart your computer. You can also install from the Asset Store or a `.unitypackage`. See [Installation](installation-setup.md).

## Connecting

### The Steam Transport shows as disabled

The Steam Transport needs a Steam library: Steamworks.NET, or Facepunch.Steamworks through the PurrNet-Facepunch package. It stays disabled until you install one. It runs only on standalone Windows, Linux and macOS builds. See [Steam Transport](../systems-and-modules/transports/steam-transport.md).

### Browser (WebGL) players can't join a UDP server

Browsers can't open UDP connections. Browser builds need the [Web Transport](../systems-and-modules/transports/web-transport.md). To let desktop and browser players into the same game, run both behind the [Composite Transport](../systems-and-modules/transports/composite-transport.md).

### EOS connections fail when testing with two Unity projects

After a client connects, click the server's window to focus it. Otherwise the connection times out. See [EOS Transport](../systems-and-modules/transports/eos-transport.md).

### A new connection doesn't spawn anything or receive RPCs

With an authenticator on the Network Manager, a connection becomes a player only after it has authenticated. Until then, it receives only broadcasts you send to that connection. See [Authentication](../systems-and-modules/network-manager/authentication.md).

## Objects and sync

### My RPC never runs

An RPC needs a script that inherits from `NetworkBehaviour`. A plain `MonoBehaviour` can't send one. To send without an object, use a [static RPC](../systems-and-modules/remote-procedure-call-rpc/static-rpc.md). See [Remote Procedure Calls](../systems-and-modules/remote-procedure-call-rpc/README.md).

### A network module or SyncVar doesn't sync

Declare network modules as fields or properties of your networked script. Don't create them later or keep them in a collection, and don't assign a new one once the object is spawned. See [Common Pitfalls](../systems-and-modules/network-modules/common-pitfalls.md).

### OnSerialize and OnDeserialize are never called

This is normal when you test as host with nobody else connected. A host sends nothing to its own client, and whoever spawns the object never gets `OnDeserialize`. Connect a second client to test them. See [Spawning & Despawning](../systems-and-modules/network-identity/spawning-and-despawning/README.md).

### Objects don't appear or disappear as players move

Lion doesn't check visibility rules all the time. It checks them at certain moments, such as when an object spawns. For a distance rule, ask for a new check when things move. See [Evaluating visibility](../systems-and-modules/network-manager/network-visibility/using-the-visibility.md).

### A pooled object isn't spawned for other players

An object you take from the pool yourself exists only on your machine. Use `Instantiate` when other players should get it too. See [Pooling](../systems-and-modules/network-identity/pooling.md).

### Large unreliable messages sometimes never arrive

A message too big for one packet is split into parts. On an unreliable channel, losing one part loses the whole message. Send large data on a reliable channel or with [SyncBigData](../systems-and-modules/network-modules/syncbigdata/README.md). The [Bandwidth Profiler](../systems-and-modules/bandwidth-profiler.md) lists each dropped message and why. See [Large unreliable messages](../systems-and-modules/network-manager/large-unreliable-messages.md).

### SimulationStart doesn't run on a client

A client that joins late, or changes scene, gets the state from after `SimulationStart` ran and skips the call. Use `SimulationStart` only for the first predicted state.

* **Component references and other setup each machine needs:** use `LateAwake`.
* **Setup for the local player:** use a method you call from both `ViewStart` and `OnViewOwnerChanged`. `OnViewOwnerChanged` alone misses a pooled player that respawns with the same owner.

See [Predicted Identities](../client-side-prediction/predicted-identities.md).

## Host migration

### Players come back with a new PlayerID after a migration

Every player reconnects during a migration. Set the Network Manager's **Cookie Scope** to `LiveWithProcess` or `StorePersistently`, so they keep their IDs. See [Host migration: getting started](../systems-and-modules/host-migration/getting-started.md).

### State is missing after the host changes

The new host continues with what its own client already had. Anything that never reached that client is lost, for example private scenes or owner-only data. See [Host migration](../systems-and-modules/host-migration/README.md).

## Testing

### Latency simulation has no effect in my build

Release builds leave it out. It works in the editor, in Development builds, and in any build with the `SIMULATE_NETWORK` scripting define. See [Simulating latency](../systems-and-modules/transports/simulating-latency.md).

### Predicted physics corrects itself more on some machines

Unity's physics gives slightly different results on different machines, and Lion corrects the difference. [Deterministic identities](../client-side-prediction/deterministic-identity.md) don't change this: they run your own code with deterministic math, not Unity's physics. For physics that gives the same result everywhere, look at [Cheetah](../cheetah/cheetah-or-lion.md). See [Predicted Rigidbody](../client-side-prediction/built-in-components/predicted-rigidbody-2d-and-3d.md).
