---
icon: microphone-lines
---

# PurrVoice for PurrNet Lion

PurrVoice is an open-source voice chat package for [PurrNet Lion](../../cheetah/README.md#cheetah-and-lion) under the MIT license. It’s free in development and production.

{% embed url="https://youtu.be/UgyLE4M4MXc" %}

PurrVoice sends audio over your game’s existing Lion connection.

[Add a `PurrVoicePlayer` to your player prefab](getting-started.md), choose a microphone input and configure audio playback.

Under the hood it takes care of the microphone, Opus encoding, sending the audio, buffering and playback. On top of that you can apply filters to the voice, either on the side of the person speaking or on the side of the people listening, and these filters are synced over the network for you.

## Features

* Opus encoding with four quality presets, and silence suppression so nothing is sent while someone is quiet
* Filters for noise suppression (RNNoise), noise gating, pitch shifting, low pass and ducking. You can add and remove them at runtime
* Positional voice through a normal Unity `AudioSource`, or through FMOD or Wwise if your project uses those
* Muting, per-player volume, deafening and events for when someone starts and stops speaking
* Switching microphone at runtime, and picking a new one if the current one gets unplugged
* Lip sync, with a ready-made component for sprite based mouths
* WebGL support
* The server makes sure only the owner of a voice player can speak through it, and limits how much each player can send
* A waveform visualizer and diagnostic recordings for when something sounds off

## Requirements

* Unity 2022.3 or newer
* [PurrNet Lion](https://github.com/PurrNet/PurrNet) (the **PurrNet** package). We recommend 1.23.0-beta.19 or newer, as older versions can only find receiver filters in the Network Assets on your NetworkManager, and not in scene scoped ones.

If you want to use FMOD or Wwise, you'll also need the [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`) or the [Wwise Unity integration](https://www.audiokinetic.com/en/products/wwise/). If you have PurrPipes in your project, you can also send voice through a network pipe, see [Quality & bandwidth](quality-and-bandwidth.md#purrpipes). None of these are required, and the code for them simply isn't compiled when they're missing.

## Installing

PurrVoice is installed through the PurrNet package manager.

1. Open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`)
2. Find **PurrVoice** in the list
3. Pick a version and hit **Install**

You can also find it on the [package page](https://purrnet.dev/packages/purrvoice).

{% hint style="info" %}
PurrVoice comes with its own `Concentus.dll` (used for Opus). If you already have Concentus in your project from somewhere else, Unity will complain about a duplicate assembly. Just remove one of them.
{% endhint %}

Once installed, head over to [Getting started](getting-started.md) to set up your player.

## How it works

The `PurrVoicePlayer` is a network identity. The client that owns it records the microphone through the input provider, runs the sender filters, encodes the audio and sends it to the server. The server checks that it actually came from the owner and passes it on to everyone else. On their end it gets decoded, the receiver filters are applied, and the output provider plays it.

```
Owner:     Microphone → Input provider → Sender filters → Encode → Server
Listener:  Server → Decode → Receiver filters → Volume → Output provider
```

Since the owner is the one speaking, your voice player needs to be spawned with the player as the owner. If you spawn your player with the `PlayerSpawner`, this is already the case.

## Platform support

| Feature                                    | Windows, macOS, Linux | Android   | iOS       | WebGL     |
| ------------------------------------------ | --------------------- | --------- | --------- | --------- |
| Voice chat with the Default Input Provider | ✓                     | ✓         | ✓         | ✓         |
| Native Input Provider                      | ✓                     |           |           |           |
| Opus encoding                              | Native                | Native    | Managed   | Managed   |
| RNNoise filter                             | ✓                     | No effect | No effect | No effect |
| Wwise output                               | ✓                     | ✓         | ✓         |           |

Where there's no native Opus library, PurrVoice falls back to a managed version of it. It's compatible with the native one, it just uses a bit more CPU. The RNNoise filter only works where its native library is included, and otherwise leaves the audio as is. For FMOD, it depends on which platforms FMOD itself supports.

{% hint style="info" %}
Remember that mobile builds need microphone permission. On iOS you'll need to fill in the **Microphone Usage Description** in the Player Settings. On WebGL the browser will ask the player for permission.
{% endhint %}

## PurrLobby

If you use [PurrLobby](../purrlobby/), it picks up PurrVoice automatically. You can read more about that [here](../purrlobby/in-game.md#lobby-players-and-voice).

## License

PurrVoice is MIT licensed. It includes some third-party code (Concentus, Opus, RNNoise, miniaudio and uLipSync), each with its own license next to the code. FMOD and Wwise are not included, so you'll need to get those yourself.
