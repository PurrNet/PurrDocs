# 💲 Pricing

PurrNet is free and open source under the [MIT license](https://github.com/PurrNet/PurrNet/blob/dev/LICENSE). You can ship commercial games without paying license fees or sharing revenue.

## What’s free in production?

* [PurrRelay](../systems-and-modules/transports/purr-transport.md) connects players without port forwarding. Link your project for unlimited players and relay traffic.
* [PurrVoice](../tools/purrvoice-voice-chat/README.md) adds voice chat over your existing PurrNet Lion connection.
* [PurrBackend](../services/backend/getting-started.md) provides player accounts, cloud saves, inventory, leaderboards and cloud code.

You can use all three in development and production with no subscription, usage charges or cap on how many players your game can reach. See [Free Stuff Fridays](https://purrnet.dev/free) for setup guides and new releases.

## How does PurrNet cover the costs?

Investment in our work on machine learning for game characters helps fund these services. Infrastructure providers also contribute credits and support.

## What if you stop using our services?

Nothing in your game is locked to them:

* **The library** is MIT and runs without any PurrNet service. You can fork it and ship your own build.
* **Connections** work over the [UDP](../systems-and-modules/transports/udp-transport.md), [Steam](../systems-and-modules/transports/steam-transport.md), [EOS](../systems-and-modules/transports/eos-transport.md) and [Web](../systems-and-modules/transports/web-transport.md) transports with no PurrNet service in between. Switching transport is a component change on the Network Manager.
* **The relay** is open source under the MIT license: [PurrRelay](https://github.com/PurrNet/PurrRelay) can be run on your own servers.
* **PurrVoice** sends audio over your game's own PurrNet connection, so it needs no hosted service.

The hosted services are free under fair use. Live status and past incidents are on the [status page](https://purrnet.dev/status).

## What can cost money?

[Hands-on engineering support](for-studios.md) is optional. If you use a third-party service such as dedicated server hosting, that provider sets its own prices.

Tool creators can join our [addon library](addon-library.md) without fees or revenue sharing.
