---
icon: flag-checkered
---

# Getting started

Here we'll set up a player prefab that can talk and listen. You'll need a scene with a PurrNet Lion `NetworkManager` and a `PlayerSpawner` already set up. If you don't have that yet, start with the [Minimal Setup](../../getting-started/getting-started.md).

## 1. Add the voice player

Open your player prefab and add the **PurrVoicePlayer** component. It's a network identity in itself, so it can go on the root of your prefab or on a child.

{% hint style="info" %}
Only the owner of the `PurrVoicePlayer` sends voice. Players spawned by the `PlayerSpawner` are already owned by their player, but if you spawn the prefab yourself, make sure to spawn it with the player as owner, or [give them ownership](../../systems-and-modules/network-identity/ownership.md) after.
{% endhint %}

## 2. Input provider

The input provider is where the microphone audio comes from. Click **New** next to the **Input Provider** field and pick **DefaultInputProvider**. This uses Unity's microphone and works on all platforms, including WebGL.

You can see the other options on the [Input Providers](providers/input-providers/) page.

## 3. Output provider

The output provider is what plays the voice of other players. Click **New** next to the **Output Provider** field and pick **AudioSourceVoiceProvider**.

Then add an **AudioSource** to your prefab and drag it into the **Audio Source** field of the provider. PurrVoice handles the clip and playback itself, so you only need to set up how it should sound. For proximity chat, set the **Spatial Blend** to 1 and tweak the min and max distance to how far you want voices to carry. If you leave it at 0, everyone sounds the same no matter where they are. You can also give it a mixer group if you want voice to have its own volume slider.

For FMOD, Wwise and the rest, check the [Output Providers](providers/output-providers/) page.

## 4. Codec

Drag the **OpusCodecSettings** asset that comes with PurrVoice into the **Codec Settings** field. You can find it by searching for `OpusCodecSettings` in your project window. This compresses the voice down to somewhere around 2-8 KB/s per person speaking.

{% hint style="warning" %}
If you leave this empty, the voice is sent uncompressed at around 32 KB/s per person speaking. That's okay for a quick test, but you'll want a codec in your actual game. More on this in [Quality & bandwidth](quality-and-bandwidth.md).
{% endhint %}

## 5. Noise suppression (optional)

Under **Audio Filters**, add an entry, drag in the **RNNoiseFilter** asset that comes with PurrVoice, and set the **Filter Level** to **Sender**. This gets rid of things like keyboard clicks and fan noise before the audio is even sent.

There are more filters to play around with on the [Filters](filters.md) page.

## 6. Register the prefab

Make sure the prefab is in your [Network Prefabs](../../systems-and-modules/network-manager/network-prefabs.md) and set on your `PlayerSpawner`.

## 7. Audio listener

Unity plays audio relative to the `AudioListener` in your scene. For positional voice you'll want the listener to follow your own player, so either have it on your camera, or add it to your player when you're the owner. Adding it to every player will make Unity complain about having multiple listeners. Here's a simple script for it:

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

## 8. Try it!

Start a host and connect a second client, for example with Multiplayer Play Mode or a build (see [Test with friends](../../guides/test-with-friends/)). Now talk into your microphone, and you should hear yourself on the other instance.

While playing, the `PurrVoicePlayer` inspector shows your current microphone, the input and playback frequency, and a waveform of the audio coming in.

{% hint style="info" %}
If you run two instances on the same computer, they'll share your microphone and speakers, which can echo quite a bit. Use headphones when testing like this.
{% endhint %}

### Hearing yourself

If you want to test your microphone without a second client, you can use local playback.

1. Add a second output provider and AudioSource to the prefab. It has to be a separate component from your main output provider.
2. Enable **Enable Local Playback** on the `PurrVoicePlayer` and assign the new provider to **Local Output Provider**.

Now you'll hear your own voice with all your filters applied, so it sounds the way others hear you. You can also start and stop this from code with `StartLocalPlayback()` and `StopLocalPlayback()`, which is handy for a mic test button in your settings.

## What's next?

Take a look at the [Voice Player](voice-player.md) page for all the settings, [Muting, volume & deafen](muting.md) for push-to-talk, or [Microphone Input](microphone-input.md) to let players pick their microphone.
