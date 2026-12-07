# Filters

Working with the filters should be very straightforward. They allow easy audio manipulation to get the voice chat effect you want for your game, whether that's getting rid of background noise, muffling someone behind a wall, or making them sound like a chipmunk.

Filters are scriptable objects, so you can make one, tweak it in the inspector and use it on as many prefabs as you like. The filtering runs on a separate thread by default, so it costs virtually nothing on your main thread.

<figure><img src="../../.gitbook/assets/image (42).png" alt="The Audio Filters list on a PurrVoicePlayer with a noise gate at Sender level and a low pass filter at Receiver level"><figcaption></figcaption></figure>

## Adding filters in the inspector

Simply add an entry to the **Audio Filters** list on your `PurrVoicePlayer`. Each entry has a filter asset, a filter level (more on that below) and a strength between 0 and 1. The filters are applied in the order of the list.

## Filter level

The filter level decides who applies the filter to the audio, the sender or the receiver.

**Sender:** The filter is applied on the machine of the person speaking, right after the microphone and before anything is sent. This means everyone hears the result. This is great for things like noise suppression, or funny effects that should apply to everyone.

**Receiver:** Here each person listening applies the filter themselves. This is great for effects that depend on the context of the listener, like the player being behind a wall for you, or under water. Essentially your local client sees someone else in some situation and needs a filter reacting to that.

{% hint style="warning" %}
Receiver filters are sent over the network, so any filter you use at the Receiver level has to be in the [Network Assets](../../systems-and-modules/network-manager/network-assets.md) on your NetworkManager. Sender filters never leave the machine of the speaker, so those don't need to be.
{% endhint %}

## Built-in filters

PurrVoice comes with an asset for each of these in its `Filters` folder. If you want more, you can create them under **Create → PurrNet → Voice Chat → Filters**.

| Filter | What it does | Settings | Strength |
| --- | --- | --- | --- |
| RNNoise Suppression | Removes background noise like fans, keyboards and hum, using a neural network. | VAD Threshold. At 0 it only removes noise, higher values also silence anything that doesn't sound like speech. | Blends between the original and the cleaned up voice. |
| Noise Filter | A noise gate. Silences the microphone when it's below a certain volume. | Noise Gate Threshold (in dB), Gate Attack Time, Gate Release Time. | Scales the volume that gets through when the gate is open, so keep this at 1. |
| Pitch Shift Filter | Makes the voice higher or lower. | Semitones, from -12 to 12. | Scales the pitch shift. |
| Low Pass Filter | Cuts out the high frequencies, which makes the voice sound muffled. | Cutoff frequency. | At 0 it does nothing, at 1 it uses the full cutoff. |
| Ducking Filter | Lowers your microphone while you're hearing other players, which helps with echo for people using speakers. | Ducking Amount, Attack Time, Release Time, Threshold (in dB). | Scales how much it lowers the volume. |

RNNoise and ducking should go on the Sender level, while the low pass filter is a good fit for the Receiver level, for things like walls between players.

{% hint style="info" %}
RNNoise uses a native library, which is included for Windows, macOS and Linux. On other platforms it just leaves the audio as is, and gives you a warning about it.
{% endhint %}

## Filter strength

What the strength of a filter "means" is up to each filter, so it can be a good idea to play around with it and see what it does. Generally, it's how much of the effect is applied to the voice.

The strength is not synced when you change it, and this is on purpose. Only the one applying the filter cares about the strength, so this saves us data, and it means each listener can have their own strength for a receiver filter.

Changing the strength through code is simple:

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer;
[SerializeField] private PurrAudioFilter _muffleFilter;

private void SetMuffle(float strength)
{
    // Filter reference/index, new strength
    _voicePlayer.SetFilterStrength(_muffleFilter, strength);
}
```

### Muffling voices behind walls

Here's an example of how you could use this. Add a Low Pass Filter to your player prefab at the Receiver level with a strength of 0. Then each client checks whether there's a wall between them and the player talking, and sets the strength for themselves:

```csharp
using PurrNet.Voice;
using UnityEngine;

public class VoiceOcclusion : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private PurrAudioFilter _lowPass;
    [SerializeField] private LayerMask _walls;

    private Transform _listener;

    private void Update()
    {
        if (_voicePlayer.isLocalVoiceOwner)
            return;

        if (!_listener)
        {
            var audioListener = FindFirstObjectByType<AudioListener>();
            if (!audioListener)
                return;
            _listener = audioListener.transform;
        }

        bool blocked = Physics.Linecast(_listener.position, transform.position, _walls);
        _voicePlayer.SetFilterStrength(_lowPass, blocked ? 1f : 0f);
    }
}
```

## Adding filters at runtime

You can add and remove filters on the fly. It's a very lightweight thing to do. Here's a simple example:

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer;
[SerializeField] private PurrAudioFilter _robotFilter;

private void ApplyFilter()
{
    // Filter, level, initial strength
    _voicePlayer.AddFilter(_robotFilter, FilterLevel.Sender, 1f);
}

private void RemoveFilter()
{
    // This can be both a direct filter reference or an index of the filter
    _voicePlayer.RemoveFilter(_robotFilter);
}
```

Sender filters only run for the player who owns the voice player, so that's where you'd add them. They aren't synced, as nobody else needs them.

Receiver filters are synced. When you add or remove one, it goes through the server to everyone, and players joining later get the current list as well. The strength you add it with is synced along with it, but any changes after that with `SetFilterStrength` are not.

Only the [controller](../../terminology/controller.md) can add or remove receiver filters. By default that's the server, but if you enable **Owner Auth** in the Audio Filters section, the owner can do it too.

The server also checks any receiver filter changes coming from a client. It won't accept anything that isn't a proper filter asset, a strength outside of 0 to 1, or more than 16 receiver filters on one voice player. `AddFilter` checks this on your end first, and gives you an error instead of adding a filter the server wouldn't accept.

## Making your own filter

A filter is made of two classes. A `PurrAudioFilter`, which is the asset holding your settings, and a `FilterInstance`, which does the actual work on the audio. Every voice player gets its own instance, so you can safely keep state in it.

Here's a simple bitcrusher as an example:

```csharp
using System;
using PurrNet.Voice;
using UnityEngine;

[CreateAssetMenu(menuName = "Voice Filters/Bitcrusher")]
public class BitcrusherFilter : PurrAudioFilter
{
    [Range(1, 16)] public int bits = 6;

    public override FilterInstance CreateInstance() => new BitcrusherInstance(this);
}

public class BitcrusherInstance : FilterInstance
{
    private readonly BitcrusherFilter _settings;

    public BitcrusherInstance(BitcrusherFilter settings) => _settings = settings;

    public override void Process(ArraySegment<float> samples, int frequency, float strength)
    {
        float steps = Mathf.Pow(2, _settings.bits);
        int end = samples.Offset + samples.Count;

        for (int i = samples.Offset; i < end; i++)
        {
            float crushed = Mathf.Round(samples.Array[i] * steps) / steps;
            samples.Array[i] = Mathf.Lerp(samples.Array[i], crushed, strength);
        }
    }
}
```

The audio is mono, as floats between -1 and 1, and you change it directly in the array. `frequency` is the sample rate of the audio you're given.

Keep in mind that `Process` usually runs on a separate thread, so don't call any Unity API from it that has to run on the main thread. If your filter holds on to native memory or anything like that, override `Dispose` to clean it up. It's called when the filter is removed or the voice player is destroyed.

If your effect works one sample at a time, you can also override `SupportsPerSampleProcessing` to return true and implement `Process(ref float sample, int frequency, float strength)` instead.

And just like the built-in ones, remember to add your filter to the Network Assets if you want to use it at the Receiver level.
