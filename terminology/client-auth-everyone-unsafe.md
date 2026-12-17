# Client Auth/Everyone (Unsafe)

With **Everyone** selected for a network action, any connected client or the server can perform that action. The **Unsafe** preset in [Network Rules](../systems-and-modules/network-manager/network-rules.md) gives clients broad permissions.

Use these settings for prototypes or interactions where you trust the participants. For changes that affect other players, such as awarding points, use [Server Auth](server-auth-safe.md) and validate the request on the server. To grant control only to an object’s owner, see [Owner Auth](owner-auth.md).
