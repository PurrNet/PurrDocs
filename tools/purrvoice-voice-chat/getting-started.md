---
icon: flag-checkered
---

# Getting started

This page sets up a player prefab that talks and listens. It assumes a scene with a working PurrNet `NetworkManager` and a `PlayerSpawner`. If you don't have one yet, follow PurrNet's [Minimal Setup](../../getting-started/getting-started.md) first.

## 1. Add the voice player

Open your player prefab and add a **PurrVoicePlayer** component. It's a network identity of its own, so it can sit on the root of the prefab or on a child object.

{% hint style="info" %}
Voice is sent by the **owner** of the `PurrVoicePlayer`. Players spawned by the `PlayerSpawner` are owned by their player already. If you spawn the prefab yourself, spawn it with the player as owner, or [give them ownership](../../systems-and-modules/network-identity/ownership.md) afterwards.
{% endhint %}

## 2. Pick an input provider

The input provider decides where the microphone audio comes from. Click **New** next to the **Input Provider** field and choose **DefaultInputProvider**. It uses Unity's microphone and works on every platform, WebGL included.

Other input providers are listed on the [Input Providers](providers/input-providers/) page.

## 3. Pick an output provider

The output provider decides where other players' voices are played. Click **New** next to the **Output Provider** field and choose **AudioSourceVoiceProvider**.

Add an **AudioSource** to the prefab and drag it into the provider's **Audio Source** field. PurrVoice sets up the clip, looping and playback for you, so you only configure how it should sound:

* **Spatial Blend** at `1` makes the voice come from the player's position (proximity chat). Leave it at `0` for voice that sounds the same everywhere.
* **Min/Max Distance** and the rolloff curve control how far voices carry.
* An **Output** mixer group lets you route voice through your own mixer.

Other output providers, including FMOD and Wwise, are listed on the [Output Providers](providers/output-providers/) page.

## 4. Assign the codec

Assign the **OpusCodecSettings** asset that ships with PurrVoice to the **Codec Settings** field (search the Project window for `OpusCodecSettings`). Opus brings voice down to roughly 2 to 8 KB/s per speaker.

{% hint style="warning" %}
With the field empty, PurrVoice sends raw 16-bit audio at up to 16 kHz: about 32 KB/s per speaker. That's fine for a quick test, but always use a codec in a real game. See [Quality & bandwidth](quality-and-bandwidth.md).
{% endhint %}

## 5. Add noise suppression (optional)

Under **Audio Filters**, add an entry, drag in the **RNNoiseFilter** asset that ships with PurrVoice and set its **Filter Level** to **Sender**. It removes keyboard clicks, fans and background hum before the audio leaves the speaker's machine.

See [Filters](filters.md) for the other built-in filters and how filter levels work.

## 6. Register the prefab

Make sure the prefab is in your [Network Prefabs](../../systems-and-modules/network-manager/network-prefabs.md) and assigned to the `PlayerSpawner`.

## 7. Add an audio listener

Unity plays sound relative to the scene's `AudioListener`. For positional voice, the listener should follow the local player, usually on the camera or on the player itself. If every spawned player carries a listener, Unity warns about multiple listeners, so only add one for the player you own:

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

## 8. Test it

Start a host and connect a second client, for example with Unity's Multiplayer Play Mode or a build. See [Test with friends](../../guides/test-with-friends/). Speak into the microphone and the other instance plays your voice from your player's position.

While in Play Mode, the `PurrVoicePlayer` inspector shows the current microphone, input and playback frequency, and a live waveform of the incoming audio.

{% hint style="info" %}
Two instances on the same computer share one microphone and one set of speakers, which can cause echo. Use headphones while testing locally.
{% endhint %}

### Hearing yourself

To check your own microphone without a second client, use local playback:

1. Add a **second** output provider and AudioSource to the prefab. The local playback output must be a separate component from the main one.
2. Tick **Enable Local Playback** on the `PurrVoicePlayer` and assign the new provider to **Local Output Provider**.

Your own voice then plays back after your sender and receiver filters, so you hear what others hear. You can also start and stop it from code with `StartLocalPlayback()` and `StopLocalPlayback()`, for example for a mic test button in your settings menu.

## Next steps

* [Voice Player](voice-player.md) covers every setting on the component.
* [Muting, volume & deafen](muting.md) for push-to-talk and per-player volume.
* [Microphone Input](microphone-input.md) to let players pick their microphone.
