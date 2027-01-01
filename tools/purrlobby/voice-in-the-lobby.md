---
description: Let players talk in the lobby with PurrVoice, before the match starts.
icon: microphone
---

# Voice in the lobby

With [PurrVoice](../purrvoice-voice-chat/README.md) in your project, players can already talk in the lobby. PurrLobby connects them there and spawns a `LobbyPlayer` prefab for each one.

## Add the voice

1. Open `Assets/PurrLobby/Prefabs/Networked/LobbyPlayer` and add a **PurrVoicePlayer** the way [Getting started](../purrvoice-voice-chat/getting-started.md#add-voice-to-your-player) shows, with **Spatial Blend** at 0.
2. Add a **PurrLipSync** component and assign the `PurrVoicePlayer` to it.
3. On the **PurrLobbyPlayer** component, assign both to **Purr Voice Player** and **Lip Sync**.

The lobby now has a microphone button. Everyone starts muted and turns their own microphone on.

## Move the mouths of the avatars

The player list can show a mouth on each avatar while its player talks. Open `Assets/PurrLobby/Prefabs/Elements/Player/PlayerEntry` and give it a sprite for each mouth shape in **Phoneme Entries**, and one for silence in **Phoneme Rest**. The shapes are `A`, `I`, `U`, `E`, `O` and `S`.

## Good to know

* **The button needs both components.** Without the lip sync, the microphone button stays hidden.
* **An update overwrites these prefabs.** [Uncheck them](README.md#keep-your-changes-when-you-update) when you update.
* **Which connection it uses.** The lobby is connected over PurrTransport, whichever backend you use. If you don't want voice there, turn off **Connect To Purrnet In Lobby** on the `LobbyView` prefab.
* **This is only for the lobby.** In your game scene, add a `PurrVoicePlayer` to your own player prefab.

## Next

* [Lip sync](../purrvoice-voice-chat/lip-sync.md): what the mouth shapes are.
* [Filters](../purrvoice-voice-chat/filters.md): remove background noise.
