---
description: Set up the old Lobby System addon for PurrNet Lion. New games should use PurrLobby.
---

# Lobby System

{% hint style="warning" %}
**[PurrLobby](../tools/purrlobby/README.md) has replaced this addon.** It has ready-made menus, more providers and matchmaking. This page is for games that still use the old one.
{% endhint %}

{% embed url="https://www.youtube.com/watch?v=fIBAlOJxqtg" %}

## Set it up

1. Open **Tools > PurrNet > Addon Library** and install **PurrNet Lobby**.
2. Add the two scenes in `PurrLobby/LobbyScenes` to your build settings.
3. Open the **LobbySample** scene. If Unity asks, import the TMP essentials.

## Choosing a provider

A provider is the service that stores your lobbies. There are two, and you can [make your own](lobby-system/making-your-own-provider.md):

* [Steam Provider](lobby-system/steam-provider.md), which the sample scene already uses.
* [Unity Lobby Provider](lobby-system/unity-lobby-provider.md), made by the community.

Providers are components on the **LobbyManager** object. Pick one in the dropdown at the top of its **Lobby Manager** component.

## Lobby Manager settings

* **Create Room Arguments:** the defaults for a new room. You can set others from code. Its room properties are saved with the lobby, and players can search by them.
* **Search Room Arguments:** the filters for the lobby list. A room appears only if its properties match them.
* **Lobby Room Status:** the current lobby and its members, for every provider. Look here first when something is wrong.
