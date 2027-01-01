---
description: Let your own backend claim dedicated matches, start a server for each one, check who connects and cancel a match.
---

# Matches on your own servers

A queue with **Dedicated server** needs a server for every match. The easiest way is [Game Hosts](../game-hosts.md): PurrNet starts the server or uses one you keep running, and you don't need this page.

If your own backend manages the servers, it claims each match with `MatchmakingServerClient` and tells PurrNet the address.

## Connect your backend

The client needs your project's secret key, the scope and the players' game version (`Application.version`):

```csharp
var server = MatchmakingServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    scope: "production",
    compatibility: "1.2.0");
```

{% hint style="warning" %}
Keep the secret key on your server. Never put it in a player build, a ScriptableObject or an Inspector field.
{% endhint %}

## Start a server for a match

Ask for a match regularly. When you get one, start a server in its region and publish the address once it listens:

```csharp
var claim = await server.ClaimAsync("allocator-1", queueId: "ranked-duos");
if (!claim.success || claim.data.match == null) return;   // none waiting

var match = claim.data.match;
var claimToken = claim.data.claimToken;

StartServerIn(match.region);

// Every 10 seconds or so while the server starts
await server.RenewClaimAsync(match.id, "allocator-1", claimToken);

// When it listens
await server.PublishConnectionAsync(match.id, claimToken,
    new MatchmakingConnection
    {
        serverAddress = "eu1.mygame.com",
        serverPort = 7777,
    });
```

A claim lasts 20 seconds. If you don't renew it, another worker can take the match. Shut your server down if renewing or publishing is refused.

## Check who connected

Players send their id and `connectionToken` when they connect. Check both before you let them play:

```csharp
var check = await server.VerifyAdmissionAsync(
    matchId, playerId, connectionToken);

if (check.success && check.data.valid)
    Accept(check.data.playerId, check.data.team);
else
    Kick();
```

The same token works again when the player reconnects.

## Cancel a match

Cancel it when no server can run it. Nobody's rating changes:

```csharp
await server.CancelMatchAsync(
    matchId, MatchmakingCancellationReason.ServerUnavailable);
```

The other reasons are `AllocationFailed` and `InvalidMatch`.

## Good to know

* **You have 60 seconds** to publish an address. Raise **Allocation timeout** in the queue's advanced settings if your servers need longer.
* **Report the result** of a competitive match, or its players can't search again until the match times out. See [Results & ratings](ratings.md#report-the-result).
* **Your server decides about disconnects.** Players can't leave a running competitive match on their own, so it's up to you when one counts as lost.

## Next

* [Results & ratings](ratings.md): report who won.
* [Game Hosts](../game-hosts.md): let PurrNet get the server for each match.
* [Matchmaking limits & errors](limits.md): what each refusal means.
