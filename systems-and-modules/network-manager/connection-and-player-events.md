---
description: Run code in PurrNet Lion when a player connects, joins, loads a scene or leaves. The events, their order and where to subscribe.
---

# Connection & Player Events

Lion raises an event when somebody connects, joins, finishes loading a scene or leaves. Use them to update a player list, spawn something for a new player, or show "Connecting…" in a menu.

## React when a player joins or leaves

On a networked script, implement `IPlayerEvents`:

```csharp
using PurrNet;
using UnityEngine;

public class PlayerLog : NetworkBehaviour, IPlayerEvents
{
    public void OnPlayerConnected(PlayerID player, bool isReconnect,
        bool asServer)
    {
        if (asServer)
            Debug.Log($"{player} joined");
    }

    public void OnPlayerDisconnected(PlayerID player, bool asServer)
    {
        if (asServer)
            Debug.Log($"{player} left");
    }
}
```

On a host, the server and the client each raise the event, so it runs twice. Check `asServer` to do the work once.

The object only gets events while it's spawned. For the players who are already in the game, read `networkManager.players` in `OnSpawned`.

## Show the connection in a menu

A script that isn't networked subscribes on the Network Manager:

```csharp
using PurrNet;
using PurrNet.Transports;
using UnityEngine;

public class ConnectionStatus : MonoBehaviour
{
    [SerializeField] private NetworkManager _manager;

    private void OnEnable()
    {
        _manager.onClientConnectionState += OnClientState;
    }

    private void OnDisable()
    {
        _manager.onClientConnectionState -= OnClientState;
    }

    private void OnClientState(ConnectionState state)
    {
        Debug.Log($"Client: {state}");
    }
}
```

The state is `Connecting`, `Connected`, `Disconnecting` or `Disconnected`.

## All events

On the Network Manager, in the order they run:

| Event | When it runs |
| --- | --- |
| `onServerConnectionState`, `onClientConnectionState` | The server starts or stops, or this client connects or disconnects. |
| `onLocalPlayerReceivedID` | This client got its own `PlayerID`. |
| `onPlayerJoined` | A player passed [authentication](authentication.md) and is in the game. |
| `onPlayerLoadedScene` | A player finished loading a scene. |
| `onPlayerUnloadedScene` | A player unloaded a scene, or left while in it. |
| `onPlayerLeft` | A player disconnected or was [kicked](kicking-players.md). |

{% hint style="info" %}
To spawn something for a new player, wait for `onPlayerLoadedScene`, not `onPlayerJoined`. A player who joined may still be loading. The [Player Spawner](../../guides/setting-up-a-player.md) component does this for you.
{% endhint %}

What they pass:

```csharp
networkManager.onPlayerJoined +=
    (PlayerID player, bool isReconnect, bool asServer) => { };
networkManager.onPlayerLeft +=
    (PlayerID player, bool asServer) => { };
networkManager.onPlayerLoadedScene +=
    (PlayerID player, SceneID scene, bool asServer) => { };
```

## Good to know

* **`networkManager` is null in `Awake`.** On a networked script, subscribe in `OnSpawned` and unsubscribe in `OnDespawned`.
* **A new client learns about everyone.** `onPlayerJoined` runs on it for each player already in the game, then for itself.
* **On a client, the scene events are only about its own scenes.** The server gets them for every player.
* **`isReconnect`** is true when the same `PlayerID` was in this session before. How long a player keeps it depends on the [Cookie Scope](README.md#cookie-scope).
* **`onPlayerJoinedScene` and `onPlayerLeftScene` are about membership**, which can last through a reconnect, so they may not run again. Use the loaded and unloaded events to know that a player is ready.

## Next

* [Setting up a player](../../guides/setting-up-a-player.md): spawn a character for each player
* [Network Visibility](network-visibility/README.md): react when a player starts to see one object
* [Kick a player](kicking-players.md): remove someone from the server
