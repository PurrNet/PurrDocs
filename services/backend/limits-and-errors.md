---
icon: gauge
description: How much a player and a project can store, how many requests they can send, and how to handle an error.
---

# Limits & errors

The backend is free, and a limit never turns into a bill. A request over a limit fails with an error that says what went wrong.

Did you get an error? [Error codes](limits-and-errors/error-codes.md) has all of them, by subject.

## Handle an error

Every call returns a result. Compare `errorCode` in your code, and show or log `error`, which is a text for people:

```csharp
var saved = await PurrServices.data.SetAsync("loadout", loadout);

if (saved.success)
    Debug.Log("Saved");
else if (saved.errorCode == PlayerDataErrors.RateLimited)
    Debug.Log($"Try again in {saved.retryAfterSeconds} seconds");
else
    Debug.LogError($"{saved.errorCode}: {saved.error}");
```

`PlayerDataErrors` has a constant for most codes, and `PlayerDataLimits` for most of the limits below. `saved.errorDetail` often says more, such as the limit you reached.

## Requests per minute

| Who | Requests |
| --- | --- |
| A player | 120 |
| Your game servers, all together | 1200 |
| All players behind one internet address | 600 |
| Sign-ins from one network | 120, with 20 new accounts an hour |
| The dashboard and your admin key | 60 |

Data, files, stats, items and friends all count. Several changes in one call count as one each. A player's requests run two at a time, and others wait for their turn, so you can send a few together when your game starts.

These calls have a lower limit:

| Call | Limit for a player |
| --- | --- |
| Change friends | 30 a minute |
| Ask the same player to be friends | 5 an hour |
| Look up a friend code | 20 a minute |
| Look up a player or entity id | 60 a minute |
| Start a purchase with real money | 10 a minute |

[Lobbies](lobbies/limits.md) and [matchmaking](matchmaking/limits.md) count on their own.

## Player data and files

These hold for a player, and again for each of their [entities](entities.md).

| | Limit |
| --- | --- |
| Values | 100 |
| Size of a value | 64 KiB as JSON |
| Files | 20 |
| Size of a file | 5 MiB, and 50 MiB for all files |
| Changes in one call | 25, and 256 KiB together |
| A name | 1 to 64 letters, digits, `.` `_` `-`, starting with a letter or digit |

## Shared data and project data

| | Limit |
| --- | --- |
| Values | 200 for each, in every scope |
| Size of a value | 64 KiB as JSON |

## Stats and leaderboards

| | Limit |
| --- | --- |
| Stats | 50 in every scope |
| Stats changed in one call | 25 |
| A value | A whole number up to 9,007,199,254,740,991, positive or negative |
| Leaderboard page | 100 entries, starting at place 10,000 at most |
| Around the player | 25 above and 25 below, down to place 10,001 |
| Periods | The current one and the one before |

## Items and trades

| | Limit |
| --- | --- |
| Items in the catalog | 200 |
| Currencies in one price | 4 |
| Changes in one call | 25 |
| Items with their own data (instances) | 500 for each player, with 4 KiB of data each |
| Seasons | 50, each up to 366 days |
| Battle passes | 20, each up to 100 tiers |
| A trade | 10 lines on each side, open for 5 minutes to 7 days |
| Products for real money | 50 |
| Orders a player hasn't finished | 10, each for 24 hours |

## Entities and friends

| | Limit |
| --- | --- |
| Entity types | 8 in every scope |
| Entities | 16 for each player, all types together |
| Friends, with the requests they sent | 200 |
| Requests waiting for a player | 100 |
| Follows, and blocks | 500 each |

## Accounts and history

| | Limit |
| --- | --- |
| Ways to sign in for one account | 10 |
| Unused server tickets | 10 for each player, each for 2 minutes |
| Rules in the access policy | 50 for data and 50 for files |
| Change history | The newest 1000 changes in every scope |
| Privacy log | 3 years |

## Cloud code

| | Limit |
| --- | --- |
| Functions | 100 in every scope |
| Time for a call | 100 ms to 15 s, 5 s by default |
| Arguments | Up to 64 KiB, 16 KiB by default |
| Result | Up to 256 KiB, 64 KiB by default |
| Calls of one function by a player | 1 to 600 a minute, 60 by default |
| Calls a month | [Fair use](cloud-code/README.md#fair-use) |

## Good to know

* **A whole project** can store 2 GB of values and 10 GB of files, in up to 10 scopes. Its players can download 500 GB of files a month.
* **A change to your configuration** reaches every server within 10 seconds.
* **PurrServices waits for you.** When the server is too busy to start a request, it sends it again by itself.
* **Need more?** [Ask on Discord](https://discord.gg/NP9tP9Qx9R).

## Next

* [Error codes](limits-and-errors/error-codes.md): what each code means and what to do.
* [Lobby limits](lobbies/limits.md): players, metadata and chat.
* [Matchmaking limits](matchmaking/limits.md): queues, matches and searches.
