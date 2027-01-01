---
description: Limits for game servers, calling cloud code from one, exporting or erasing a player, shared data and the HTTP routes.
---

# More about game servers

The rest of what a [game server](../game-servers.md) can do with the secret key.

## Call your cloud functions

A [cloud function](../cloud-code/README.md) with `callers = FunctionCallers.Servers` can only be called by your servers. Use one for what a player must never start, such as the rewards of a match:

```csharp
await server.Functions.CallAsync<object>(
    "rewardMatch", new { won = true }, playerId);
```

Leave out the player id for a function that isn't about one player. [Typed calls](../cloud-code/hosted/typed-calls.md) work here too.

## Read data that isn't about one player

| | |
| --- | --- |
| `server.ProjectData` | Your game's [project data](../project-data.md). A server can change it, for example to start an event |
| `server.Publisher` | Your account's [shared data](../shared-data.md), read only |
| `server.Leaderboards` | The [leaderboards](../stats-and-leaderboards.md) that players see |
| `server.LookupAsync(id)` | What an id belongs to: a player or an [entity](../entities.md) |

All of them include the names that start with `private.`.

## Export or erase a player

When a player asks you for their data, or to be forgotten:

```csharp
var copy = await server.ExportAsync(playerId);
await server.DeleteAllAsync(playerId);
```

`DeleteAllAsync` erases every value, every file and the account. See [Deleting & exporting accounts](../accounts.md).

## Sign players in with your own accounts

Your server can also create sessions for players of your own account system. This is off until you turn it on. See [Your game server](../sign-in/game-server.md).

## Your own backend

`ForProject` uses the address in your project's settings. If you [host the backend yourself](../self-hosting.md), pass its address:

```csharp
var server = new PlayerServerClient(
    "https://backend.mygame.com", secretKey, "production");
```

It has to be HTTPS, except on your own machine.

## Over HTTP

Without C#, send `Authorization: Bearer <secret key>` and `X-Purr-Scope: <scope>` with each request. URL-encode the player id.

| Route | |
| --- | --- |
| `GET`, `POST /api/server/players/<id>/data` | List the values, or change several together |
| `GET`, `PUT`, `DELETE /api/server/players/<id>/data/<key>` | One value |
| `GET /api/server/players/<id>/files` | List the files |
| `GET`, `PUT`, `DELETE /api/server/players/<id>/files/<name>` | One file |
| `GET /api/server/players/<id>/export` | Everything held for the player |
| `DELETE /api/server/players/<id>` | Erase the player |
| `GET /api/server/publisher/data[/<key>]` | Shared data |
| `POST /api/server/functions/<name>` with `{ "args", "playerId" }` | Call a function |

## Limits and errors

| | |
| --- | --- |
| Requests | **1,200** a minute per project and scope |
| What a player can store | The same as when they save it themselves: see [Limits & errors](../limits-and-errors.md#player-data-and-files) |
| Unused server tickets | **10** per player, then `ticket_limit` until one expires |
| `ticket_rejected` | The ticket is unknown, expired, used, from another scope or another player's |
| `player_banned` | The ticket is fine, but the player is [banned](bans.md) |
| `secret_key_required` | You used a public or admin key |
| `public_key_required` | You used the secret key where the game's key belongs |
