---
icon: brain
description: PurrNet Lion's Network Manager starts the server and the client, knows who is connected, and holds your network settings.
---

# Network Manager

The Network Manager is the component that connects your game. It starts the server and the client, knows who is connected, and holds the prefabs, the rules and the other settings. Every game needs one.

{% embed url="https://youtu.be/CdkCjyjMF7w?si=VDKglsqtj5PzcQTi" %}

## Set it up

1. In your first scene, choose **GameObject > PurrNet > NetworkManager**. This also adds a [Purr Transport](../transports/purr-transport.md), which lets players join over the internet with no port forwarding.
2. Set **Network Rules**. `Unsafe` lets every player spawn and change objects, which is the fastest way to prototype. [Network Rules](network-rules.md) compares the presets.
3. Click **New** next to **Network Prefabs**, to create the list of [prefabs you can spawn](network-prefabs.md).
4. Press Play. The editor starts as [host](../../terminology/host.md): a server and a client together.

To add a second player, open a second editor with Multiplayer Play Mode or ParrelSync and press Play there. It joins as a client.

## Start from a menu

By default, the game connects as soon as the scene loads. To let players choose, set **Start Server Flags** and **Start Client Flags** to **None** and call these methods from your buttons:

```csharp
using PurrNet;
using UnityEngine;

public class MainMenu : MonoBehaviour
{
    [SerializeField] private NetworkManager _manager;

    public void Host() => _manager.StartHost();

    public void Join() => _manager.StartClient();

    public void Leave()
    {
        _manager.StopClient();

        // Stopping the server disconnects everyone
        if (_manager.isServer)
            _manager.StopServer();
    }
}
```

A dedicated server calls `StartServer()`, or keeps **Server Build** in **Start Server Flags**.

## Settings in the Network Manager

| Setting | What it does |
| --- | --- |
| **Start Server Flags** | Where a server starts by itself. Default: the editor and server builds. |
| **Start Client Flags** | Where a client starts by itself. Default: the editor, its clones and client builds. |
| **Cookie Scope** | How long a player keeps their `PlayerID`. See below. |
| **Dont Destroy On Load** | Keeps the manager when you change scenes. |
| **Transport** | [How the data is sent](../transports/README.md): PurrNet's relay, UDP, Steam and others. |
| **Network Prefabs** | The [prefabs](network-prefabs.md) you can spawn. |
| **Network Assets** | The [project assets](network-assets.md) you can send, such as materials. |
| **Network Rules** | [What clients may do](network-rules.md). |
| **Visibility Rules** | [Which objects each player receives](network-visibility/README.md). Empty means all of them. |
| **Authenticator** | [Checks players](authentication.md) before they join. |
| **Tick Rate** | How many times per second the network updates. Default: 20. |
| **MTU Exceeded Behaviour** | What happens to [large unreliable messages](large-unreliable-messages.md). |
| **Stop Playing On Disconnect** | Leaves Play Mode when the client disconnects. |

A single object can use other rules than the manager's, with **Override Defaults** on its [Network Identity](../network-identity/README.md).

### Cookie Scope

A client that comes back with the same cookie gets the same `PlayerID` back.

| Scope | The player stays the same |
| --- | --- |
| **Live With Connection** | Never. Every connection is a new player. |
| **Live With Process** (default) | Until the game is closed. |
| **Store Persistently** | After a restart too. The cookie is saved in `PlayerPrefs`. |

## Use it in code

In a `NetworkBehaviour`, read `networkManager`. Everywhere else, use `NetworkManager.main`.

| Member | What it tells you |
| --- | --- |
| `isServer`, `isClient`, `isHost` | What this machine runs as |
| `localPlayer` | This client's `PlayerID` |
| `players`, `playerCount` | Who is connected |
| `onTick` | An event for every network tick, with an `asServer` flag |

## Next

* [Network Rules](network-rules.md): decide what clients may do
* [Connection & Player Events](connection-and-player-events.md): react when a player joins or leaves
* [Setting up a player](../../guides/setting-up-a-player.md): spawn a character for each player
* [Transports](../transports/README.md): choose how players connect
