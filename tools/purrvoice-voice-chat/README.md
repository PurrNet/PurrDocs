---
description: Voice chat for games made with PurrNet Lion in Unity, with Opus compression, noise suppression, proximity chat and lip sync. Free and MIT licensed.
icon: microphone-lines
---

# PurrVoice for PurrNet Lion

PurrVoice adds voice chat to a game made with [PurrNet Lion](../../getting-started/README.md). The voices travel over the connection your game already has, so there is no extra server to set up. It's free, under the MIT license.

{% embed url="https://youtu.be/UgyLE4M4MXc" %}

## What you get

* **Proximity chat or one voice channel.** Voices play through a normal `AudioSource`, or through FMOD or Wwise.
* **Low bandwidth.** About 5 KB/s per person talking, and nothing while they're quiet.
* **Filters.** Noise suppression, a noise gate, pitch shifting, muffled voices behind walls, or your own.
* **The controls players expect.** Mute, push-to-talk, volume per player, deafen, and a list of microphones.
* **Lip sync.** Move a mouth with the voice of its player.
* **No impersonating.** The server only accepts a voice from the player it belongs to.

## Install

1. In Unity (2022.3 or newer), open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`).
2. Find **PurrVoice**, pick a version and click **Install**.

Then [set up your player](getting-started.md).

## Platforms

| | Windows, macOS, Linux | Android | iOS | WebGL |
| --- | --- | --- | --- | --- |
| Voice chat | ✓ | ✓ | ✓ | ✓ |
| Noise suppression (RNNoise) | ✓ | | | |
| Native microphone input | ✓ | | | |
| Wwise output | ✓ | ✓ | ✓ | |

FMOD works on every platform your FMOD integration supports. On iOS and WebGL, the compression uses a bit more CPU, as there is no native Opus library for them.

{% hint style="info" %}
Players have to allow the microphone on phones and in the browser. For iOS, fill in **Microphone Usage Description** in the Player Settings. For the browser, see [WebGL](microphone-input.md#ask-for-the-microphone-in-the-browser).
{% endhint %}

## Good to know

* **Third-party code.** PurrVoice includes Concentus, Opus, RNNoise, miniaudio and uLipSync, each with its license next to the code. FMOD and Wwise aren't included.

## Next

* [Getting started](getting-started.md): hear a second player talk.
* [Audio inputs and outputs](providers/README.md): use FMOD, Wwise or several speakers.
* [PurrLobby](../purrlobby/voice-in-the-lobby.md): voice chat in the lobby, before the game starts.
