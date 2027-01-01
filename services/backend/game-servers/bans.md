---
description: Ban a player from your game's backend for a while or for good, check a ban and lift it.
---

# Ban a player

Your [game server](../game-servers.md) can ban a player for some time or for good:

```csharp
// For a week
await server.BanAsync(playerId, DateTime.UtcNow.AddDays(7));

// For good
await server.BanAsync(playerId, null);

var ban = await server.GetBanAsync(playerId);
if (ban.success && ban.data.banned)
    Debug.Log($"Banned until {ban.data.expiresAt}");

await server.LiftBanAsync(playerId);
```

## What a banned player can't do

Every request to the backend fails with `player_banned` and `expiresAt`, which is null for a ban for good. Their [server ticket](../game-servers.md#check-who-connected) is refused in the same way, so your servers can keep them out.

They can still delete their account and export their data, which app stores and privacy laws ask for. They can also still use lobbies and the relay.

## Good to know

* **Deleting the account doesn't lift the ban.** The same Steam account, for example, is still banned when it signs in again.
* **PurrNet doesn't store a reason.** Save one yourself, such as in the player's `private.ban` value.
* **Only your secret key can ban.** A [cloud function](../cloud-code/README.md) can't.
