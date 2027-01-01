---
description: What it means in PurrNet Lion that only the server may do something, and how players ask for it.
---

# Server Auth (Safe)

With server auth, only the server may do something, such as spawn an object or change a score. You choose this for each action in your [Network Rules](../systems-and-modules/network-manager/network-rules.md), and the **ServerStrict** preset uses it for almost everything. A cheater then can't change the game for others.

Players ask the server with a [ServerRpc](../systems-and-modules/remote-procedure-call-rpc/README.md), and the server checks the request before it changes anything:

```csharp
private SyncVar<int> _coins = new(100);

[ServerRpc]
private void BuyPotion()
{
    // The price comes from the server, never from the player
    const int price = 30;

    if (_coins.value < price)
        return;

    _coins.value -= price;
    GivePotion();
}
```

## Next

* [Owner Auth](owner-auth.md): let players change what is theirs, without asking.
* [Client Auth](client-auth-everyone-unsafe.md): let everyone change everything, for a prototype.
