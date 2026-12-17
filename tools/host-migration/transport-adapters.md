---
icon: route
---

# Transport adapters

When the host changes, the transport needs to know where the new host is. The new host may also need to set something up first, like claiming a relay room or opening a port. That's the job of a **transport adapter**.

For the transports below this is all done for you, so you can leave the **Transport Adapter** field on the orchestrator empty:

| Transport | Adapter |
| --- | --- |
| [Purr Transport](../../systems-and-modules/transports/purr-transport.md) | Relay rooms, created automatically |
| [UDP Transport](../../systems-and-modules/transports/udp-transport.md) | Peer routes, created automatically |
| [Steam Transport](../../systems-and-modules/transports/steam-transport.md) (peer-to-peer) | Peer routes, created automatically |
| Anything else | [Direct endpoint](#direct-endpoint) or a [custom adapter](#custom-adapters) |

If you prefer not to write an adapter, you can also point the transport at the new host yourself in the `beforePromote` and `beforeTransfer` [events](events-and-state.md#events).

## Purr Transport

When your `NetworkManager` uses the `PurrTransport`, the orchestrator creates a `PurrTransportRelayHostMigrationAdapter` for you. You can also create one yourself from **Assets → Create → PurrNet → Host Migration → PurrTransport Relay Adapter**.

**When the host is lost**, the new host claims the relay room. The relay only accepts this once it has noticed the old host is gone, so the adapter keeps retrying for about 15 seconds. If two players try to claim the room at the same time, only one wins, and the other simply transfers to the winner. The other players don't need to do anything special, they keep reconnecting until the new host is up.

**During a graceful handoff**, the leaving host asks the relay for a one-time authorization (valid for about a minute) and sends it only to the new host. The new host uses it to claim the room while the old host is still connected.

{% hint style="info" %}
Graceful handoff needs a PurrLay relay that supports host migration authorization. On an older relay the handoff is aborted and the host stays, but a lost host migration still works.
{% endhint %}

## UDP and Steam

The `UDPTransport` and the `SteamTransport` in peer-to-peer mode know how to reach every player directly: UDP uses each player's IP and your configured server port, and Steam uses their SteamID.

While the host is healthy, it shares this list of routes with every client, including players that join later. When a migration happens, the transport is pointed at the new host's route before reconnecting.

{% hint style="warning" %}
With the UDP Transport, players connect to the new host directly over its IP. This works on a local network, but over the internet the new host needs to be reachable on the server port, which is often not the case behind a home router.
{% endhint %}

## Direct endpoint

For transports where each possible host is reachable at a known address and port, you can use the **Direct Endpoint Transport Adapter**. Create the assets from:

* **Assets → Create → PurrNet → Host Migration → Direct Endpoint Transport Adapter**
* **Assets → Create → PurrNet → Host Migration → Endpoint Table Provider**

The endpoint table maps player IDs to an address and port, with an optional fallback endpoint. The adapter puts the chosen endpoint in the plan and shares it with clients while the host is healthy, so they still know it after the host is lost.

It doesn't apply the endpoint to your transport, so do that yourself in `beforeTransfer`:

```csharp
_orchestrator.beforeTransfer += plan =>
{
    var endpoint = plan.endpoint;
    myTransport.address = endpoint.address;
    myTransport.port = endpoint.port;
};
```

If you have an external matchmaker or backend that has a better ID for the match, you can override `TryGetMigrationSessionId(...)` in your endpoint provider to use it as the session ID.

## Custom adapters

For anything else, inherit from `HostMigrationTransportAdapter`. It's a `ScriptableObject`, so you create an asset of it and assign it to the orchestrator.

You have to implement:

* `CanHandle(context)`: return whether this adapter works with the current `NetworkManager` and transport.
* `TryCreatePromotionTarget(...)` and `TryCreateTransferTarget(...)`: return the `HostMigrationTarget` for the plan, so where the new host will be.

And you can override:

* `PreparePromotion(...)` and `PrepareTransfer(...)`: coroutines that run before PurrNet is called. This is where you bind a port, claim a room or wait for the new host's route. If it turns out another player won, report that with `HostMigrationPreparationResult.SucceedWithResolvedPromotedPlayer(...)`.
* `TryGetAdvertisedTransportTarget`: a route the healthy host shares with all clients.
* `PrepareHostHandoff` and `PrepareHostHandoffAuthorization`: checks before a [graceful handoff](graceful-handoff.md), and a private authorization for the new host.
* `CancelPreparation`: clean up when a migration is cancelled.
* `ShouldRetryAfterPreparationFailure` and `ShouldRetryAfterTransitionFailure`: decide whether to try again after a failure.
