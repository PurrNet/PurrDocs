---
description: Let friends search for a match together, and let players accept a competitive match before it starts.
---

# Parties & ready check

A party is a group of players who search together and play on the same team. A ready check asks every player of a competitive match to accept it before it starts.

## Search as a party

The leader creates the ticket with the size of the party and sends its `id` and `inviteCode` to the others, for example in the [lobby's metadata](../lobbies.md#share-the-settings-and-who-is-ready):

```csharp
var created = await matchmaking.CreateTicketAsync(
    new MatchmakingTicketRequest
    {
        queueId = "duos",
        requestId = Guid.NewGuid().ToString("N"),
        partySize = 2,
        latencies = latencies,
    });
if (created.success)
    SendToParty(created.data.id, created.data.inviteCode);
```

Each member joins that ticket with their own latencies:

```csharp
var joined = await matchmaking.JoinTicketAsync(
    ticketId, inviteCode, myLatencies);
```

The search starts when everyone has joined. From then on, every member runs the loop from [Find a match](../matchmaking.md#find-a-match) with the same ticket. If one of them stops, the party loses its place.

## Accept a match

A competitive match has the state `ready` until everyone accepts it. In the search loop, look at the match before you look at its connection:

```csharp
if (match.data.state == "ready")
    ShowReadyCheck(match.data);   // each player in teams has accepted

// When the player presses a button
await matchmaking.AcceptMatchAsync(matchId, accept: true);
```

When everyone accepts, the match gets its connection. If somebody declines or doesn't answer within 30 seconds:

* parties where everyone accepted search again and keep the time they have already waited.
* the search of everyone else ends.
* the players who declined or didn't answer have to wait 30 seconds before they search again.

## Good to know

* **The party plays in a region** that its slowest member can still reach.
* **Cancelling ends the search for the whole party.**
* **`ticket.state`** is `assembling` until the party is complete, then `queued`, then `matched`.
* **Leaving while a server starts costs more.** A player who leaves a match while PurrNet is starting its server waits 5 minutes before the next search.

## Next

* [Matchmaking](../matchmaking.md): the search loop and joining the match.
* [Results & ratings](ratings.md): what happens after the match.
