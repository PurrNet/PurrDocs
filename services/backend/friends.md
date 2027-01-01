---
icon: user-group
description: Let players add each other with a friend code, accept requests, block somebody and compare scores with friends.
---

# Friends

Players can add each other as friends, like on Steam: one asks and the other accepts. You can then show a friends list, a leaderboard of friends, or let only friends [trade](inventory/trading.md).

## Add a friend by code

Every player has a friend code, such as `7K3QM-X9PDA`. Show it in your game, so that they can give it to a friend:

```csharp
var mine = await PurrServices.friends.GetCodeAsync();
if (mine.success)
    Debug.Log($"Your code: {mine.data.code}");
```

The friend types it in, and the game sends a request:

```csharp
if (!FriendCodes.TryRead(typedCode, out _))
{
    Debug.Log("That isn't a friend code");
    return;
}

var found = await PurrServices.friends.FindByCodeAsync(typedCode);
if (found.success)
    await PurrServices.friends.RequestAsync(found.data.playerId);
else if (found.errorCode == PlayerDataErrors.NotFound)
    Debug.Log("Nobody has that code");
```

Upper and lower case, spaces and the dash don't matter.

## Show friends and requests

One call gives you both. `state` tells them apart:

```csharp
var list = await PurrServices.friends.GetFriendsAsync();
if (!list.success) return;

foreach (var friend in list.data.friends)
{
    if (friend.state == FriendState.Friends)
        Debug.Log($"{friend.displayName ?? "Player"} is a friend");
    else if (friend.state == FriendState.Incoming)
        Debug.Log($"{friend.displayName ?? "Player"} sent a request");
}
```

A request the player sent has the state `FriendState.Outgoing`, and no name until it is accepted.

The game isn't told when a request arrives. Get the list again from time to time, for example while the friends menu is open.

## Accept, remove or block

```csharp
await PurrServices.friends.AcceptAsync(playerId);
await PurrServices.friends.RemoveAsync(playerId);
await PurrServices.friends.BlockAsync(playerId);
```

`RemoveAsync` ends a friendship for both players. It also declines a request, or takes back one the player sent.

A blocked player can't send requests to the one who blocked them, and isn't told about it. `UnblockAsync` lifts the block, and `GetBlockedAsync` has the list.

## Friends leaderboard

```csharp
var board = await PurrServices.stats
    .GetLeaderboardOfFriendsAsync("highscore");

foreach (var entry in board.data.entries)
    Debug.Log($"#{entry.rank} {entry.displayName ?? "Player"}: {entry.value}");
```

It ranks the player among their friends, for any [stat](stats-and-leaderboards.md) kept for each player.

## Good to know

* **A player can have 200 friends,** and requests they sent count too. Up to 100 requests can wait for one player.
* **Each player can make 30 changes a minute,** and send 5 requests an hour to the same player.
* **Players can't be found by name.** See [other ways to find a player](friends/details.md#find-a-player).
* **Show names as plain text.** Players choose them, so turn off rich text on the label.

## Next

* [Follow a player](friends/follows.md): follows that need no answer, and changing friends only from your server.
* [More about friends](friends/details.md): all calls, new codes, privacy and deleted accounts.
* [Lobbies](lobbies.md): bring friends into one game.
