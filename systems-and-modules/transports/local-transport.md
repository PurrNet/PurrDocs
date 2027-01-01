---
description: The Local Transport runs a PurrNet Lion game on one machine with no network, for single player and couch co-op.
---

# Local Transport

The Local Transport runs your multiplayer code without a network. Use it for single player or local co-op, so you don't write the same game twice.

## Set it up

1. Add the **Local Transport** component to your Network Manager's object and drag it to **Transport**.
2. Start the game as a [host](../../terminology/host.md), with `StartHost()` or with start flags for both the server and the client.

{% hint style="warning" %}
With only a client, nothing spawns: it waits for a server on the same machine. The default flags start only the client in a build, so tick **Client Build** in **Start Server Flags** too.
{% endhint %}

## Switch between single player and online

Keep both transports on the object, and choose one before you start:

```csharp
public void PlayAlone()
{
    networkManager.transport = localTransport;
    networkManager.StartHost();
}
```

<figure><img src="../../.gitbook/assets/LocalTransportComponent.png" alt="The Local Transport component"><figcaption></figcaption></figure>

## Next

* [Purr Transport](purr-transport.md): the same game, online
* [Host](../../terminology/host.md): what it means to be server and client together
