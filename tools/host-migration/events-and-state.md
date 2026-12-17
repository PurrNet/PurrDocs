---
icon: list-check
---

# Events & state

## Events

The `HostMigrationOrchestrator` raises events for every step of a migration:

| Event | When |
| --- | --- |
| `planSelected` | The new host has been decided and the transport is prepared. |
| `beforePromote` | Right before this player becomes the new host. |
| `beforeTransfer` | Right before this player reconnects to the new host. |
| `migrationCompleted` | The migration succeeded. On the new host this is once the server is up, on other players once they're connected again. On a host that [handed off](graceful-handoff.md), it's once it has fully stopped. |
| `migrationHostReady` | On the new host, once it's fully back as host: `isHost` is true and the local player has its `PlayerID` again. |
| `migrationFailed` | The migration didn't work out. Gives you the reason as a `string`. |
| `migrationAborted` | A [graceful handoff](graceful-handoff.md) was cancelled by the host before it went through. |
| `migrationPlayerReady` | On the new host, a player from the old session reconnected. |
| `migrationPlayerDeparted` | On the new host, a player from the old session is no longer waited for. |
| `migrationRosterCompleted` | On the new host, every player from the old session came back or left. |

{% hint style="warning" %}
With **Migrate As Host** enabled, the new host's server starts first and its client logs in right after. `migrationCompleted` fires in between, so anything that needs `isHost` or `localPlayer`, like host-only UI, should wait for `migrationHostReady` instead.
{% endhint %}

Most events give you the `HostMigrationPlan`, which tells you what's happening:

* `shouldPromote` / `shouldTransfer`: whether this player becomes the host or moves to the new one
* `promotedPlayer`: the player that becomes the new host
* `localPlayer`: this player
* `expectedPlayers`: the players the migration expects to come along
* `endpoint` and `target`: where the new host can be reached, if the adapter provides it
* `reason`: why this plan was picked

## State

You can check the current state on the orchestrator at any time:

* `isMigrating`: a migration is running right now
* `isOutgoingHostHandoff`: this host is handing the session over
* `currentHostPlayer`: the player that is currently the host
* `currentHostTerm`: goes up by one with every migration
* `currentSessionId`: an ID for the current session, shared by everyone in it
* `lastPlan`: the last plan that was made

## Returning players

After a migration, the new host remembers which players from the old session haven't reconnected yet. They get **Migration Timeout Seconds** to come back before they count as gone.

```csharp
// Who are we still waiting for?
if (_orchestrator.isHostMigrationRosterPending)
{
    foreach (var player in _orchestrator.pendingHostMigrationPlayers)
        Debug.Log($"Waiting for {player}");
}
```

If you already know a player won't come back, for example because your lobby says they left, you can stop waiting for them:

```csharp
_orchestrator.ConfirmHostMigrationPlayerDeparture(player);
```

A new [graceful handoff](graceful-handoff.md) can't start while the new host is still waiting for players.

{% hint style="info" %}
Players only keep their `PlayerID` when **Share Player Cookies With Peers** is enabled and your cookie scope isn't `LiveWithConnection`. See [Getting started](getting-started.md#3-network-rules). Bots don't reconnect, so the new host doesn't wait for them.
{% endhint %}

## State continuity

The new host can only keep what its own client had. When it takes over, PurrNet turns its current world into the authoritative one, and the other players reconnect and receive it as if they were joining.

That means anything the new host never received is lost, like:

* Private scenes they weren't in
* Owner-only objects of other players
* Objects that were hidden from them by [visibility](../../systems-and-modules/network-manager/network-visibility/)
* State from other packages that was only kept on the server

If your game needs these to survive, either only let players that have everything become host (using a [custom strategy](#custom-strategy)), or save your own checkpoint that the new host can load.

[PurrDiction](../../client-side-prediction/) supports host migration: the new host continues from its current predicted world, and the other players get a full frame when they reconnect.

## Custom strategy

By default, the connected client with the lowest player ID becomes the new host. To pick differently, inherit from `HostMigrationStrategy` and assign an asset of it to the **Strategy** field:

```csharp
using PurrNet;
using PurrNet.HostMigration;
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Highest Player ID Strategy")]
public class HighestPlayerIdStrategy : HostMigrationStrategy
{
    public override bool TrySelectPromotedPlayer(HostMigrationContext context, out PlayerID promotedPlayer)
    {
        promotedPlayer = default;
        bool found = false;

        foreach (var player in context.players)
        {
            if (player.isServer || player.isBot)
                continue;

            if (!found || player.id.value > promotedPlayer.id.value)
            {
                promotedPlayer = player;
                found = true;
            }
        }

        return found;
    }
}
```

Every client runs the strategy on its own, so make sure it gives the **same answer on every client**. Only base it on information every client has, like the player list in `context.players`. Don't use random values or anything local.

The default strategy is also available as an asset from **Assets → Create → PurrNet → Host Migration → Lowest Player ID Strategy**, and from code as `HostMigrationStrategy.TrySelectLowestClientPlayer(context, out player)`.

## When migration happens

A client starts a migration automatically when it loses the connection to the host, as long as:

* It was connected and had a local player
* It knew who the host was
* The disconnect wasn't requested locally (when **Ignore Client Requested Disconnects** is on)

It then waits **Migration Delay Seconds** and starts. You can also start one yourself with `BeginMigration()` if you turn off **Migrate Automatically On Disconnect**.

While the new host is being set up, the client keeps its world alive, so your spawned objects don't get destroyed and respawned. If the migration fails, the world is cleaned up and `migrationFailed` is raised.

A migration can fail when:

* The client disconnected before it received the player list or knew who the host was
* There's nobody that can become the new host
* The transport adapter can't prepare a route
* PurrNet can't promote or reconnect within **Migration Timeout Seconds**

After a graceful handoff has been committed, clients keep trying past the timeout, since the old host is gone either way.
