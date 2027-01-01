---
description: Run the PurrLobby sample with two players, then let it start your own game scene.
icon: flag-checkered
---

# Getting started

Run the sample first, then switch it to your own game scene. You need [PurrLobby installed](README.md#install), and PurrServices for the sample.

## Run the sample

1. Open `Assets/PurrLobby/Scenes/MenuScene.unity`.
2. Add `MenuScene` and `GameScene` from that folder to the scenes of your build.
3. Select the **LobbyManager** in the scene. If it says that something is missing, install or link it with the buttons it shows. **Create & Link** creates a PurrServices project for your game.
4. Press play and create a lobby.

For a second player, open a second editor with Multiplayer Play Mode or ParrelSync. It signs in as another player. Join with the lobby's code, press **Ready** on both, and the game scene loads.

## Use your own game scene

1. Your game scene needs a `NetworkManager`. Add the scene to your build.
2. Select the orchestrator on the **LobbyManager**, and open the asset in its **Game Allocator** slot.
3. Set **Game Scene** to your scene.

Press play in the menu scene again. PurrLobby adds the transport and starts the host and the clients. When the game ends, it brings everyone back to the menu.

## Add the pause menu

Drop the **SessionManager** prefab from `Assets/PurrLobby/Prefabs/Setup` into your game scene. Escape now opens a pause menu, and your server can [end the match for everyone](in-game.md#end-the-match).

## Good to know

* **Play the game scene directly.** Leave the start flags of your `NetworkManager` on. The scene still starts a host when you press play in it, and PurrLobby ignores them when it loads the scene.
* **Two builds on one PC** are the same player. Start the second one with `Game.exe -purrlobby-account second`.
* **Steam** allows one account per PC, so test with a second computer.
* **Keep your changes.** Copy the assets you change out of `Assets/PurrLobby` first. An [update](README.md#keep-your-changes-when-you-update) overwrites them.

## Next

* [Scene setup](scene-setup.md): build your own menu scene.
* [In the game scene](in-game.md): pausing, ending the match and reconnecting.
* [Providers](providers.md): use Steam or Nakama.
* [Customizing the UI](customizing-the-ui.md): make the menus look like your game.
