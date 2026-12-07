---
icon: microphone-lines
---

# PurrVoice (Voice chat)

{% embed url="https://youtu.be/HM5-bJL88XQ" %}

**PurrVoice** is plug-and-play voice chat for PurrNet. Add a `PurrVoicePlayer` to your player prefab, pick where audio comes from and where it plays, and every player hears each other. It's **free** for everyone, like PurrNet itself.

It handles capture, Opus encoding, networking, buffering and playback for you, and lets you change the voice along the way with filters that can run on the speaker's side or on each listener's side.

## Features

* **One component setup.** A `PurrVoicePlayer` on your player prefab, an input provider and an output provider.
* **Opus encoding** with four quality presets, plus silence suppression so nobody sends packets while quiet.
* **Networked filters** for noise suppression (RNNoise), noise gating, pitch shifting, low-pass and ducking. Filters can be added and removed at runtime and sync across the network.
* **Positional voice** through a regular Unity `AudioSource`, or through **FMOD** or **Wwise**.
* **Muting, per-player volume and deafen**, plus speaking detection events for UI.
* **Microphone selection** at runtime, with automatic fallback when a device is unplugged.
* **Lip sync**, including a sprite-based component for 2D mouths.
* **WebGL support** through a bundled browser microphone plugin.
* **Server checks.** Only the owner of a voice player can speak through it, and the server caps how much each player can relay.
* **Debug tools**: a live waveform visualizer and diagnostic recordings for tracking down audio issues.

## Requirements

* Unity **2022.3** or newer.
* [PurrNet](https://github.com/PurrNet/PurrNet). **1.23.0-beta.19 or newer** is recommended. On older versions, receiver filters can only be resolved from the NetworkManager's own Network Assets, not scene-scoped ones.
* Optional:
  * The [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`) for the FMOD providers.
  * The [Wwise Unity integration](https://www.audiokinetic.com/en/products/wwise/) for the Wwise output provider.
  * PurrPipes (`dev.purrnet.purrpipes`) to send voice over a network pipe instead of RPCs. See [Quality & bandwidth](quality-and-bandwidth.md#purrpipes).

Integration code is compiled out when its SDK is missing, so you only need the packages you actually use.

## Installing

Install through the PurrNet package manager.

1. Open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`).
2. Find **PurrVoice** in the list.
3. Pick a version from the dropdown and hit **Install**.

The package page is at [purrnet.dev/packages/purrvoice](https://purrnet.dev/packages/purrvoice). PurrVoice installs as the `dev.purrnet.voice` package.

{% hint style="info" %}
PurrVoice ships its own copy of `Concentus.dll` (managed Opus). If your project already contains Concentus from NuGet or another asset, Unity reports a duplicate assembly. Keep one copy and remove the other.
{% endhint %}

## Getting started

[Getting started](getting-started.md) walks through setting up a voice-enabled player prefab and testing it with two clients. It takes a few minutes.

## How it works

Every `PurrVoicePlayer` is a network identity. On the machine that **owns** it, PurrVoice reads the microphone through the **input provider**, runs the **sender filters**, encodes the audio and sends it to the server. The server checks that the audio really comes from the owner, applies its relay limit and forwards it to every observer. On each listener's machine, the audio is decoded, the **receiver filters** run, and the **output provider** plays it.

```
Owner:     Microphone → Input provider → Sender filters → Opus encode → Server
Listener:  Server → Opus decode → Receiver filters → Volume → Output provider → Speakers
```

Because ownership decides who speaks, spawn your voice player with the player as its owner. A player prefab spawned by PurrNet's `PlayerSpawner` already is.

## Pages

* [Getting started](getting-started.md): set up a voice-enabled player.
* [Voice Player](voice-player.md): every setting on the `PurrVoicePlayer`, plus its events.
* [Providers](providers/): where audio comes from and where it plays, including FMOD and Wwise.
* [Filters](filters.md): built-in filters, filter levels, runtime filters and custom filters.
* [Muting, volume & deafen](muting.md)
* [Microphone Input](microphone-input.md): listing and switching microphones.
* [Quality & bandwidth](quality-and-bandwidth.md): codec settings, silence suppression, relay limits and PurrPipes.
* [Lip Sync](lip-sync.md)
* [Debugging](debugging.md)

## Platform support

| Feature | Windows, macOS, Linux | Android | iOS | WebGL |
| --- | --- | --- | --- | --- |
| Voice chat with the Default Input Provider | ✓ | ✓ | ✓ | ✓ |
| Native Input Provider | ✓ | | | |
| Opus encoding | Native | Native | Managed | Managed |
| RNNoise filter | ✓ | Passes audio through | Passes audio through | Passes audio through |
| Wwise output | ✓ | ✓ | ✓ | |

Where native Opus isn't available, PurrVoice uses the managed Concentus encoder automatically. It's fully compatible with native Opus and costs a bit more CPU. The RNNoise filter needs its native library and leaves audio unchanged on platforms it doesn't ship for. FMOD support follows the platforms the FMOD integration itself supports.

{% hint style="info" %}
Mobile builds need microphone permission. On iOS, fill in **Microphone Usage Description** in the Player Settings. On WebGL, the browser asks the player for permission the first time the microphone list is read.
{% endhint %}

## Using PurrVoice with PurrLobby

[PurrLobby](../purrlobby/) detects PurrVoice automatically. Its lobby players follow the lobby's microphone toggle and can forward lip sync to the player list. See [Lobby players and voice](../purrlobby/in-game.md#lobby-players-and-voice).

## License

PurrVoice is MIT licensed. It bundles third-party code under its own licenses, each kept next to the code: Concentus, Opus, RNNoise, miniaudio and uLipSync. FMOD and Wwise are not included: install them yourself under their own licenses.
