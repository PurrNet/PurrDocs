---
icon: server
description: Let your dedicated server check who connects, and change any player's data, coins, stats or items with the secret key.
---

# Game servers

Your dedicated server can read and change the data of every player in your project. Use it for what players must not change themselves, such as coins, ranks and rewards.

It signs in with your project's secret key, so the [access policy](access-policy.md) doesn't limit it.

## Connect with the secret key

Copy the secret key (`sk_…`) from the dashboard and give it to the server when it starts, for example as an environment variable:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

await server.Data(playerId).SetAsync("server.rank", "gold");
await server.Stats(playerId).AddAsync("wins", 1);
```

`Data`, `Files`, `Stats`, `Friends`, `Entities` and `Inventory` work like the ones on `PurrServices`, for the player you name.

{% hint style="danger" %}
The secret key belongs only on your server. Never put it in a scene, an asset or a script. If it was ever in a build or in version control, revoke it on the dashboard.
{% endhint %}

## Check who connected

A modified game can claim to be any player. Before your server acts for someone, let the game prove who is playing with a one-time ticket.

The player's game asks for a ticket and sends it to your server over your own connection:

```csharp
var ticket = await PurrServices.account.GetServerTicketAsync();
if (ticket.success)
    SendToServer(PurrServices.playerId, ticket.data.ticket);
```

The server checks it:

```csharp
var check = await server.VerifyTicketAsync(claimedPlayerId, ticket);
if (check.success && check.data.valid)
    Accept(check.data.playerId);
else
    Kick();
```

A ticket works once and for 2 minutes. In a match from [matchmaking](matchmaking/your-own-servers.md#check-who-connected), check the player's `connectionToken` instead.

## Give coins without losing any

Two rewards can arrive at the same moment. Pass the version you read, and try again when something else saved in between:

```csharp
public async Task<bool> GiveCoins(string playerId, int amount)
{
    var data = server.Data(playerId);

    for (int attempt = 0; attempt < 5; attempt++)
    {
        var read = await data.GetAsync<int>("server.coins");
        if (!read.success && read.errorCode != PlayerDataErrors.NotFound)
            return false;

        int coins = read.success ? read.data.value : 0;
        int version = read.success ? read.data.version : 0;

        var saved = await data.SetAsync(
            "server.coins", coins + amount, ifVersion: version);
        if (saved.success) return true;
        if (saved.errorCode != PlayerDataErrors.VersionConflict) return false;
    }
    return false;
}
```

The game can read a key that starts with `server.`, but can't change it. For currencies and items you want to sell or trade, use the [inventory](inventory.md), which adds them up for you.

## Good to know

* **Call these from Unity's main thread.**
* **A server has 1,200 requests a minute** per project and scope. They don't count toward the players' own requests.
* **You can write to a player who has never signed in,** as long as you know their id.
* **Never send a player's session to your server.** It opens their whole account. The ticket only says who they are.

## Next

* [Ban a player](game-servers/bans.md): for a week or for good.
* [More about game servers](game-servers/details.md): shared data, cloud code, exports and the HTTP routes.
* [Game Hosts](game-hosts.md): let PurrNet start a server for each game.
