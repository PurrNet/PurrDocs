---
icon: server
---

# Game servers

Your dedicated server, or your studio's own backend, acts on any player of the project with the project's **secret key**. No player session is involved, and the [access policy](access-policy.md) does not apply: this is what writes the coins, the rank and the bans in a server-authoritative game.

| | |
| --- | --- |
| Key | the project's secret key, `sk_...` |
| Reaches | every player of its own project, in the scope it is sent with |
| Can't | change configuration (the access policy, shared data); be used from a game client |
| Requests | **1200 per minute** per project and scope, apart from every player's budget |
| Limits per player | the same as for the player: 100 keys, 64 KiB per value, 20 files, 5 MiB per file, 50 MiB in all |

{% hint style="danger" %}
The secret key belongs on your server only. Read it from the environment or a launch argument when the server starts. Never put it in a settings asset, a scene, a `.cs` file or anything else in the project: PurrServices stops the build if it finds one, and the service refuses it on the routes a game uses (`public_key_required`). If a secret key was ever in a build or in version control, revoke it.
{% endhint %}

## PlayerServerClient

```csharp
// On the server only. The key comes from the server's environment.
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

IPlayerDataClient data = server.Data(playerId);     // e.g. "steam:76561198000000000"
IPlayerFilesClient files = server.Files(playerId);
IPlayerStatsClient stats = server.Stats(playerId);  // any stat; a new name is created; see Stats & leaderboards
IPlayerFriendsClient friends = server.Friends(playerId);
IPlayerEntitiesClient entities = server.Entities(playerId);
```

`Data`, `Files`, `Stats`, `Friends` and `Entities` return the same interfaces, with the same result types, as `PurrServices.data`, `.files`, `.stats`, `.friends` and `.entities`; `server.Leaderboards` reads the same leaderboard pages a player gets ([Stats & leaderboards](stats-and-leaderboards.md)). Code written for one works on the other.

- **[Friends](friends.md)**: your server asks, accepts, follows, blocks and unblocks for the player. It is held to the project's friends mode, never to what the policy lets the player's client do.
- **[Entities](entities.md)**: your server creates, renames and deletes a player's characters (by default only it can), and reads and writes every name of what they hold. `server.LookupAsync(id)` says what any id of your project names.

`ForProject` takes the backend's address from the project's settings, the same one the game uses (in plain .NET, PurrNet's backend). For a self-hosted backend, give its URL: `new PlayerServerClient(backendUrl, secretKey, scope)`. Either refuses a key that does not start with `sk_`, and a backend URL that isn't HTTPS (plain HTTP only for your own machine). Make calls from Unity's main thread.

`playerId` is the id sign-in returns (in the game, `PurrServices.auth.playerId`). A server may write to a player before they ever sign in.

{% hint style="warning" %}
The server can act on any player, so be sure which player you are acting for. A modified client can claim any player id: don't grant coins to an id just because a client sent it.
{% endhint %}

How your server learns who connected, today:

- **Matchmade games:** each matched player gets a `connectionToken` with the match. The player sends it when they connect, and your server checks it with `MatchmakingServerClient.VerifyAdmissionAsync(matchId, playerId, connectionToken)`. Act for the player only when the answer is `valid`, and use the `playerId` the answer gives.
- **Every other way in** (a direct connection, a lobby, a server list): a **server ticket**, below.

## Knowing who connected: server tickets

The player's client asks for a one-time ticket and sends it to your server with its player id. Your server checks it with the secret key. The player's session never leaves their device: a session opens the whole account, deletion included, so it must never be sent to a game server.

On the player's client, right before connecting:

```csharp
var ticket = await PurrServices.account.GetServerTicketAsync();
if (ticket.success)
    SendToServer(PurrServices.playerId, ticket.data.ticket);   // over your game's own connection
```

On the server, when the player's message arrives:

```csharp
var check = await server.VerifyTicketAsync(claimedPlayerId, receivedTicket);
if (check.success && check.data.valid)
    Accept(check.data.playerId);          // from here on, act for this player
else
    Kick();                               // errorCode == PlayerDataErrors.TicketRejected
```

| | |
| --- | --- |
| Lifetime | **2 minutes** (`PlayerDataLimits.TicketLifetimeSeconds`) |
| Uses | **once**: a second check of the same ticket is refused |
| Unused tickets per player | **10** (403 `ticket_limit` with `limit`; they free up as they expire) |
| Proves | only that player, only to your project's secret key, only in the same [scope](README.md#scopes) |

Every failed check answers the same 403 `ticket_rejected`, whether the ticket was unknown, expired, already used or another player's, so a cheater learns nothing from trying. A failed check does not use the ticket up. Deleting an account deletes its tickets first. A real ticket of a [banned](#banning-a-player) player answers 403 `player_banned` (with `expiresAt`) instead, and is used up.

## Banning a player

```csharp
await server.BanAsync(playerId, DateTime.UtcNow.AddDays(7)); // for a week
await server.BanAsync(playerId, null);                       // for good
var ban = await server.GetBanAsync(playerId);                // ban.data.banned, ban.data.expiresAt
await server.LiftBanAsync(playerId);
```

- A banned player is refused on every request with 403 `player_banned` and `expiresAt` (null: for good), except deleting their own account and taking their export, which the stores and data protection law require.
- **A ban outlives the account.** Deleting the account and signing in again under the same id (the same Steam account, say) is still banned. That is why the ban holds nothing but a keyed hash of the id and when it ends: no reason, no name. Keep a reason in the player's `private.*` data if the game shows one.
- Only the secret key bans. A cloud code function acting for a player can't ban, read or lift a ban.
- Signing in to PurrNet itself still works for a banned player (lobbies, the relay); what your backend and your servers do for them stops.

## Granting coins safely

Two grants at the same moment must add up, not overwrite each other. Write with the version you read and retry on a conflict:

```csharp
public async Task<HttpResult<PlayerDataEntry<int>>> GrantCoinsAsync(string playerId, int amount)
{
    IPlayerDataClient data = server.Data(playerId);

    for (int attempt = 0; ; attempt++)
    {
        var current = await data.GetAsync<int>("server.coins");
        if (!current.success && current.errorCode != PlayerDataErrors.NotFound)
            return current;

        int balance = current.success ? current.data.value : 0;
        int version = current.success ? current.data.version : 0;

        var written = await data.SetAsync("server.coins", balance + amount, ifVersion: version);
        if (written.success || written.errorCode != PlayerDataErrors.VersionConflict || attempt >= 4)
            return written;
    }
}
```

The player's game reads `server.coins` with `PurrServices.data.GetAsync<int>("server.coins")` and can't change it.

## Erasing and exporting

```csharp
await server.DeleteAllAsync(playerId);        // every value, every file and the account, whatever the policy keeps
var copy = await server.ExportAsync(playerId); // everything held for the player, hidden values included
```

These are for answering a player's request that reached you some other way. See [Deleting & exporting accounts](accounts.md).

## Shared data

`server.Publisher` reads your account's [shared data](shared-data.md), `private.*` names included. It is read-only here too: a game server can't change what your other games are told.

`server.ProjectData` reads and writes this game's [project data](project-data.md), `private.*` names included: an XP boost, an event's end, a kill switch every player reads.

## Calling your cloud code

`server.Functions` calls your [cloud code](cloud-code/README.md) functions deployed for servers (`callers` `Servers` or `Any`), for the player it names or for nobody. A function only your servers may call is not there for players at all: use one for anything a player must never trigger, such as the rewards of a match.

```csharp
await server.Functions.RewardMatchAsync(new MatchResult { won = true }, playerId); // typed, generated from your functions
await server.Functions.CallAsync<object>("rewardMatch", new { won = true }, playerId); // or by name
```

Over HTTP: `POST /api/server/functions/<name>` with `{ "args": ..., "playerId": "<optional>" }`.

## Signing players in

A server can also sign players in by ids of its own. That is a separate switch, off by default: see [Your game server](sign-in/game-server.md).

## Over HTTP

Without Unity, send `Authorization: Bearer <secret key>` and `X-Purr-Scope` to the same routes under `/api/server/players/<playerId>/...`, with the player id URL-encoded:

| Route | |
| --- | --- |
| `GET`, `POST /api/server/players/<id>/data` | list; several changes as one |
| `GET`, `PUT`, `DELETE /api/server/players/<id>/data/<key>` | one value, `ifVersion` included |
| `GET /api/server/players/<id>/files` | list |
| `GET`, `PUT`, `DELETE /api/server/players/<id>/files/<name>` | one file |
| `DELETE /api/server/players/<id>` | erase the player |
| `GET /api/server/players/<id>/export` | everything held for the player |
| `GET /api/server/publisher/data[/<key>]` | shared data, `private.*` included |

The answers are the same JSON as the player's own routes. A public or admin key on these routes is refused with `secret_key_required`.
