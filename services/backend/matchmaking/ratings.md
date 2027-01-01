---
description: Report who won a matchmaking match from your server, and show each player's rating in a competitive queue.
---

# Results & ratings

Competitive queues keep a rating for each player. Your server reports who won, and PurrNet updates the ratings and lets the players search again.

## Report the result

On a server from [Game Hosts](../game-hosts.md) with PurrLobby, one line is enough:

```csharp
await DedicatedGameServer.current.ReportResultAsync(winningTeam: 0);
```

If your own backend [manages the servers](your-own-servers.md), use its `MatchmakingServerClient`:

```csharp
var result = await server.SubmitResultAsync(
    matchId, resultId: "match-42-final", winningTeam: 0);
```

`winningTeam` is the team's index in `match.teams`. Pass `null` for a draw. Sending the same `resultId` again changes nothing, so you can retry safely.

`result.data.ratings` has each player's new `rating` and how much it changed, in `delta`.

## Show a rating

```csharp
var rating = await PurrServices.matchmaking.GetRatingAsync("ranked-duos");
if (rating.success)
    Debug.Log($"{rating.data.rating} ({rating.data.gamesPlayed} games)");
```

## How ratings change

Ratings are Elo ratings between 0 and 10,000, one per player, queue and season. Everyone starts at 1500, or at the **Starting rating** of the queue. A result compares the average ratings of the two teams. A player's rating moves faster in their first 30 rated games (K is 32, then 16).

## Good to know

* **Only your server can report a competitive result,** also when a player hosted the match.
* **A new season starts everyone fresh.** Change the queue's **Season** on the dashboard. A new game version keeps the ratings.
* **Casual queues have no ratings.** The host of a casual match can still store a result with `PurrServices.matchmaking.SubmitResultAsync`.
* **Matches stay in the history for 30 days.** Ratings stay for good.

## Next

* [Queue settings](queue-settings.md): how close the ratings in a match have to be.
* [Stats & leaderboards](../stats-and-leaderboards.md): wins, kills and rankings of your own.
