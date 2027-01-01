---
description: Remove background noise, change a voice or muffle it behind a wall with PurrVoice filters.
---

# Filters

Filters change how a voice sounds: remove the noise of a fan, muffle someone behind a wall, or give a player the voice of a chipmunk.

<figure><img src="../../.gitbook/assets/image (42).png" alt="The Audio Filters list on a PurrVoicePlayer with a noise gate at Sender level and a low pass filter at Receiver level"><figcaption></figcaption></figure>

## Add a filter

Add an entry to the **Audio Filters** list of your `PurrVoicePlayer` and pick a filter asset. PurrVoice has one of each kind in its `Filters` folder:

| Asset | What it does | Use it on |
| --- | --- | --- |
| `RNNoiseFilter` | Removes background noise like fans and keyboards. Windows, macOS and Linux only. | Sender |
| `NoiseGateFilter` | Silences the microphone below a certain volume. | Sender |
| `DuckingFilter` | Lowers your microphone while others talk, against echo from speakers. | Sender |
| `PitchShiftFilter` | Makes a voice higher or lower, by up to 12 semitones. | Either |
| `LowPassFilter` | Cuts high frequencies, so a voice sounds muffled. | Receiver |

The filters run in the order of the list. For different settings, create your own asset under **Create → PurrNet → Voice Chat → Filters**.

## Choose who applies it

The **Filter Level** of an entry decides who runs the filter:

* **Sender**: the player who talks, before the voice is sent. Everyone hears the result.
* **Receiver**: each listener, for themselves. Use it when the effect depends on who listens, like a wall between two players.

{% hint style="warning" %}
A filter on the Receiver level has to be in your [Network Assets](../../systems-and-modules/network-manager/network-assets.md).
{% endhint %}

## Muffle voices behind walls

Add the `LowPassFilter` on the **Receiver** level with a **strength** of 0. This script turns it up while a wall is between you and the player who talks:

```csharp
using PurrNet.Voice;
using UnityEngine;

public class MuffleBehindWalls : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private PurrAudioFilter _lowPass;
    [SerializeField] private LayerMask _walls;

    private AudioListener _ears;

    private void Update()
    {
        if (_voicePlayer.isLocalVoiceOwner)
            return;

        if (!_ears)
            _ears = FindFirstObjectByType<AudioListener>();
        if (!_ears)
            return;

        bool blocked = Physics.Linecast(
            _ears.transform.position, transform.position, _walls);
        _voicePlayer.SetFilterStrength(_lowPass, blocked ? 1f : 0f);
    }
}
```

The strength is only changed on your machine, so every listener has their own.

## Add and remove filters while playing

```csharp
public void SetRobotVoice(bool on)
{
    if (on)
        _voicePlayer.AddFilter(_robotFilter, FilterLevel.Sender, 1f);
    else
        _voicePlayer.RemoveFilter(_robotFilter);
}
```

* **Sender**: call it on your own player. Nobody else needs to know about the filter.
* **Receiver**: call it on the server. The filter is added for everyone, including players who join later. Turn on **Owner Auth** in the **Audio Filters** section to let the owner of the player do it too.

## Good to know

* **Strength** is between 0 and 1. For most filters it's how much of the effect you hear. Leave the noise gate at 1, as its strength is the volume of what gets through.
* **RNNoise strictness.** A higher **VAD Threshold** also silences sounds that aren't speech.
* **Limits.** A voice player can have up to 16 receiver filters.

## Next

* [Make your own filter](filters/make-your-own.md): change the audio samples yourself.
* [Silence suppression](quality-and-bandwidth.md#send-nothing-while-its-quiet): works best together with a noise filter.
