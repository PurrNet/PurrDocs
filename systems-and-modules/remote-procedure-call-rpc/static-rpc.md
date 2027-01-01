---
description: Send an RPC from any class, without a networked object. Good for chat, menus and other things that belong to no object.
---

# Static RPC

A static RPC needs no networked object. Use one for things that belong to the whole game, such as a chat, a lobby menu or an announcement.

{% embed url="https://youtu.be/UbcrjcE_DNo?si=QsgiW3M5Na--U9di&t=22" %}

## Write a static RPC

It can be in any class, also one that knows nothing about the network:

```csharp
public static class Chat
{
    [ServerRpc]
    public static void Say(string text, RPCInfo info = default)
    {
        if (text.Length == 0 || text.Length > 200) return;
        Show(info.sender, text);
    }

    [ObserversRpc]
    private static void Show(PlayerID sender, string text)
    {
        Debug.Log($"{sender}: {text}");
    }
}
```

Call it like any static method: `Chat.Say("Hello")`.

## Good to know

* **Every player can call a static `ServerRpc`.** There is no object, so there is no owner to check. Look at `info.sender` before you act on it.
* **A static `ObserversRpc` reaches every player**, as there is no object that they have to see.
* **[Generic](generic-rpc.md) and [awaitable](awaitable-rpc.md) RPCs** can be static too.

## Next

* [Remote Procedure Calls](README.md): the three kinds of RPCs and their options.
* [Broadcasts](../broadcast.md): send a struct to whoever listens for it.
