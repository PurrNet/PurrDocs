---
description: Let players follow each other without a request, or let only your server change friends.
---

# Follow a player

A friendship needs both players to agree. A follow doesn't: a player follows a streamer or a rival, and the other one has nothing to do. Follows are off until you turn them on.

## Turn follows on

On the dashboard, open **Players → Friends & characters**, press **Customize** under **Friends** and set **Mode**:

| Mode | |
| --- | --- |
| `mutual` | Requests that the other player accepts. The default |
| `follow` | Only follows |
| `both` | Requests and follows |

A call that your mode doesn't have fails with `friends_mode`.

## Follow and unfollow

```csharp
await PurrServices.friends.FollowAsync(playerId);
await PurrServices.friends.UnfollowAsync(playerId);

var following = await PurrServices.friends.GetFollowingAsync();
foreach (var player in following.data.friends)
    Debug.Log(player.playerId);
```

A player can follow 500 others. The people they follow are on their [friends leaderboard](../friends.md#friends-leaderboard) too.

## Show the followers

```csharp
var page = await PurrServices.friends.GetFollowersAsync();
foreach (var follower in page.data.followers)
    Debug.Log(follower.displayName ?? "Player");
```

A player can have any number of followers. For the next page, pass `after: page.data.next`. It is null on the last page.

`RemoveFollowerAsync` removes one, who can follow again. To stop that, block them.

## With both follows and requests

* **Two friends don't follow each other.** Following a friend changes nothing.
* **If you follow someone and send a request,** the request takes the place of the follow. If it is declined or taken back, the follow is there again.
* **If someone sent you a request,** following them fails with `request_waiting`. Answer the request first.

## Change friends only from your server

On the same page, **Player access** sets what the game can do:

| Player access | |
| --- | --- |
| `write` | Everything. The default |
| `read` | Show the lists. Only your [game server](../game-servers.md) can change them |
| `none` | Nothing. Only your server can see or change friends |

Your server has the same calls, for any player:

```csharp
await server.Friends(playerId).RequestAsync(otherPlayerId);
await server.Friends(otherPlayerId).AcceptAsync(playerId);
```

In the [access policy](../access-policy/details.md), these settings are:

```json
"friends": { "mode": "both", "player": "write" }
```

A change takes up to 10 seconds to reach every player.

## Next

* [Friends](../friends.md): codes, requests and the friends list.
* [More about friends](details.md): all calls, privacy and deleted accounts.
