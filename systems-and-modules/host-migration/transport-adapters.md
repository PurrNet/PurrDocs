---
description: What host migration needs from Purr Transport, UDP, Steam and other transports in PurrNet Lion.
icon: route
---

# Transports

After a migration, every player has to find the new host. With these transports that works without any setup, and you leave **Transport Adapter** on the orchestrator empty:

| Transport | How players find the new host |
| --- | --- |
| [Purr Transport](../transports/purr-transport.md) | The new host takes over the same room on the relay |
| [UDP Transport](../transports/udp-transport.md) | By the IP address of the new host and your server port |
| [Steam Transport](../transports/steam-transport.md) (peer-to-peer) | By the Steam ID of the new host |
| Any other | You [tell them where it is](#other-transports) |

## Purr Transport

This is the safest choice. The relay knows who the host is, so there is never more than one.

When the host is lost, the relay may need some seconds to notice it. The new host keeps asking for the room for about 15 seconds.

If you run your own relay, keep it up to date. On an old one, the host can't [hand over](graceful-handoff.md), but a lost host is still replaced.

## UDP and Steam

* **The new host must be reachable.** With UDP, the others connect to its IP address, so its server port has to be open. On a local network it is. Behind a home router it usually isn't.
* **Players can see each other's IP addresses** with UDP, as every player gets the list.
* **A short loss of connection.** If a player's own internet stops for a few seconds, it looks to them as if the host left. They can end up hosting an empty game.

## Other transports

If you know the address of each possible host, for example from your lobby, set it on your transport in the `beforeTransfer` [event](events-and-state.md). It runs on each player right before they reconnect:

```csharp
_orchestrator.beforeTransfer += plan =>
{
    _transport.address = _lobby.GetAddress(plan.promotedPlayer);
};
```

If the addresses are only known while the host is there, use the **Direct Endpoint Transport Adapter**. The host then shares them with every player in advance:

1. Create one with **Assets > Create > PurrNet > Host Migration > Direct Endpoint Transport Adapter**, and drag it into **Transport Adapter**.
2. Create an **Endpoint Table Provider** from the same menu, and drag it into the adapter. It lists an address and a port for each player ID.
3. In `beforeTransfer`, set `plan.endpoint.address` and `plan.endpoint.port` on your transport. The adapter doesn't do that for you.

To look up the addresses in code instead of a table, derive from `HostMigrationEndpointProvider` and override `TryGetEndpoint`.

## Next

* [Write a transport adapter](transport-adapters/custom-adapters.md): when the new host has to claim a room or open a port first.
* [Events and state](events-and-state.md): what else you can react to.
