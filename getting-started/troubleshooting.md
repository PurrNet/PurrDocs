---
description: >-
  Fixes for the problems people run into most when setting up PurrNet: install
  errors, transports that won't connect, objects that don't appear, and tests
  that pass for the wrong reason.
---

# Troubleshooting

Each entry gives the symptom, the cause and the fix, with a link to the page that explains it in full. If your problem isn't here, ask on [Discord](https://discord.gg/NP9tP9Qx9R).

## Installing

### Unity can't add PurrNet from the Git URL

Unity needs Git to fetch packages from a Git URL. Install [Git](https://git-scm.com/), then restart both Unity and Unity Hub. If it still fails, restart your computer so Unity picks up Git on the path. You can also install from the Asset Store or a `.unitypackage` instead. See [Installation](installation-setup.md).

## Connecting

### The Steam Transport shows as disabled

The Steam Transport needs a Steam library: Steamworks.NET, or Facepunch.Steamworks through the PurrNet-Facepunch package. It stays disabled until one is installed. It also only runs on standalone Windows, Linux and macOS builds. See [Steam Transport](../systems-and-modules/transports/steam-transport.md).

### Browser (WebGL) players can't join a UDP server

Browsers can't open UDP connections. Browser builds need the [Web Transport](../systems-and-modules/transports/web-transport.md). To let desktop and browser players into the same game, run both behind the [Composite Transport](../systems-and-modules/transports/composite-transport.md).

### EOS connections fail when testing with two Unity projects

After a client connects, focus the server's window. Otherwise the connection fails due to inactivity. See [EOS Transport](../systems-and-modules/transports/eos-transport.md).

### A new connection doesn't spawn anything or receive RPCs

With an authenticator on the Network Manager, a connection only becomes a player once it has authenticated. Until then it receives connection-scoped broadcasts and nothing else. See [Authentication](../systems-and-modules/network-manager/authentication.md).

## Objects and sync

### My RPC never runs

An RPC on an object only works in a script that inherits from `NetworkIdentity`, and `NetworkBehaviour` is recommended. A plain `MonoBehaviour` can't send one. To send without an object, use a [static RPC](../systems-and-modules/remote-procedure-call-rpc/static-rpc.md). See [Remote Procedure Calls](../systems-and-modules/remote-procedure-call-rpc/README.md).

### A network module or SyncVar doesn't sync

Network modules must be declared as fields or properties on the identity. Don't create them at runtime or keep them in collections, and once the object is spawned, never assign a new instance to the field. See [Common Pitfalls](../systems-and-modules/network-modules/common-pitfalls.md).

### OnSerialize and OnDeserialize are never called

That's expected when you test as host with nobody else connected. The spawner never gets `OnDeserialize`, and a host doesn't serialize for its own local client. Connect a second client to test them. See [Spawning & Despawning](../systems-and-modules/network-identity/spawning-and-despawning/README.md).

### Objects don't appear or disappear as players move

Visibility rules aren't re-checked continuously. PurrNet evaluates them at fixed moments, like when an object spawns, so a distance rule decides once unless you ask for a new evaluation when things move. See [Evaluating visibility](../systems-and-modules/network-manager/network-visibility/using-the-visibility.md).

### A pooled object isn't spawned for other players

The pooling API that hands you a local instance doesn't spawn it over the network. Use ordinary `Instantiate` when other players should receive the spawn. See [Pooling](../systems-and-modules/network-identity/pooling.md).

### Large unreliable messages sometimes never arrive

A message bigger than the transport's MTU on an unreliable channel is split into fragments by default. If one fragment is lost, the whole message is dropped. Send large data on a reliable channel or with [SyncBigData](../systems-and-modules/network-modules/syncbigdata/README.md). The [Bandwidth Profiler](../systems-and-modules/bandwidth-profiler.md) lists dropped messages and why they were dropped. See [Unreliable messages and the MTU](../systems-and-modules/network-manager/README.md#unreliable-messages-and-the-mtu).

### SimulationStart doesn't run on a client

`SimulationStart` is for initial predicted state. A client that starts from a server snapshot where it has already run gets the resulting state and skips the call, which can happen after a scene change as well as when joining late. Move component references and other per-machine setup to `LateAwake`, and local player setup to a method called from both `ViewStart` and `OnViewOwnerChanged`. `OnViewOwnerChanged` alone misses a pooled player that respawns with the same owner. See [Predicted Identities](../client-side-prediction/predicted-identities.md).

## Host migration

### Players come back with a new PlayerID after a migration

Every player reconnects during a migration. Set the Network Manager's **Cookie Scope** to `LiveWithProcess` or `StorePersistently`, so players keep their IDs. See [Host migration: getting started](../systems-and-modules/host-migration/getting-started.md).

### State is missing after the host changes

Host migration doesn't replicate game state. The new host continues with what its own client already had, so anything that never reached that client is lost, for example private scenes or owner-only data. See [Host migration](../systems-and-modules/host-migration/README.md).

## Testing

### Latency simulation has no effect in my build

The simulation is compiled out of release builds. It works in the editor, in Development builds, or in any build with the `SIMULATE_NETWORK` scripting define. Check your build settings before concluding that a test passed under latency. See [Simulating latency](../systems-and-modules/transports/simulating-latency.md).

### Predicted physics corrects itself more on some machines

Unity physics isn't bit-identical across machines. Predicted rigidbodies make it rollback-compatible, and reconciliation corrects the drift. Deterministic physics is not built in: switching to [deterministic identities](../client-side-prediction/deterministic-identity.md) does not make Unity physics deterministic. They run code you write with deterministic math, and they can run side by side with regular predicted objects. See [Predicted Rigidbody](../client-side-prediction/built-in-components/predicted-rigidbody-2d-and-3d.md).
