---
description: Send a value only to the player who owns the object, such as their inventory or their hand of cards.
---

# Owner Only

With `ownerOnly`, a sync type sends its data only to the [owner](../network-identity/ownership.md) of the object. Use it for what the others shouldn't know: a hand of cards, an inventory, a quest log. The other players still see the object, but the data never reaches their machine, so a changed client can't read it either.

## Keep a value private

Every sync type except `ValidatedSyncVar` and `SyncInput` takes `ownerOnly`. You can mix private and public ones on the same object:

```csharp
private SyncVar<int> health = new(100);
private SyncVar<int> gold = new(0, ownerOnly: true);
private SyncList<string> cards = new(ownerOnly: true);
```

Add `ownerAuth: true` if the owner should also set the value. Then only the server gets it:

```csharp
private SyncVar<string> note = new("", ownerAuth: true, ownerOnly: true);
```

## Make your own module private

Override `ownerOnly` in a [network module](README.md):

```csharp
public class InventoryModule : NetworkModule
{
    public override bool ownerOnly => true;
}
```

## When the owner changes

The new owner gets the current value. The old owner gets no more updates, but keeps the last value they saw. If they shouldn't have it any longer, clear it on the server before you give the object away:

```csharp
private void GiveTo(PlayerID newOwner)
{
    cards.Clear();
    GiveOwnership(newOwner);
}
```

## Good to know

* **Without an owner, nobody gets it.** The server keeps the value and sends it to the next owner.
* **A host sees every value**, as it is also the server.
* **Don't change `ownerOnly` while the game runs.** Decide it when you create the module.

## Next

* [Network Visibility](../network-manager/network-visibility/README.md): hide a whole object from some players.
* [Ownership](../network-identity/ownership.md): give an object to a player.
