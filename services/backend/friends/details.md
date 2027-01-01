---
description: Every friends call and state, other ways to find a player, what players can't find out, and what deleting an account does.
---

# More about friends

## Every call

All of these are on `PurrServices.friends`, and on `server.Friends(playerId)` for your server.

| Call | |
| --- | --- |
| `GetFriendsAsync()` | Friends, and requests in both directions |
| `RequestAsync(id)` | Send a request. If the other player already sent one, you become friends |
| `AcceptAsync(id)` | Accept a request. Fails with `not_found` if there is none |
| `RemoveAsync(id)` | End a friendship, decline a request or take one back |
| `BlockAsync(id)`, `UnblockAsync(id)`, `GetBlockedAsync()` | Block players |
| `GetCodeAsync()`, `ResetCodeAsync()`, `FindByCodeAsync(code)` | Friend codes |
| `FollowAsync(id)`, `UnfollowAsync(id)`, `GetFollowingAsync()` | [Follow players](follows.md) |
| `GetFollowersAsync()`, `RemoveFollowerAsync(id)` | The player's followers |

Each entry of a list has a `playerId`, a `displayName`, a `state` and the time it began, `since`.

| `state` | |
| --- | --- |
| `friends` | Both agreed |
| `incoming` | The other player sent a request |
| `outgoing` | The player sent a request and has no answer yet |
| `following` | The player follows them |
| `blocked` | The player blocked them |

## Find a player

Every call needs the other player's id. You can get it from:

* **A friend code,** with `FindByCodeAsync`.
* **A list.** Every entry of friends, followers and blocks has a `playerId`.
* **A leaderboard.** Every [entry](../stats-and-leaderboards.md#show-a-leaderboard) has one too, for an "add friend" button next to a score.
* **Your game server,** for example for two players of the same match. A [server ticket](../game-servers.md#check-who-connected) proves who a player is.
* **An exact name,** if you run your own backend and turn on [finding a player by name](../self-hosting/player-names.md#find-a-player-by-name).

You can't list all players. For an invite link, put the friend code in a URL of your own.

## Give a player a new code

If a code got into the wrong hands:

```csharp
var fresh = await PurrServices.friends.ResetCodeAsync();
```

The old code no longer finds anyone. A player can look up 20 codes a minute, and codes are too long to guess.

## What players can't find out

* **A request always looks sent.** The player isn't told that the other one blocked them, has 100 requests waiting, or doesn't exist.
* **A request that couldn't arrive** isn't delivered later by itself. Sending it again works once there is room, or the block is lifted.
* **Names are null** for sent requests, follows and blocks. A player only sees the name of a friend, of someone who sent them a request, and of a follower.
* **Only the player who blocked** gets the error `blocked`, when they send a request to someone they blocked.

Blocking someone also ends a friendship, requests and follows between the two.

## Ask for the list as often as you need

If nothing has changed, the answer is tiny and `GetFriendsAsync` gives you the last list again. It still counts toward the player's [requests per minute](../limits-and-errors.md#requests-per-minute).

## Deleting accounts

When a player [deletes their account](../accounts.md), they disappear from everyone's lists. If they sign in again, they start with no friends and a new code.

Blocks stay. Otherwise, a blocked player could delete their account and come back with the same Steam account. The block is kept without the player's id, and it works again when that player returns and tries to reach the one who blocked them. `UnblockAsync` with the id lifts it.

A kept block still counts as one of the 500. The export of the player who blocked has them as a number, `keptBlocks`.

## Limits

| | |
| --- | --- |
| Friends and sent requests | 200 for each player |
| Requests waiting for one player | 100 |
| Players someone follows | 500 |
| Blocked players | 500 |
| Changes | 30 a minute for each player |
| Requests to the same player | 5 an hour |
| Codes looked up | 20 a minute for each player |

What your server does counts toward the server's limit, not the player's. [Limits & errors](../limits-and-errors.md) has every error.

There are no groups or clans yet.

## Next

* [Friends](../friends.md): codes, requests and the friends list.
* [Follow a player](follows.md): follows that need no answer.
* [Trading](../inventory/trading.md): let friends swap items.
