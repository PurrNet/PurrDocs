---
icon: download
description: Add the PurrServices package to any Unity project, with or without PurrNet Lion, and link it to your project on the dashboard.
---

# Install PurrServices

PurrServices is the Unity package for lobbies, matchmaking, accounts, saves, leaderboards and PurrNet's other services. It works in any Unity project from 2022.3 on. You don't need PurrNet Lion, so you can add it to a game that uses other networking, or none.

## Install the package

1. Open **Window → Package Manager** in Unity.
2. Press **+**, choose the git URL option, paste this and press **Install**:

```
https://github.com/PurrNet/PurrServices.git?path=Installer#dev
```

It adds PurrServices and what it needs, then removes itself. Unity needs [Git](https://git-scm.com) installed for this.

{% hint style="info" %}
This installs the development version. The stable version, 1.6.0, still needs Lion.
{% endhint %}

If your project has [PurrNet Lion](../getting-started/installation-setup.md), you can also install **PurrServices** from **Tools → PurrNet → PurrNet Packages**.

## Link your project

1. Open **Tools → PurrNet → PurrServices** and press **Login**.
2. Pick one of your projects, or press **+ Create** to make a new one.

Your game now knows which project it belongs to. The same project is on the [dashboard](https://purrnet.dev/dashboard).

## Good to know

* **Lion's version.** The URL needs Lion 1.26.0 or newer, if the project has Lion.
* **Adding Lion later.** Remove **PurrNet Essentials** in the Package Manager first. Lion includes it, and a project can't have both.
* **What needs Lion.** [PurrLobby](../tools/purrlobby/README.md) (the ready-made lobby menus), [PurrVoice](../tools/purrvoice-voice-chat/README.md), and matches that a player hosts over the relay with [PurrTransport](../systems-and-modules/transports/purr-transport.md). Without Lion, use [`PurrServices.lobbies`](backend/lobbies.md) from your own menus.
* **By hand.** Add these to `dependencies` in `Packages/manifest.json`. Leave out the first line if the project has Lion.

```json
"dev.purrnet.essentials": "https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet/Essentials#release",
"dev.purrnet.services": "https://github.com/PurrNet/PurrServices.git?path=Assets/Tool#dev",
```

## Next

* [Backend: getting started](backend/getting-started.md): sign players in and save their data.
* [Lobbies](backend/lobbies.md): players make a room, join with a code and start together.
