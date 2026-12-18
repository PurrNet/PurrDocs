---
icon: people-arrows
---

# Matchmaking

Players search a **queue**, alone or as a party, and PurrNet puts them in a match with players who can reach the same region. You set the queues up on the dashboard; the game searches with `PurrServices.matchmaking`.

A queue is one of two types, chosen when you create it:

| | Casual | Competitive |
| --- | --- | --- |
| For | getting players into a game quickly | fair, rated games |
| Shape | any number of teams, up to **16** players: co-op, free-for-all, duos, 5v5 | **two** teams of 1 to 8 |
| Hosting | a player hosts over the PurrNet relay | your dedicated server, or a player over the relay |
| Starts | when full, or smaller after a wait if the queue allows it | only when both teams are full |
| Ready check | none | every player accepts |
| Ratings | none | Elo, per queue and season |
| Sign-in | any, device id included | Steam, username/password or email/password (see [Sign-in](sign-in/README.md)) |
| Result | optional, from the host | required, from your server |

With dedicated hosting there are two ways to get a server for each match. Your own server code can claim the match, start a server and tell PurrNet its address (below). Or the scope uses **My own servers** ([Game Hosts](game-hosts.md)): PurrNet calls your cloud function to start the server and sends the players its address, and your backend claims nothing.

## Setting up queues

On the dashboard: your project → **Matchmaking** → **Create queue**. If the page says matchmaking is not enabled, follow its link to the project's services and request access.

- **Queue ID**: what the game searches with, such as `quick-play`. It never changes and is never reused: lowercase letters, digits, `_` and `-`, up to 64 characters.
- **Queue name**: shown to players; you can rename it any time.
- **Teams** and **players per team**: a full match. 1 team of 4 is co-op, 8 teams of 1 is a free-for-all. A party must fit on one team.
- Casual only: **start with fewer** lets a match start smaller once the longest-waiting player has waited **Wait for a full game** seconds (20 by default).
- Competitive only: **Hosting** (dedicated or player host), **Regions** (dedicated only: the IDs of where your servers run), **Season** (a new season ID starts everyone's rating fresh) and **Skill matching** (Strict, Balanced, Fast or Custom).
- **Advanced**: latency limits, the longest search (600 s by default), the heartbeat timeout (120 s), the ready check (30 s), the host start or allocation timeout (60 s) and the longest match (7200 s).

Player-hosted queues need the project's relay service; the page warns when it is off.

While players are searching, only the name and **Accept new searches** can change. To change anything else, turn **Accept new searches** off, save, and wait for the queue to empty.

A queue you no longer use is **archived**, never deleted: its history and ratings stay and its ID stays taken. An archived ID can **redirect** to a live queue, so builds already shipped with the old ID land in the new queue. Without a redirect, searching the old ID fails with 409.

## Finding a match

Searching is four steps: read the queue, measure latency to its regions, create a ticket, then poll the ticket until it names a match. PurrServices never polls for you.

```csharp
using PurrNet.Services;
using PurrNet.Transports;

// One search = one captured client, so a sign-out or scope change mid-search can't
// send its later calls (cancel included) as somebody else.
var matchmaking = PurrServices.matchmaking.CaptureSession();

var queues = await matchmaking.ListQueuesAsync();
if (!queues.success) { Debug.LogWarning(queues.error); return; }
var queue = Array.Find(queues.data.queues, q => q.Serves("quick-play"));

// Measure every region the queue lists, slow ones included.
var latencies = new Dictionary<string, float>();
if (queue.usesRelayRegions)
{
    var measured = await PurrTransportUtils.MeasureRelayServersAsync(transport.masterServer);
    foreach (var m in measured)
        if (m.error == null && Array.IndexOf(queue.regions, m.server.region) >= 0)
            latencies[m.server.region] = m.milliseconds;
}
else
{
    // Dedicated queue: queue.regions are your own servers' regions. Ping them yourself.
}

var request = new MatchmakingTicketRequest
{
    queueId = queue.id,
    requestId = Guid.NewGuid().ToString("N"), // keep it for retries of this search
    partySize = 1,
    latencies = latencies
};
var created = await matchmaking.CreateTicketAsync(request);
if (!created.success) { Debug.LogWarning(created.error); return; }

var ticket = created.data;
while (ticket.matchId == null)
{
    await Task.Delay(TimeSpan.FromSeconds(3 + UnityEngine.Random.value * 2)); // 3 to 5 s, with jitter
    var polled = await matchmaking.GetTicketAsync(ticket.id);
    if (!polled.success) { /* back off on 429 (retryAfterSeconds) and 503 */ continue; }
    ticket = polled.data;
    if (ticket.state is "cancelled" or "expired") return; // search ended
}

var match = (await matchmaking.GetMatchAsync(ticket.matchId)).data;
```

- **Keep polling.** `GetTicketAsync` and `GetMatchAsync` are also the player's heartbeat. A player who stops polling for the queue's heartbeat timeout loses their place.
- **`requestId`** is 8 to 80 letters, digits, `_` or `-`. If a create call fails without an answer, send the **same** request again: you get the same ticket back. A new search needs a new ID; the same ID with a different request is 409.
- **Latencies** must name regions from `queue.regions`, and at least one must be within the queue's latency ceiling. A player's limit starts at `config.maxLatencyMs` and relaxes as they wait, up to `config.latencyCeilingMs`. Never send made-up values.
- **Cancel** with `matchmaking.CancelTicketAsync(ticket.id)`. For a party it ends the whole ticket.
- A ticket goes `assembling` (party filling) → `queued` → `matched`, then ends `completed`, `cancelled` or `expired`.

{% hint style="warning" %}
On WebGL, `Task.Delay` never completes. Wait between polls in frames instead (a coroutine, or `Awaitable` on Unity 6).
{% endhint %}

## Parties

The leader creates the ticket with the party's size. While it is `assembling`, only the leader's ticket has an `inviteCode`. Send the ticket `id` and `inviteCode` to the other members through your own lobby or party UI, and each joins with their own sign-in:

```csharp
// Leader
var created = await matchmaking.CreateTicketAsync(new MatchmakingTicketRequest
{
    queueId = "duos", requestId = Guid.NewGuid().ToString("N"), partySize = 2, latencies = latencies
});
SendToParty(created.data.id, created.data.inviteCode);

// Each member
var joined = await PurrServices.matchmaking.CaptureSession().JoinTicketAsync(ticketId, inviteCode, myLatencies);
```

The ticket turns `queued` once the party is full. **Every member polls** the ticket: the leader cannot keep an absent teammate in. A party plays in a region its slowest member can reach, and stays together on one team.

## Accepting a match

Casual matches have no ready check: skip this.

A competitive match starts in state `ready`. Show a ready check and send the player's answer:

```csharp
await matchmaking.AcceptMatchAsync(match.id, accept: true);   // or false to decline
```

Poll the match while it is `ready`; each member of `match.teams` has `accepted`. When everyone accepts, the match moves on. When someone declines or the ready check times out, poll the ticket again: parties that had fully accepted go back in the queue with their original wait, everyone else's search ends, and those who declined or did not answer can't search again for **30 seconds**.

## Connecting to the match

A match goes `ready` (competitive only) → `allocating` → `active`, and ends `completed`, `cancelled` or `expired`. Keep calling `GetMatchAsync` until the match is `active` and `connection` is set.

| Field | Means |
| --- | --- |
| `teams` | the teams the match started with. A player's team is its index here. A casual match may have started smaller than `maxTeams` × `teamSize` |
| `region` | the region the match plays in. For a player-hosted match, the relay region the host opens its room in |
| `isHost`, `hostPlayerId` | player-hosted matches: who hosts |
| `connection.serverAddress`, `serverPort` | where to connect |
| `connection.connectionToken` | this player's own pass into the game. Never log it or show it to anyone |

**Dedicated server:** connect to `serverAddress:serverPort` once the match is `active`, and send the player's id and `connectionToken` in your game's connect handshake.

**Player host:** the elected host sees `isHost == true` and a connection while the match is still `allocating`. Its `serverAddress` is a relay room name (`serverPort` is 0). The host opens that room on the relay of `match.region`, starts listening, and only then publishes:

```csharp
var relay = measured.Find(m => m.server.region == match.region).server;
transport.SetServer(relay);
transport.roomName = match.connection.serverAddress;
// ... start the host, then:
await matchmaking.PublishConnectionAsync(match.id, match.connection);
```

The match turns `active` and the other players get the connection: they connect to the same room in the same region as clients. If the host does not publish within the host start timeout, the match expires and the other parties go back in the queue with their original wait.

**The host keeps polling `GetMatchAsync` every 15 seconds while the game runs.** A casual match whose host has been silent for the heartbeat timeout (never less than 45 seconds) is closed as `completed` with reason `host_left`.

A player host checks each player who connects, like a dedicated server does (below), but with its own sign-in: `PurrServices.matchmaking.VerifyAdmissionAsync(matchId, playerId, connectionToken)`. Only the elected host may call it.

In a casual queue, players are free the moment the match is `active`: each can search again after leaving the game, and nothing has to be reported. In a competitive queue, players stay held until your server reports the result.

## The game server side

Dedicated matches are claimed and finished by your own server code with `MatchmakingServerClient` and the project's secret key, like [`PlayerServerClient`](game-servers.md). It refuses any key that does not start with `sk_`.

```csharp
var server = MatchmakingServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    scope: "production",
    compatibility: gameVersion); // the players' Application.version
```

`scope` and `compatibility` must match the players': PurrServices sends `Application.version` as the compatibility, and only players with the same one are matched together. For a self-hosted backend, use `new MatchmakingServerClient(serverUrl, secretKey, scope, compatibility)`. Call it from Unity's main thread.

{% hint style="warning" %}
The secret key belongs on your server only: never in a player build, a ScriptableObject or an Inspector field.
{% endhint %}

### Claim, start, publish

```csharp
var claim = await server.ClaimAsync("allocator-1", queueId: "ranked-duos");   // region: optional filter
if (!claim.success || claim.data.match == null) return;   // nothing waiting

var match = claim.data.match;
var claimToken = claim.data.claimToken;

// Start a server for match.region outside PurrNet. Renew while it starts:
await server.RenewClaimAsync(match.id, "allocator-1", claimToken);

// Once it listens:
await server.PublishConnectionAsync(match.id, claimToken,
    new MatchmakingConnection { serverAddress = "eu1.mygame.com", serverPort = 7777 });
```

- A claim lasts at most **20 seconds** (`claimUntil`). Renew before then. A claim never outlives the match's allocation timeout.
- If a claim lapses, another worker may claim the match with a new token, and the old token can no longer publish. Shut down any server whose claim was lost or whose publish was refused.
- Publishing makes the match `active`. Sending the same connection again is safe.

### Checking who connected

Each player sends their id and `connectionToken` when they connect. Check it before letting them into gameplay:

```csharp
var check = await server.VerifyAdmissionAsync(matchId, claimedPlayerId, connectionToken);
if (check.success && check.data.valid)
    Accept(check.data.playerId, check.data.team);
else
    Kick();
```

The answer is `valid` only while the match is `active`. The same token works again for a reconnect until the match ends.

### Reporting the result

```csharp
await server.SubmitResultAsync(matchId, resultId: "match-42-final", winningTeam: 0);   // null for a draw
```

`winningTeam` is a team's index in `teams` (0 or 1 in a competitive match), or `null` for a draw or a game with no winner. The result updates ratings and frees the players in one step. Sending the same `resultId` and winner again returns the first result; a different result is 409. `resultId` follows the `requestId` rule.

Only your server can report a competitive result, even when a player hosted the game. In a casual queue, the host may report one with `PurrServices.matchmaking.SubmitResultAsync`: it is recorded and changes nothing.

### Cancelling

```csharp
await server.CancelMatchAsync(matchId, MatchmakingCancellationReason.ServerUnavailable);
```

Reasons are `AllocationFailed`, `ServerUnavailable` and `InvalidMatch`. Nobody's rating changes. A completed match cannot be cancelled. Your server decides forfeits and disconnects: players have no way to leave an active competitive match.

## Ratings

Competitive queues keep an Elo rating per player, queue and season:

```csharp
var rating = await PurrServices.matchmaking.GetRatingAsync("ranked-duos");
if (rating.success) Debug.Log($"{rating.data.rating} after {rating.data.gamesPlayed} games ({rating.data.season})");
```

- Everyone starts at the queue's starting rating (1500 by default).
- Each result moves ratings by team average, with K = 32 for a player's first 30 rated games, then 16. Ratings stay between 0 and 10,000.
- `SubmitResultAsync` answers each player's new `rating` and `delta`.
- A new season ID starts everyone fresh. A new game version does not.
- Casual queues have no ratings: `GetRatingAsync` on one is 400.

## Limits

| | |
| --- | --- |
| Queues per project | **32** live, plus **96** archived |
| Players in a match | **16** (`teams` × `teamSize`); competitive: 2 teams of 1 to **8** |
| Party size | 1 to the queue's `teamSize` |
| Searches at once per player | **1** ticket or match in a scope, across all queues |
| Players in one queue at once | **2048**, searching or held by a match (all scopes together) |
| Queue ID | 1 to 64 characters: lowercase letters, digits, `_` `-` |
| Queue name | **80** characters |
| Regions of a dedicated queue | 1 to **8**, each up to 32 characters |
| Regions in one ticket | **16**, each 0 to 10,000 ms |
| `requestId`, `resultId` | 8 to 80 letters, digits, `_` `-` |
| `workerId` | 1 to 80 letters, digits, `_` `.` `-` |
| `serverAddress` | **256** characters, no spaces; `serverPort` 0 to 65535 |
| Request body | **16 KiB** |
| Claim | **20 seconds**, renewable up to the allocation timeout |
| Cooldown after a failed ready check | **30 seconds** |
| Match history | kept **30 days**; ratings are kept |

Matchmaking calls share the player's lobby request budget.

## Errors

Matchmaking refusals carry a readable `error` and the status. Most carry no `errorCode`, so branch on `statusCode`; the text below is what `error` says.

| Status | `code` | When |
| --- | --- | --- |
| 400 | none | invalid request: "Invalid queue ID", "Unknown request field", a bad `requestId`, `resultId` or `workerId` |
| 400 | none | "Supply latency measurements for relay regions" (or configured regions), "Invalid latency measurement" |
| 400 | none | "No region meets this queue latency limit", "Party has no common region within the latency limit" |
| 400 | none | "Party must fit on one team", "Party skill spread exceeds the queue limit" |
| 400 | none | "Casual queues have no ratings", "winningTeam is not a team in this match" |
| 401 | `missing_player_session`, `invalid_player_session` | the player is not signed in |
| 403 | none | "Competitive matchmaking requires Steam, username/password or email/password authentication" |
| 403 | none | "The matchmaking service is not active for this project", "Matchmaking is not available for this project" |
| 403 | none | "Only the elected player host can publish its connection", "Only the game server or elected host can verify admission" |
| 403 | none | "A trusted project server must report this result": a player reporting a competitive result |
| 403 | none | "A project secret key is required", "A valid allocation claim is required" |
| 404 | none | "Queue not found", "Ticket not found", "Match not found", "Invitation not found" |
| 409 | none | "A player already has an active ticket or match" |
| 409 | none | "requestId was already used with a different request" |
| 409 | none | "Queue is paused", "Queue is archived" (an archived ID with no redirect) |
| 409 | none | "Party is no longer accepting players", "Party heartbeat expired" |
| 409 | none | "An active match must finish before requeueing": cancelling during an active competitive match |
| 409 | none | "Match is not awaiting allocation", "Connection already assigned" |
| 409 | none | "Allocation claim expired", "Allocation claim is no longer valid" |
| 409 | none | "A different result is already recorded", "Match is not active", "Rating changed since this match was formed" |
| 409 | none | "A completed match cannot be cancelled" |
| 413 | none | the body is over 16 KiB |
| 429 | none | "Ready-check cooldown: wait 30 seconds before requeueing", "Queue capacity reached; retry later" |
| 429 | `rate_limited` | over the request budget (`retryAfterSeconds`) |
| 503 | none | "Matchmaking is temporarily unavailable": send it again after a pause |

The full list is on [Limits & errors](limits-and-errors.md).

## Good to know

- **No backfill.** A match's players are fixed when it forms; a player who leaves is not replaced.
- **No host migration.** Matchmaking never picks a new host. A casual match ends when its host goes silent; in a competitive match your server decides what happens.
- **Competitive is two teams.** Rating more than two teams needs placements, which results don't carry yet.
- **Latency is measured by the game.** It helps match quality; it does not prove where a player is.
- **Players are matched per [scope](README.md#scopes) and game version.** Players in different scopes never meet, and neither do two builds with a different `Application.version`. A new version keeps ratings; a new scope has its own.
- **One search at a time.** Cancel the old ticket before starting another, or wait for it to end.
- Every call returns an `HttpResult` (`success`, `data`, `statusCode`, `error`, `retryAfterSeconds`); only cancellation through the `CancellationToken` throws.
- PurrLobby's PurrNet provider runs this whole flow for you, ready check and relay hosting included. Use the calls on this page for your own UI or flow.
