---
description: Run a matchmaking match on one of its players over the PurrNet relay, with PurrTransport.
---

# Matches hosted by a player

In a queue with **Player host (relay)**, PurrNet picks one of the players as the host. The host opens a relay room, tells PurrNet when it is ready, and the others join. You need no servers.

## Open or join the room

Call this with the match you got from [Find a match](../matchmaking.md#find-a-match):

```csharp
using System.Threading.Tasks;
using PurrNet;
using PurrNet.Services;
using PurrNet.Transports;
using UnityEngine;

public class MatchStarter : MonoBehaviour
{
    [SerializeField] private NetworkManager _network;
    [SerializeField] private PurrTransport _transport;

    private MatchmakingMatchData _match;

    public async Task Join(MatchmakingMatchData match)
    {
        _match = match;
        _transport.roomName = match.connection.serverAddress;

        if (!match.isHost)
        {
            _network.StartClient();
            return;
        }

        // The room has to be in the region of the match
        var relays = await PurrTransportUtils.MeasureRelayServersAsync(
            _transport.masterServer);
        var relay = relays.Find(r => r.server.region == match.region);
        _transport.SetServer(relay.server);

        _network.onServerConnectionState += OnServerState;
        _network.StartHost();
    }

    private async void OnServerState(ConnectionState state)
    {
        if (state != ConnectionState.Connected) return;
        _network.onServerConnectionState -= OnServerState;

        // Now the others get the room
        await PurrServices.matchmaking.PublishConnectionAsync(
            _match.id, _match.connection);

        // Shows PurrNet that the host is still there
        InvokeRepeating(nameof(KeepMatchOpen), 15f, 15f);
    }

    private void KeepMatchOpen() =>
        _ = PurrServices.matchmaking.GetMatchAsync(_match.id);
}
```

The host has 60 seconds to open the room and publish it. If it doesn't, the other players search again and keep the time they have already waited.

## Check who joins

Players send their id and `match.connection.connectionToken` when they connect. The host asks PurrNet whether they belong to the match:

```csharp
var check = await PurrServices.matchmaking.VerifyAdmissionAsync(
    matchId, playerId, connectionToken);

if (!check.success || !check.data.valid)
    Kick();
```

Only the host can ask.

## Good to know

* **A match ends when its host leaves.** A casual match closes after the host hasn't called `GetMatchAsync` for 2 minutes. Matchmaking doesn't pick another host.
* **Casual players can search again right away** when they leave the game. You don't have to report anything.
* **A competitive match still needs your server** to [report the result](ratings.md#report-the-result), even when a player hosts it.
* **A connection token belongs to one player.** Never show it or write it to a log.

## Next

* [Matchmaking](../matchmaking.md): find the match first.
* [Game Hosts](../game-hosts.md): run matches on dedicated servers instead.
