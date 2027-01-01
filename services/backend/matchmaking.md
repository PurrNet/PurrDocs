---
icon: people-arrows
description: Let players search a queue, alone or as a party, and put them in casual or rated matches with players near them.
---

# Matchmaking

Players search a queue, alone or as a party, and PurrNet puts them in a match with players near them. You create the queues on the dashboard, and the game searches with `PurrServices.matchmaking`.

[PurrLobby](../../tools/purrlobby/README.md) can run the whole search for you, with a screen for it. This page is for your own UI. The players have to be [signed in](sign-in/README.md) first.

## Create a queue

On the dashboard, open your project's **Matchmaking** page and press **Create queue**. A queue is one of two types:

| | Casual | Competitive |
| --- | --- | --- |
| For | Getting into a game quickly | Fair matches with a rating |
| Teams | Any number, up to 16 players in total | Two teams of 1 to 8 |
| Starts | When it's full, or smaller after a wait if you allow it | When it's full and every player accepted |
| Result | Not needed | Your server reports who won |
| Sign-in | Any | Steam, or a username or email with a password |

Give it a **Queue ID** such as `quick-play`, the number of teams and the players per team. **Hosting** sets where a match runs: a player hosts it over the PurrNet relay, or a [dedicated server](game-hosts.md) does.

## Find a match

The game measures its latency to the queue's regions, creates a ticket and waits until the ticket has a match:

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using PurrNet.Services;
using PurrNet.Transports;
using UnityEngine;

public class MatchSearch : MonoBehaviour
{
    [SerializeField] private PurrTransport _transport;

    // Returns the match to join, or null when the search ended
    public async Task<MatchmakingMatchData> Find(string queueId)
    {
        // The whole search uses the player who started it
        var matchmaking = PurrServices.matchmaking.CaptureSession();

        var queues = await matchmaking.ListQueuesAsync();
        if (!queues.success) return Failed(queues.error);
        var queue = Array.Find(queues.data.queues, q => q.Serves(queueId));

        var created = await matchmaking.CreateTicketAsync(
            new MatchmakingTicketRequest
            {
                queueId = queue.id,
                requestId = Guid.NewGuid().ToString("N"),
                latencies = await MeasureRegions(queue),
            });
        if (!created.success) return Failed(created.error);

        string ticketId = created.data.id;
        using var watch = matchmaking.WatchTicket(ticketId);
        while (true)
        {
            var ticket = await matchmaking.GetTicketAsync(ticketId);
            if (ticket.success)
            {
                if (ticket.data.state is "cancelled" or "expired")
                    return null;

                string matchId = ticket.data.matchId;
                if (matchId != null)
                {
                    var match = await matchmaking.GetMatchAsync(matchId);
                    if (match.success && match.data.connection != null)
                        return match.data;
                }
            }

            await watch.WaitForChangeAsync(TimeSpan.FromSeconds(4));
        }
    }

    private async Task<Dictionary<string, float>> MeasureRegions(
        MatchmakingQueue queue)
    {
        var latencies = new Dictionary<string, float>();
        var relays = await PurrTransportUtils.MeasureRelayServersAsync(
            _transport.masterServer);

        foreach (var relay in relays)
        {
            if (relay.error != null) continue;

            string region = relay.server.region;
            if (Array.IndexOf(queue.regions, region) >= 0)
                latencies[region] = relay.milliseconds;
        }
        return latencies;
    }

    private static MatchmakingMatchData Failed(string error)
    {
        Debug.LogWarning(error);
        return null;
    }
}
```

`WaitForChangeAsync` ends when something happened to the ticket or its match. While PurrNet can't be reached that way, it ends after the 4 seconds you pass.

To stop searching, call `CancelTicketAsync(ticketId)`. The loop above then returns `null`.

## Join the match

`match.connection` says where to play:

* **On a dedicated server,** connect to `serverAddress` and `serverPort`. Send the player's id and `connectionToken` along, so that your server can [check who connected](matchmaking/your-own-servers.md#check-who-connected).
* **With a player as the host,** `match.isHost` is true for the one who hosts. `serverAddress` is the name of the relay room, which the host opens and the others join. See [Matches hosted by a player](matchmaking/player-host.md).

`match.teams` has the players of each team.

## Good to know

* **A competitive match starts with a ready check.** The player has to accept it before there is a connection. See [Parties & ready check](matchmaking/parties-and-ready-check.md).
* **Keep the loop running during the search.** A player who stops asking loses their place in the queue after 2 minutes.
* **A player searches one queue at a time.** Cancel the old ticket before you create another.
* **Players only meet players of the same game version** (`Application.version`) and [scope](README.md#scopes).
* **Nobody fills an empty seat.** A match keeps the players it started with.

## Next

* [Queue settings](matchmaking/queue-settings.md): smaller matches, regions, skill, waiting times and retiring a queue.
* [Parties & ready check](matchmaking/parties-and-ready-check.md): search together and accept a match.
* [Results & ratings](matchmaking/ratings.md): report who won and show a player's rating.
* [Matchmaking limits & errors](matchmaking/limits.md): what each refusal means.
