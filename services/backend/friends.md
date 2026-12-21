---
icon: user-group
---

# Friends

A player's friends, the players they follow, and the players they blocked. Friends are two-way by default, like Steam: one player asks, the other accepts, and either can end it for both. A project can switch to one-way follows instead, or allow both.

```csharp
var friends = PurrServices.friends;

await friends.RequestAsync("steam:76561198000000001");   // ask

var list = await friends.GetFriendsAsync();
foreach (var f in list.data.friends)
    Debug.Log($"{f.displayName ?? f.playerId}: {f.state}");

await friends.AcceptAsync("steam:76561198000000002");     // they asked me
await friends.RemoveAsync("steam:76561198000000001");     // unfriend, cancel or decline
await friends.BlockAsync("steam:76561198000000003");
```

Other players are named by their **player id**: the id sign-in gives every player (`steam:76561198000000000`, `system-uuid:...`), always within your own project and [scope](README.md#scopes).

### Where a player id comes from

| Whose | Where your game gets it |
| --- | --- |
| The signed-in player's own | `PurrServices.auth.playerId`, after sign-in |
| A player who gave you their code | `FindByCodeAsync(code)` answers their `playerId`: see [friend codes](#friend-codes). This is how players find each other |
| A player already on a list | every entry of `GetFriendsAsync()`, `GetFollowingAsync()`, `GetFollowersAsync()` and `GetBlockedAsync()` has `playerId`: accepting a request or removing a friend uses the id from the list |
| A player on a leaderboard | each leaderboard entry has `playerId` (see [Stats & leaderboards](stats-and-leaderboards.md#reading-a-leaderboard)): "add this player" from a scoreboard |
| A player your game server knows | the id a [server ticket](game-servers.md#knowing-who-connected-server-tickets) proved, for a server that makes friends for players (say, after a match) |

There is no way to list players, and none to search them by name unless you turn it on: see [why](#friend-codes). A game with [unique player names](sign-in/README.md#unique-player-names-standalone-backend) on a standalone backend can let players find each other by exact name (`players.findByName` in the access policy, then `PurrServices.players.FindByNameAsync(name)`).

| | |
| --- | --- |
| Friends plus requests sent | **200** per player |
| Requests waiting for one player | **100** |
| Players followed | **500** |
| Blocks | **500**, kept blocks included |
| Followers | no limit |
| Friend changes | **30 per minute** per player, and at most **5 requests per hour** to the same player |
| Friend code lookups | **20 per minute** per player |

## Friend codes

Every player has a friend code, like `7K3QM-X9PDA`. A player gives theirs to whoever they want to be found by: in a chat, on stream, on a card. Whoever has it looks it up and gets the player's id for the calls below.

```csharp
var friends = PurrServices.friends;

// Show the player their own code. It is made the first time it is asked for.
var mine = await friends.GetCodeAsync();
codeLabel.text = mine.data.code;

// Another player types it in.
var holder = await friends.FindByCodeAsync(typedCode);
if (holder.success) await friends.RequestAsync(holder.data.playerId);
else if (holder.errorCode == PlayerDataErrors.NotFound) ShowError("Nobody has that code.");
```

- **Typed the forgiving way.** Any case, with or without the dash, `O` read as `0`, `I` and `L` as `1`. `FriendCodes.TryRead(text, out _)` says whether text can be a code; `FindByCodeAsync` throws an `ArgumentException` for text that cannot, before anything is sent.
- **The exact code only.** No search, no prefix, no list. A code nobody has is `not_found`. The answer has the holder's `playerId` and `displayName`: they handed out their code, so they made themselves known.
- **`ResetCodeAsync()`** gives the player a new code. The old one finds nobody from then on, so a code that got around too far can be retired.
- **Codes cannot be guessed.** A code is 50 random bits, and a player may look up 20 a minute.
- The code follows the project's `friends.player` setting: with `none`, only your server reads, resets and looks up codes (`server.Friends(playerId).GetCodeAsync()`, and `FindByCodeAsync` for any code).
- It is in the player's export (`friendCode`) and deleted with their account. The same id signing in again gets a new code.

{% hint style="info" %}
**Why not search by name, like PlayFab or brainCloud?** Finding a player by exact name or email tells anyone who asks whether that name or email has an account. A code tells nothing to anyone it was not given to. An invite link is a code in a URL: build one on `GetCodeAsync()` if your game wants links.
{% endhint %}

## Modes

Friends are two-way by default. To change that, or to keep friends to your server, set the `friends` section of your project's [access policy](access-policy.md):

```json
"friends": { "mode": "both", "player": "write" }
```

- **On the dashboard:** your project → **Backend** → **Player access policy**. Enter the scope and **Open**, set **Friends** → **Mode** and **Player access**, then **Save**. See [Your own policy](access-policy.md#your-own-policy).
- **From your own tooling**, with the admin key (in Unity, an editor script):

```csharp
var admin = BackendAdminClient.FromEnvironment(scope: "production");
var policy = (await admin.GetPolicyAsync()).data.policy;
policy.friends = new PlayerFriendsSettings { mode = FriendsMode.Both, player = PlayerAccess.Write };
await admin.SetPolicyAsync(policy);
```

A change reaches every server within 10 seconds.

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

**One-way follows are off by default.** A project starts two-way (`mode: "mutual"`), where `FollowAsync` fails with 403 `friends_mode`. Turn follows on by setting the [mode](#modes) to `follow` (one-way only, like PlayFab or RuneScape: no requests) or `both` (requests and follows side by side).

```json
"friends": { "mode": "follow", "player": "write" }
```

Following is one row, on the follower's side, so a well-known player may have any number of followers. Unfollowing ends only your own follow.

- A friend is never also a follow: following a friend answers `friends`.
- Following someone who already asked you is 409 `request_waiting`: answer the request first.
- A request takes the place of a follow without losing it (`followingSince`): taken back or declined, the follow comes back; accepted, the two are friends.

## Friends leaderboard

The player ranked among their friends and the players they follow, in the full board's order:

```csharp
var board = await PurrServices.stats.GetLeaderboardOfFriendsAsync("highscore");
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
- No search by name and no "friends of friends": players find each other by [friend code](#friend-codes).
- Groups and clans.

## Errors

| Status | `code` | Means |
| --- | --- | --- |
| 400 | `cannot_friend_self` | asking, accepting, following or blocking yourself |
| 400 | `invalid_friend_code` | a friend code that is not 10 letters and digits once dashes and spaces are dropped |
| 404 | `not_found` | `FindByCodeAsync` with a code nobody has |
| 403 | `friends_mode` | the project's friends are the other kind (`mode`) |
| 403 | `server_only` | the project's `friends.player` keeps this change to your server |
| 403 | `friend_limit`, `following_limit`, `blocked_limit` | the player has the most friends plus requests sent, follows, or blocks (`limit`) |
| 404 | `not_found` | `AcceptAsync` with no request from that player |
| 409 | `blocked` | you blocked this player: unblock first. Never said to the one blocked |
| 409 | `request_waiting` | following a player who asked you: accept or decline first |
| 429 | `rate_limited` | over the friend-change budget (`retry_after_seconds`) |

The full list is on [Limits & errors](limits-and-errors.md).
