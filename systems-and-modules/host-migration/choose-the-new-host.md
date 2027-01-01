---
description: Decide which player becomes the new host in a PurrNet Lion game, and who never should.
icon: crown
---

# Choose the new host

When the host is lost, the player with the lowest player ID takes over. That is usually whoever joined first. Write a strategy to choose differently.

## Write a strategy

Derive from `HostMigrationStrategy`. This one picks the player who joined last:

```csharp
using PurrNet;
using PurrNet.HostMigration;
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Newest Player Strategy")]
public class NewestPlayerStrategy : HostMigrationStrategy
{
    public override bool TrySelectPromotedPlayer(
        HostMigrationContext context, out PlayerID promotedPlayer)
    {
        promotedPlayer = default;
        var found = false;

        foreach (var player in context.players)
        {
            if (player.isServer || player.isBot)
                continue;

            if (found && player.id.value < promotedPlayer.id.value)
                continue;

            promotedPlayer = player;
            found = true;
        }

        return found;
    }
}
```

Create the asset from **Assets > Create**, and drag it into **Strategy** on the orchestrator.

{% hint style="warning" %}
Each player runs the strategy on their own machine, and all of them have to pick the same player. Only use what everyone knows, such as `context.players`. Don't use random numbers, or the ping this machine measures.
{% endhint %}

If you have no better answer, use the default one: `HostMigrationStrategy.TrySelectLowestClientPlayer(context, out promotedPlayer)`.

## Players who should never host

This is new in version 1.1, which is in preview.

Turn off **Allow Hosting** on the orchestrator of a player who shouldn't host, or do it from code, for example on phones:

```csharp
_orchestrator.allowHosting = !Application.isMobilePlatform;
```

The others are told, and won't pick that player. In your own strategy, skip players for whom `context.CanHost(player)` is `false`.

Players in a browser can only host with [Purr Transport](../transports/purr-transport.md). With any other transport, they are never picked.

## Next

* [Hand over the host](graceful-handoff.md): pick the new host yourself while the old one is still there.
* [What stays and what is lost](README.md#what-stays-and-what-is-lost): why it matters who takes over.
