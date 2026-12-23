---
description: Host your PurrNet dedicated servers on Gameye — no SDK, no plugin, no egress fees
---

# Gameye

This guide covers hosting your PurrNet dedicated servers on [Gameye](https://gameye.com), a game server orchestration platform. Gameye runs your server at the container level, so there is nothing PurrNet-specific to install — if your server builds to Linux and runs in Docker, it runs on Gameye.

{% hint style="success" %}
You'll need a free [Gameye Developer Trial](https://trial.gameye.com/) account to get an API token. It's self-serve — no sales call required.
{% endhint %}

{% hint style="info" %}
Unlike some hosts, Gameye needs **no PurrNet addon or plugin**. Your server runs as a plain Linux container and Gameye manages it externally through a REST API. Nothing goes inside your Unity project.
{% endhint %}

## What you'll need

* **Docker** ([Desktop or CLI](https://www.docker.com/products/docker-desktop/)) — to build and push your server image. Make sure it's running when you build.
* **Unity Linux Dedicated Server Build Support** — add it via Unity Hub (`Installs → Add Modules`).
* A **Gameye API token** — from your [Developer Trial](https://trial.gameye.com/).
* A **container registry**: Docker Hub or GitHub Container Registry. For any other one, [ask Gameye first](https://gameye.com/docs/faqs/container-registries/).

## 1. Build a Linux dedicated server

Build your project for the **Dedicated Server** platform (Linux) — PurrNet has a **Build Server** button for exactly this.

Make sure your `NetworkManager` starts as a server in the build. The simplest way is to set the NetworkManager's **Start Server Flags** to start in server builds, so it begins listening as soon as the container boots. Alternatively, call `StartServer()` from your own bootstrap script guarded by `#if UNITY_SERVER`.

{% hint style="warning" %}
Your transport binds a **fixed** internal port. Keep it fixed inside the container — Gameye maps an external port to it and returns that external port to your matchmaker.
{% endhint %}

## 2. Containerize the server

Wrap your build in a Docker image. A PurrNet server needs nothing beyond a minimal Linux base:

```docker
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY Build/ /app/
RUN chmod +x /app/MyGameServer.x86_64

# Expose the port your PurrNet UDP transport is configured to listen on.
EXPOSE 5000/udp
ENTRYPOINT ["/app/MyGameServer.x86_64", "-batchmode", "-nographics", "-logFile", "-"]
```

`-logFile -` sends Unity's log to the container's output, which is where Gameye reads it.

Build and push it to your registry, with a new tag for every build:

```bash
docker build --platform linux/amd64 -t your-account/purrnet-server:1.0.0 .
docker push your-account/purrnet-server:1.0.0
```

## 3. Register the image with Gameye

In Gameye's Admin Panel, [create an application](https://gameye.com/docs/admin-panel/applications/) for your image:

* **Repository URL** is your image without the tag, such as `your-account/purrnet-server`.
* **Port bindings** is the port your transport listens on. For the image above, that's UDP `5000`.
* **Regions** are the places your servers may start.

Gameye copies your image to those regions ahead of time, so starting a match is only a container start.

## 4. Start sessions from your backend

When a match is ready, call the Gameye Session API with your application's name and a region:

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

* **Address:** accounts made at trial.gameye.com use `api.sandbox-gameye.gameye.net` for everything, live matches included. Accounts with an enterprise contract use `api.production-gameye.gameye.net`. A token only works on the address it was made for.
* **`location`:** `GET /available-location/your-purrnet-server` lists the regions that can start your server right now.
* **`ttl`:** the longest a server may run, as text in minutes or hours, such as `"30m"` or `"1h"`. Gameye stops the server when it's reached. Without it, a server that never quits keeps running and keeps costing money.

{% hint style="warning" %}
Call Gameye from your backend only. Anyone can pull an API token out of a game build.
{% endhint %}

The response comes back in about 0.5 seconds with the connection details:

```json
{
  "id": "c5c7c507-f5de-443e-b772-af4b444cfc21",
  "host": "203.0.113.42",
  "ports": [ { "type": "udp", "container": 5000, "host": 25159 } ]
}
```

Keep the `id`: `DELETE /session/{id}` stops the server early.

Pass `host` and the external `host` port to your players — they connect their PurrNet client directly to the server. Gameye is not in the network path during gameplay, so there's no relay hop or added latency.

{% hint style="success" %}
That's it — no PurrNet addon, no SDK in your build, no DevOps. Push a Docker image, call an API.
{% endhint %}

## Notes

* **Any PurrNet transport works.** UDP for action games, WebSockets for browser clients, Steam, or Composite. Your server binds the transport's listen port inside the container; Gameye maps an external port to it.
* **Shut down cleanly when a match ends.** When your server process exits with code `0`, Gameye reclaims the compute and stops billing for that session. A common pattern is to quit once the last player disconnects.
* **Any matchmaker.** Gameye's Session API is plain HTTP, so trigger it from any backend — Unity Matchmaker, Nakama, or a custom service.
* **Pricing.** Gameye starts at `$0.07/vCPU/hr` on demand, with no egress (bandwidth) fees. See [their prices](https://gameye.com/pricing/). PurrNet is free and MIT-licensed, so the server software adds no licensing cost.

For more detail, see the [Gameye + PurrNet integration guide](https://gameye.com/purrnet-integration/) and the [Gameye documentation](https://gameye.com/docs/).
