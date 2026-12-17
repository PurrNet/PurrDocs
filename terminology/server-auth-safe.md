# Server Auth (Safe)

Server authority means only the server can perform a network action configured as server-only in [Network Rules](../systems-and-modules/network-manager/network-rules.md).

A client can still request an action through a [ServerRpc](../systems-and-modules/remote-procedure-call-rpc/README.md). Before changing game state, check the sender, the request and the current state on the server. For a shop purchase, look up the price on the server, check the player’s balance and grant the item only after deducting the cost.

See also [Client Auth](client-auth-everyone-unsafe.md) and [Owner Auth](owner-auth.md).
