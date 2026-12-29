---
icon: download
---

# Install PurrServices

PurrServices is the Unity package for lobbies, matchmaking, accounts, saves, leaderboards and PurrNet's other services. It works in any Unity project, 2022.3 or newer. You don't need PurrNet Lion, so you can add it to a game that uses other networking, or none.

## Install

1. Open **Window → Package Manager** in Unity.
2. Press **+**, choose the git URL option, paste this and press **Install**:

```
https://github.com/PurrNet/PurrServices.git?path=Installer#dev
```

It adds PurrServices and what it needs, then removes itself. Unity needs [Git](https://git-scm.com) installed for this.

{% hint style="info" %}
This installs the development version. The current stable version, 1.6.0, still needs Lion.
{% endhint %}

## With PurrNet Lion

If the project has [PurrNet Lion](../getting-started/installation-setup.md), you can use the same URL, or install **PurrServices** from **Tools → PurrNet → PurrNet Packages**. Lion has to be 1.26.0 or newer for the URL.

If you add Lion later, first remove **PurrNet Essentials** in the Package Manager. Lion includes it, and a project can't have both.

## By hand

Add these to `dependencies` in `Packages/manifest.json`:

```json
"dev.purrnet.essentials": "https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet/Essentials#release",
"dev.purrnet.services": "https://github.com/PurrNet/PurrServices.git?path=Assets/Tool#dev",
```

Leave out `dev.purrnet.essentials` if the project has PurrNet Lion.

## Link your project

1. Open **Tools → PurrNet → PurrServices** and press **Login**.
2. Press **+ Create** to make a project, or pick one you have.

## What needs PurrNet Lion

PurrServices itself doesn't, but these do:

* [PurrLobby](../tools/purrlobby/README.md), the ready-made lobby menus. Without Lion, use [`PurrServices.lobbies`](backend/lobbies.md) from your own menus.
* [PurrVoice](../tools/purrvoice-voice-chat/README.md).
* Matches that a player hosts over the relay with [PurrTransport](../systems-and-modules/transports/purr-transport.md).

## Next

* [Lobbies](backend/lobbies.md): players make a room, join with a code and start together.
* [Backend](backend/getting-started.md): sign players in and save their data.
