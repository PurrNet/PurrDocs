---
icon: user-group
---

# Friends

A player's friends, the players they follow, and the players they blocked. Friends are two-way by default, like Steam: one player asks, the other accepts, and either can end it for both. A project can switch to one-way follows instead, or allow both.

```csharp
var friends = PurrServices.instance.friends;

await friends.RequestAsync("steam:76561198000000001");   // ask

var list = await friends.GetFriendsAsync();
foreach (var f in list.data.friends)
    Debug.Log($"{f.displayName ?? f.playerId}: {f.state}");

await friends.AcceptAsync("steam:76561198000000002");     // they asked me
await friends.RemoveAsync("steam:76561198000000001");     // unfriend, cancel or decline
await friends.BlockAsync("steam:76561198000000003");
```

Other players are named by the id sign-in returns (`steam:76561198000000000`), always within your own project and [scope](README.md#scopes).

| | |
| --- | --- |
| Friends plus requests sent | **200** per player |
| Requests waiting for one player | **100** |
| Players followed | **500** |
| Blocks | **500**, kept blocks included |
| Followers | no limit |
| Friend changes | **30 per minute** per player, and at most **5 requests per hour** to the same player |

## Modes

Set in the `friends` section of the [access policy](access-policy.md#friends-and-entities):

```json
"friends": { "mode": "mutual", "player": "write" }
```

| Field | Values |
| --- | --- |
| `mode` | `mutual` (default): request and accept. `follow`: one-way, no answer needed, nothing reaches the one followed. `both`: either |
| `player` | what the player's own game client may do. `write` (default): everything. `read`: list only; only your [game server](game-servers.md) changes friends. `none`: nothing; only your server sees or changes them |

A call of the other mode fails with 403 `friends_mode` (`PlayerDataErrors.FriendsMode`), for players and your server alike. A change the `player` setting keeps from the client fails with 403 `server_only`.

## The list

Each player has their own side of every relationship and sees only that side. An entry is a `FriendEntry`: `playerId`, `displayName`, `state` and `since`.

| `state` (`FriendState`) | Means |
| --- | --- |
| `outgoing` | I asked; they have not answered |
| `incoming` | they asked me |
| `friends` | both agreed |
| `following` | I follow them, one-way |
| `blocked` | I blocked them |

| Call | |
| --- | --- |
| `GetFriendsAsync()` | friends and requests both ways |
| `RequestAsync(id)` | ask. When they already asked you, you become friends at once |
| `AcceptAsync(id)` | accept their request; `not_found` when there is none, so an Accept button never sends a new request |
| `RemoveAsync(id)` | unfriend, cancel a request or decline one, on both sides |
| `GetFollowingAsync()`, `FollowAsync(id)`, `UnfollowAsync(id)` | one-way follows |
| `GetFollowersAsync(limit, after)` | who follows the player, a page at a time (`next` is the `after` of the next page, null at the end) |
| `RemoveFollowerAsync(id)` | remove a follower; they may follow again |
| `GetBlockedAsync()`, `BlockAsync(id)`, `UnblockAsync(id)` | blocks |

**Polling.** There is no push: a new request shows up at the next poll. Polling is cheap: every list answers with an `ETag`, and when nothing changed the service answers "not modified" with no body and PurrServices returns the last answer.

**Names.** `displayName` is the name the player shows on leaderboards. It is set only for a player who made themselves known to the caller: a friend, a request received, a follower. Requests sent, follows and blocks show `null`, so naming an id never tells whether it has an account or what it is called. Show the name as plain text, never as rich text.

## Nothing of the other side is revealed

Whether an id has an account, whether that player blocked you, and whether their requests are full: none of it is ever told.

- **A request always answers `outgoing`.** If the other player blocked you or has 100 requests waiting, it waits on your side alone. Asking again delivers it once it can.
- **Blocking ends everything between the two**: friendship, requests either way, follows. Only the blocker's `blocked` entry is left. The one blocked gets the same answers as before; their requests and follows never reach the blocker.
- **Only the blocker is told about their own block**: 409 `blocked` when they try to ask or accept someone they blocked. Only they can lift it.
- A request to an id nobody holds waits like any other.

## Follows

Following is one row, on the follower's side, so a well-known player may have any number of followers. Unfollowing ends only your own follow.

- A friend is never also a follow: following a friend answers `friends`.
- Following someone who already asked you is 409 `request_waiting`: answer the request first.
- A request takes the place of a follow without losing it (`followingSince`): taken back or declined, the follow comes back; accepted, the two are friends.

## Friends leaderboard

The player ranked among their friends and the players they follow, in the full board's order:

```csharp
var board = await PurrServices.instance.stats.GetLeaderboardOfFriendsAsync("highscore");
foreach (var entry in board.data.entries)
    Debug.Log($"#{entry.rank} {entry.displayName ?? "?"}: {entry.value}");
```

Pending requests are not on it. It is for stats kept per player; a stat kept per [entity](entities.md) has none (400 `entity_leaderboard`).

## From your game server

Your server does everything a player can, for any player, with the secret key. `server.Friends(playerId)` has the same calls. It is held to the project's `mode`, never to its `player` setting, so a server-authoritative game sets `player` to `read` or `none` and makes the changes on the server.

```csharp
IPlayerFriendsClient friendsOfAlice = server.Friends(aliceId);
await friendsOfAlice.RequestAsync(bobId);
await server.Friends(bobId).AcceptAsync(aliceId);
```

Your server's calls count against the server's budget, not the player's.

## Deleting accounts

- **Deleting an account removes every row naming it, on both sides.** A new account under the same id starts with no friends. The player's export lists their own side (`friends`).
- **A block outlives the blocked player's account.** Otherwise someone could lift every block on them by deleting their account and signing in again with the same Steam account or device. When an account is deleted, each block of it becomes a **kept block** of the blocker's: the blocker, a keyed hash of the deleted id and when the block began, never the id itself. When someone signs in under that id again and asks, accepts, follows or blocks the blocker, it becomes an ordinary block again, and their change never reaches the blocker.
- A kept block counts toward the blocker's 500 blocks, is counted in their export (`keptBlocks`), and is deleted with their own account. `UnblockAsync` with the id lifts it too.

## Not available yet

- No push when a request arrives: poll the list.
- No search by name and no "friends of friends".
- Groups and clans.

## Errors

| Status | `code` | Means |
| --- | --- | --- |
| 400 | `cannot_friend_self` | asking, accepting, following or blocking yourself |
| 403 | `friends_mode` | the project's friends are the other kind (`mode`) |
| 403 | `server_only` | the project's `friends.player` keeps this change to your server |
| 403 | `friend_limit`, `following_limit`, `blocked_limit` | the player has the most friends plus requests sent, follows, or blocks (`limit`) |
| 404 | `not_found` | `AcceptAsync` with no request from that player |
| 409 | `blocked` | you blocked this player: unblock first. Never said to the one blocked |
| 409 | `request_waiting` | following a player who asked you: accept or decline first |
| 429 | `rate_limited` | over the friend-change budget (`retry_after_seconds`) |

The full list is on [Limits & errors](limits-and-errors.md).
