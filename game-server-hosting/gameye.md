---
description: Host your PurrNet Lion dedicated servers on Gameye with a Docker image and a web request, without a Unity plugin.
---

# Gameye

[Gameye](https://gameye.com) runs your dedicated server close to your players. You give it a Docker image of your [server build](README.md) and start a server with a web request. You add nothing to your Unity project.

## What you need

* **A Gameye API token,** from a free [Developer Trial](https://trial.gameye.com/).
* **[Docker](https://www.docker.com/products/docker-desktop/),** running while you build the image.
* **Linux Dedicated Server Build Support,** from Unity Hub under **Installs > Add Modules**.
* **A container registry:** Docker Hub or GitHub Container Registry. For another one, [ask Gameye first](https://gameye.com/docs/faqs/container-registries/).

## 1. Build the server

1. On the Network Manager, keep **Server Build** in **Start Server Flags**, so the server starts with the build.
2. Pick a port on your transport, for example `5000`. Don't change it from build to build: Gameye opens another port for players and sends their traffic to yours.
3. In **File > Build Profiles**, choose **Linux Server** and build into a folder called `Build`.

## 2. Make a Docker image

Save this as `Dockerfile` beside the `Build` folder and change `MyGameServer` to the name of your build:

```docker
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY Build/ /app/
RUN chmod +x /app/MyGameServer.x86_64

# The port of your transport
EXPOSE 5000/udp
ENTRYPOINT ["/app/MyGameServer.x86_64", "-batchmode", \
    "-nographics", "-logFile", "-"]
```

`-logFile -` lets Gameye show you Unity's log.

Build the image and upload it, with a new tag for every build:

```bash
docker build --platform linux/amd64 -t your-account/purrnet-server:1.0.0 .
docker push your-account/purrnet-server:1.0.0
```

## 3. Add it to Gameye

In Gameye's Admin Panel, [create an application](https://gameye.com/docs/admin-panel/applications/):

* **Repository URL:** your image without the tag, such as `your-account/purrnet-server`.
* **Port bindings:** the port from step 1, such as UDP `5000`.
* **Regions:** where your servers may start. Gameye copies your image there ahead of time, so a server starts quickly.

## 4. Start a server

Send this from your backend, with your application's name and a region:

```bash
curl -X POST https://api.sandbox-gameye.gameye.net/session \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "location": "eu-west-1",
    "image": "your-purrnet-server",
    "labels": { "matchId": "abc123" },
    "ttl": "1h"
  }'
```

The answer has the address for your players:

```json
{
  "id": "c5c7c507-f5de-443e-b772-af4b444cfc21",
  "host": "203.0.113.42",
  "ports": [ { "type": "udp", "container": 5000, "host": 25159 } ]
}
```

Send players `host` and the port under `ports[0].host`. They set both on their transport and call `StartClient()`.

{% hint style="warning" %}
Never put your API token in the game. Anyone can take it out of a build.
{% endhint %}

## Starting servers from lobbies and matchmaking

PurrNet can start a Gameye server for each lobby or match and send players its address, so you don't need your own backend. See [Gameye servers for lobbies and matches](gameye/lobbies-and-matches.md).

## Good to know

* **Always send a `ttl`.** It is the longest a server may run, such as `"30m"` or `"1h"`. Without it, a server that never quits keeps costing money.
* **Quit when the match is over.** When your server's process ends with code `0`, Gameye stops billing. To stop a server yourself, send `DELETE /session/{id}`.
* **Trial and enterprise accounts have different addresses.** Trial accounts use `api.sandbox-gameye.gameye.net`, also for live matches. Enterprise accounts use `api.production-gameye.gameye.net`. A token works only on its own address.
* **To see which regions can start your server now,** send `GET /available-location/your-purrnet-server`.
* **Every transport works,** including the [Web Transport](../systems-and-modules/transports/web-transport.md) for browser games.
* **Prices** start at `$0.07/vCPU/hr`, with no fee for traffic. See [Gameye's prices](https://gameye.com/pricing/).

## Next

* [Game Hosts](../services/backend/game-hosts.md): how PurrNet starts servers for your players.
* [Gameye's PurrNet guide](https://gameye.com/purrnet-integration/) and [documentation](https://gameye.com/docs/): everything else Gameye can do.
