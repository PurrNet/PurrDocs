---
description: Add voice chat to your player prefab and hear a second player talk, in a Unity game made with PurrNet Lion.
icon: flag-checkered
---

# Getting started

At the end of this page, two players can hear each other. You need [PurrVoice installed](README.md#install) and a scene where a `PlayerSpawner` spawns your player prefab. If you don't have one yet, start with the [Minimal Setup](../../getting-started/getting-started.md) of Lion.

## Add voice to your player

Open your player prefab:

1. Add an **Audio Source**. Set its **Spatial Blend** to 1 for proximity chat, or leave it at 0 if everyone should sound equally loud everywhere.
2. Add a **PurrVoicePlayer**.
3. Next to **Input Provider**, click **New** and pick **DefaultInputProvider**. It records the microphone.
4. Next to **Output Provider**, click **New** and pick **AudioSourceVoiceProvider**. It finds the Audio Source from step 1.

That's all. The voice is already compressed, and the owner of the player is the one who talks.

## Hear each other

1. Put on headphones. Two editors on one computer share the microphone and the speakers, which echoes.
2. Start a second player with Multiplayer Play Mode or ParrelSync. Run one as the host and the other as a client.
3. Say something. You hear yourself from the other editor.

Can't hear anything? [Debugging](debugging.md) lists what to check.

## Put the ears on your own player

With proximity chat, the distance is measured from the `AudioListener`. If yours is on a camera that follows your player, you're done. Otherwise, add one to the player you own:

```csharp
using PurrNet;
using UnityEngine;

public class AddAudioListener : NetworkIdentity
{
    protected override void OnSpawned()
    {
        if (isOwner)
            gameObject.AddComponent<AudioListener>();
    }
}
```

Remove the one on the scene's camera then, as Unity warns about two listeners. Set how far a voice carries with **Volume Rolloff** and **Max Distance** on the Audio Source.

## Remove background noise

In the **Audio Filters** list of the `PurrVoicePlayer`, add the `RNNoiseFilter` asset that comes with PurrVoice, with the **Filter Level** set to **Sender**. Fans and keyboards are now filtered out before the voice is sent. It works on Windows, macOS and Linux.

## Test your microphone alone

Local playback lets you hear your own voice with your filters, the way others hear it:

1. Add a second Audio Source and a second **AudioSourceVoiceProvider** to the prefab, and assign that Audio Source to it.
2. On the `PurrVoicePlayer`, turn on **Enable Local Playback** and set **Local Output Provider** to the new one.

For a "test microphone" button in your settings, call `StartLocalPlayback()` and `StopLocalPlayback()`.

## Good to know

* **Only the owner talks.** Players spawned by the `PlayerSpawner` have an owner. If you spawn them yourself, [give them one](../../systems-and-modules/network-identity/ownership.md).
* **It's a normal Audio Source.** Give it a mixer group for a voice volume slider, or add audio effects to it. PurrVoice sets the clip.

## Next

* [Muting, volume & deafen](muting.md): push-to-talk, volume sliders and a speaking icon.
* [Microphone input](microphone-input.md): let players pick their microphone.
* [Filters](filters.md): change how a voice sounds, for everyone or for one listener.
* [Audio inputs and outputs](providers/README.md): use FMOD or Wwise.
