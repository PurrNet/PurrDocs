---
description: The Web Transport connects PurrNet Lion players over WebSockets, so WebGL builds can join your dedicated server.
---

# Web Transport

The Web Transport connects players over WebSockets. Use it when players in a browser join your own server, because browsers can't use UDP. If a player hosts, use [Purr Transport](purr-transport.md) instead: a browser can't be a server here.

To let desktop and browser players into the same game, run it next to the UDP Transport with a [Composite Transport](composite-transport.md).

## Connect to a server

Add the component to your Network Manager's object and drag it to **Transport**. Set the address before you start the client:

```csharp
webTransport.address = "play.example.com";
networkManager.StartClient();
```

{% hint style="warning" %}
A page that is served over `https` can only connect to a server with SSL. Most game sites, such as itch.io, use `https`, so turn on **Enable SSL** before you publish there.
{% endhint %}

## Settings

| Setting | What it does |
| --- | --- |
| **Server Port** | The port the server listens on and clients connect to. Default: 5001. |
| **Max Connections** | How many clients can connect. Default: 100. |
| **Force Ipv4** | The server accepts only IPv4 connections. |
| **Address** | The server's address, for clients. Default: this machine. |
| **Query** | Added to the address after a `?`, such as `name=John`. |
| **Path** | Added to the address, such as `/game`. |
| **Timeout In Seconds** | How long a silent connection stays open. Default: 5. |
| **Enable SSL** | Connects with `wss` instead of `ws`. |
| **Cert Path**, **Cert Password** | The server's certificate file and its password. |
| **Ssl Protocols** | The SSL versions the server accepts. |

<figure><img src="../../.gitbook/assets/WebTransportComponent.png" alt="The Web Transport component"><figcaption></figcaption></figure>

## Next

* [Composite Transport](composite-transport.md): browser and desktop players on one server
* [Purr Transport](purr-transport.md): browser games that a player hosts
