---
description: Write a host migration adapter for your own transport or relay in PurrNet Lion.
---

# Write a transport adapter

An adapter prepares your transport before players move to a new host: it can claim a room, open a port, or wait until the new host is there. You only need one if setting an address in [`beforeTransfer`](../transport-adapters.md#other-transports) isn't enough.

Derive from `HostMigrationTransportAdapter`. It's a `ScriptableObject`, so create an asset of it and drag it into **Transport Adapter** on the orchestrator:

```csharp
using System.Collections;
using PurrNet;
using PurrNet.HostMigration;
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Room Migration Adapter")]
public class RoomMigrationAdapter : HostMigrationTransportAdapter
{
    public override bool CanHandle(HostMigrationContext context) => true;

    // Where the new host will be, seen from the new host
    public override bool TryCreatePromotionTarget(
        HostMigrationContext context, PlayerID promotedPlayer,
        out HostMigrationTarget target, out string failure)
    {
        failure = null;
        target = new HostMigrationTarget("my-rooms", null, 0,
            context.sessionId);
        return true;
    }

    // The same, seen from the players who move
    public override bool TryCreateTransferTarget(
        HostMigrationContext context, PlayerID promotedPlayer,
        out HostMigrationTarget target, out string failure)
    {
        return TryCreatePromotionTarget(context, promotedPlayer,
            out target, out failure);
    }

    // Runs on the new host before it starts its server
    public override IEnumerator PreparePromotion(HostMigrationPlan plan,
        HostMigrationContext context, HostMigrationPreparationResult result)
    {
        yield return ClaimRoom();
        result.Succeed();
    }

    private IEnumerator ClaimRoom()
    {
        // Ask your service for the room
        yield break;
    }
}
```

## What you can override

| Method | When it runs |
| --- | --- |
| `CanHandle` | To ask whether this adapter works with the current transport |
| `TryCreatePromotionTarget`, `TryCreateTransferTarget` | When the new host is chosen, to say where it will be |
| `PreparePromotion` | On the new host, before it starts its server |
| `PrepareTransfer` | On the others, before they reconnect |
| `TryGetAdvertisedTransportTarget` | While the host is fine, for addresses to share with every player |
| `PrepareHostHandoff` | On the host, before a [handoff](../graceful-handoff.md). Fail here to stop it |
| `PrepareHostHandoffAuthorization` | On the host, once everyone is ready, to give the new host a permission from your service |
| `CancelPreparation` | When a migration is cancelled, to clean up |
| `ShouldRetryAfterPreparationFailure`, `ShouldRetryAfterTransitionFailure` | After a failure, to say whether to try again |

## Good to know

* **Always finish the result.** Call `Succeed()` or `Fail(reason)` before a coroutine ends.
* **Someone else won.** If two players claimed the room and your service chose the other one, call `result.SucceedWithResolvedPromotedPlayer(winner)`. This player then moves to the winner.
* **The old host's server.** It keeps running after a handoff until the new host has taken over. If your players connect to the new host's own address, return `false` from `keepsLeavingHostServerUntilClaimed`, and it stops right away.
* **Players in a browser** can't host. If your transport sends everything through a relay, return `true` from `canHostFromBrowser`. This is new in version 1.1, which is in preview.
