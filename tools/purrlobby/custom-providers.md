---
description: Write your own PurrLobby provider to use another transport for the match, your own servers, or another lobby service.
icon: code
---

# Custom providers

Every part of a backend is a ScriptableObject you can write yourself. Most games only need one: a **game allocator**, which decides how the match connects. The screens stay the same.

## Use another transport

This allocator lets the lobby owner host over plain UDP:

```csharp
using System.Threading.Tasks;
using PurrNet;
using PurrNet.Lobby;
using PurrNet.Transports;
using UnityEngine;

[CreateAssetMenu(menuName = "My Game/UDP Game Allocator")]
public class UdpGameAllocator : GameAllocatorProvider
{
    [SerializeField, PurrScene] private string _gameScene;
    [SerializeField] private ushort _port = 5000;

    // Runs for the lobby owner. Everyone gets the connection.
    public override Task<GameStartResponse> AllocateGame(ILobby lobby)
    {
        string address = lobby.lobbyData.GetData("host_ip");
        if (string.IsNullOrEmpty(address))
            return Task.FromResult(
                GameStartResponse.Failure("The host has no address."));

        return Task.FromResult(GameStartResponse.Success(
            new ConnectionInfo
            {
                serverAddress = address,
                serverPort = _port,
                hostId = lobby.owner?.id
            }));
    }

    public override Task LoadGame(ILobby lobby) =>
        LoadGameScene(_gameScene);

    // Runs for everyone. Return false to cancel.
    protected override bool ConfigureTransport(NetworkManager manager,
        ConnectionInfo connection, bool asHost)
    {
        var udp = GetOrAddComponent<UDPTransport>(manager.gameObject);
        udp.address = connection.serverAddress;
        udp.serverPort = (ushort)connection.serverPort;
        manager.transport = udp;
        return true;
    }
}
```

Create the asset, set its game scene, and put it in the **Game Allocator** slot of your orchestrator. Your game writes `host_ip` with `lobby.lobbyData.SetData` before the match starts.

Always load the scene with `LoadGameScene`. It adds the `GameSession` that brings players back to the menu.

## Use your own dedicated servers

Return the address of the server from `AllocateGame`, and override one property so that everyone joins as a client:

```csharp
protected override bool supportsHosting => false;
```

With PurrNet Services, [Game Hosts](../../services/backend/game-hosts.md) starts servers for your lobbies without a custom provider.

## Use another lobby service

| Inherit from | To provide |
| --- | --- |
| `SessionProvider` | Sign-in: `Login`, `Logout`, `playerId` and `playerName`. `Login` gets the `ViewStack`, so it can open a screen. |
| `LobbyProvider` | Lobbies: `CreateLobby`, `JoinLobby`, `JoinLobbyByCode`, `JoinRandom` and `QueryLobbies`. |
| `MatchmakingProvider` | Matchmaking: `StartMatchmaking` and `CancelMatchmaking`. Call `BeginTicket`, then `CompleteMatch` or `FailMatch`. |

The lobby you return is an `ILobby`. Inherit from `LobbyBase`, `LobbyPlayerBase`, `LobbyMetadataBase` and `LobbyChatBase`, which already do most of it.

If your service can't do everything, say what it can do, and the menu hides the other buttons:

```csharp
public override LobbyCapabilities capabilities =>
    LobbyCapabilities.CreateLobby |
    LobbyCapabilities.JoinLobbyByCode;
```

The others are `JoinLobbyById`, `JoinRandom`, `QueryLobbies` and `PrivateLobbies`.

## Good to know

* **Examples.** `Providers/PurrNet` is the shortest complete backend. `TestDoubles.cs` in `Assets/PurrLobby/Tests` has the least a provider needs.
* **A package your provider needs.** Add `[ProviderDependency("com.some.package", "Its Name")]` to the class, and the **LobbyManager** shows a warning when it's missing.
* **Invites from outside the game.** Call `RaiseExternalJoinRequested(lobbyId)` in your lobby provider, and the player joins that lobby.

## Next

* [How it works](how-it-works.md): when each method runs.
* [Transports](../../systems-and-modules/transports/README.md): what else the match can run over.
