---
description: The UDP Transport connects PurrNet Lion players to an IP address and a port. Use it for dedicated servers and local networks.
---

# UDP Transport

The UDP Transport connects clients straight to the server's IP address and port. Use it for dedicated servers and for games on a local network. It works on every platform except in a browser.

## Connect to a server

Add the component to your Network Manager's object and drag it to **Transport**. On your own PC it works as it is. To join another machine, set the address before you start the client:

```csharp
udpTransport.address = "203.0.113.10";
networkManager.StartClient();
```

{% hint style="info" %}
Over the internet, the server's port has to be open for UDP. A player who hosts at home usually has to forward it in their router. With [Purr Transport](purr-transport.md), nobody has to.
{% endhint %}

## Settings

| Setting | What it does |
| --- | --- |
| **Server Port** | The port the server listens on and clients connect to. Default: 5000. |
| **Max Connections** | How many clients can connect. Default: 100. |
| **Address** | The server's IP address, for clients. Default: this machine, `127.0.0.1`. |
| **Timeout In Seconds** | How long a silent connection stays open. Default: 5. |
| **Use Native Sockets**, **Threaded Sockets** | Faster networking for the server. Leave both on. |
| **Network Simulation** | [Fakes a bad connection](simulating-latency.md) while you test. |

<figure><img src="../../.gitbook/assets/UdpTransportExample.png" alt="The UDP Transport component"><figcaption></figcaption></figure>

The transport is built on [LiteNetLib](https://github.com/RevenantX/LiteNetLib), which has an MIT license.

## Next

* [Composite Transport](composite-transport.md): add browser or Steam players to the same server
* [Game Server Hosting](../../game-server-hosting/README.md): run your dedicated server online
