---
description: PurrNet is free and open source, and PurrRelay, PurrVoice and PurrBackend are free in production. What that covers, and what can cost money.
---

# 💲 Pricing

PurrNet is free and open source under the [MIT license](https://github.com/PurrNet/PurrNet/blob/dev/LICENSE). You can ship commercial games without license fees or revenue share.

## What is free in production

* [PurrRelay](../systems-and-modules/transports/purr-transport.md) connects players without port forwarding. Link your project for unlimited players and relay traffic.
* [PurrVoice](../tools/purrvoice-voice-chat/README.md) adds voice chat to a game that uses PurrNet Lion.
* [PurrBackend](../services/backend/getting-started.md) has player accounts, cloud saves, inventory, leaderboards and cloud code.

There is no subscription, no usage charge and no cap on how many players your game can reach. The hosted services are free under fair use. See [Free Stuff Fridays](https://purrnet.dev/free) for setup guides and new releases.

## How we pay for it

Investment in our work on machine learning for game characters helps fund these services. Infrastructure providers also contribute credits and support.

## If you stop using our services

Nothing in your game is locked to them:

* **The libraries** are open source under the MIT license. You can fork them and ship your own build.
* **Lion connects without us** over the [UDP](../systems-and-modules/transports/udp-transport.md), [Steam](../systems-and-modules/transports/steam-transport.md), [EOS](../systems-and-modules/transports/eos-transport.md) and [Web](../systems-and-modules/transports/web-transport.md) transports. You switch transport on the Network Manager.
* **The relay** is open source too. You can run [PurrRelay](https://github.com/PurrNet/PurrRelay) on your own servers.
* **PurrVoice** sends audio over your game's own connection, so it needs no hosted service.

Live status and past incidents are on the [status page](https://purrnet.dev/status).

## What can cost money

[Studio support](for-studios.md) is optional. A service from someone else, such as [dedicated server hosting](../game-server-hosting/README.md), has its own prices.
