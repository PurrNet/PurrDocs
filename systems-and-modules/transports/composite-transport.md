---
description: Run several transports together in PurrNet Lion, so browser, Steam and desktop players can join the same game.
---

# Composite Transport

The Composite Transport combines several transports. The server accepts players on all of them, and each client uses one. Players in a browser, on Steam and on another store can then play in the same match.

## Set it up

1. Add the transports you want to the Network Manager's object, for example a [UDP Transport](udp-transport.md) and a [Web Transport](web-transport.md). Give each its own port.
2. Add a **Composite Transport**, and put the others in its list.
3. Drag the Composite Transport to **Transport** on the [Network Manager](../network-manager/README.md).

<figure><img src="../../.gitbook/assets/CompositeTransportExample.png" alt="A Composite Transport with a Web Transport and a UDP Transport in its list"><figcaption><p>A Composite Transport with two transports</p></figcaption></figure>

A client uses the **first transport in the list that works on its platform**. UDP doesn't work in a browser, so with UDP first and Web second, desktop players use UDP and browser players use WebSockets. With Web first, everyone would use Web, as it works everywhere.

## Choose the client's transport yourself

Call this before the client starts, for example when a player picks "Play on LAN":

```csharp
compositeTransport.SetClientTransport<UDPTransport>();
networkManager.StartClient();
```

## Good to know

* **The server counts as started when one transport has started.** Turn on **Ensure All Servers Start** to wait for all of them.

## Next

* [Web Transport](web-transport.md): let browser players join your server
* [Steam Transport](steam-transport.md): let players join through Steam
