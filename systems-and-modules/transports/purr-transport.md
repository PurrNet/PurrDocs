# PurrRelay with PurrTransport

PurrRelay is free in development and production. Link your project for unlimited players and relay traffic.

With PurrTransport, players can host and join a game without port forwarding or running a relay server.

## Link your game

1. Add the `PurrTransport` component in Unity and assign it to your `NetworkManager`.
2. Exit Play Mode. If prompted, select **Install PurrServices & link**. Otherwise select **Link free project** or **Sign in & link free project**. To choose an existing project, open **Tools → PurrNet → PurrServices**.
3. Set a room name, start a host and connect a second player to the same room. Check your [project dashboard](https://purrnet.dev/dashboard) to see the relay traffic.

Before shipping, check the **Player Builds** profile in PurrServices. Link your project there for free production relay. The Unity Editor can use a separate project for Play Mode. An unlinked profile uses the shared test relay.

## Rooms and regions

One player hosts the match. Use a unique room name for each session in your project. If the host disconnects, the session ends unless you’ve configured host migration. The host can select **Auto (best region)** or choose a region when creating a room. Players joining an existing room use that room’s region.

[Watch the PurrRelay setup walkthrough](https://purrnet.dev/free/relay).
