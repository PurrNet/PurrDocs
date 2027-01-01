---
description: Build your PurrNet Lion game as a dedicated server, upload it to Edgegap from Unity and connect to it.
---

# Edgegap

[Edgegap](https://edgegap.com) runs your dedicated server close to your players. Its own Unity plugin builds and uploads the server, and you set up Lion as for any other [dedicated server](README.md).

{% embed url="https://youtu.be/Df6y4bV7V3k" %}

## What you need

* [An Edgegap account](https://app.edgegap.com/auth/register) and [your token](https://app.edgegap.com/user-settings?tab=tokens).
* [Docker](https://www.docker.com/products/docker-desktop/), running while you upload.
* **Linux Dedicated Server Build Support**, from Unity Hub under **Installs > Add Modules**.
* Edgegap's Unity plugin: install it from **Tools > PurrNet > PurrNet Packages**, or follow [Edgegap's guide](https://docs.edgegap.com/learn/unity-games/getting-started-with-servers).

## Set up Lion

1. On the Network Manager, keep **Server Build** in **Start Server Flags**, so the server starts with the build.
2. Pick a port on your transport, for example `7777` on the [UDP transport](../systems-and-modules/transports/udp-transport.md).
3. Enter the same port in your Edgegap app version. The protocol is `UDP` for the UDP transport, and `WS` or `WSS` for the [Web Transport](../systems-and-modules/transports/web-transport.md).

## Upload and start the server

1. Open **Tools > Edgegap Server Hosting**.

<div align="left"><figure><img src="../.gitbook/assets/image (2) (1).png" alt="The Tools menu in Unity with Edgegap Server Hosting"><figcaption></figcaption></figure></div>

2. Fill in your token.

<figure><img src="../.gitbook/assets/image (7) (2).png" alt="The token field in Edgegap's window"><figcaption></figcaption></figure>

3. Press **Build Server**. This builds the scenes in your scene list for Linux.

<figure><img src="../.gitbook/assets/image (47).png" alt="The Build Server button"><figcaption></figcaption></figure>

4. Press **Containerize with Docker**, which packs the build so Edgegap can run it.

<figure><img src="../.gitbook/assets/image (48).png" alt="The Containerize with Docker button"><figcaption></figcaption></figure>

5. Skip step 4 of the window, which tests the server on your own computer. In step 5, choose your application, type any image name and press **Upload image and Create app version**.

<figure><img src="../.gitbook/assets/image (49).png" alt="Step 5 of the window with the upload button"><figcaption></figcaption></figure>

6. In step 6, choose the newest version, which is named after the date you built it, and press **Deploy to cloud**.

<figure><img src="../.gitbook/assets/image (9).png" alt="Step 6 of the window with the Deploy to cloud button"><figcaption></figcaption></figure>

## Connect to it

Edgegap's dashboard shows the address of the running server:

<figure><img src="../.gitbook/assets/image (10).png" alt="Host and external port of a running server"><figcaption></figcaption></figure>

Edgegap gives every server a random **External** port, so players don't use the port you picked. For a quick test, enter **Host** and the **External** port on your transport in the Inspector. In your game, set them before you connect:

```csharp
udpTransport.address = host;
udpTransport.serverPort = externalPort;
networkManager.StartClient();
```

## Starting servers from lobbies and matchmaking

PurrNet can start an Edgegap server for each lobby or match and send players its address, so you don't need your own backend. See [Edgegap servers for lobbies and matches](edgegap/lobbies-and-matches.md).

If you use another matchmaker, start servers with [Edgegap's API](https://docs.edgegap.com/) or their [matchmaking service](https://docs.edgegap.com/learn/matchmaking/getting-started).

## Good to know

* **The free plan ends every server after 60 minutes.**
* **A server can read its own address and port.** Edgegap passes them in the environment variables `ARBITRIUM_PUBLIC_IP` and `ARBITRIUM_PORTS_MAPPING`.
