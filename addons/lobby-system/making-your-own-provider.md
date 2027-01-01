---
description: Write a provider for the old Lobby System addon. New games should use PurrLobby.
---

# Making your own provider

1. Create a `MonoBehaviour` that also implements `ILobbyProvider`.
2. Fill in its methods with calls to your lobby service, and invoke its `UnityAction` events when something changes, such as a player joining.
3. Add the script to the **LobbyManager** object and pick it in the **Lobby Manager**'s dropdown.

The [Steam Provider](steam-provider.md) that comes with the addon is a good example to copy from. If you get stuck, ask on [Discord](https://discord.gg/NP9tP9Qx9R).
