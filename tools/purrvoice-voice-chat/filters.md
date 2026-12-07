# Filters

Filters change the voice on its way from one player to another: removing background noise, muffling a voice behind a wall, making someone sound like a robot. They're ScriptableObject assets, so you create one, tune it in the inspector, and reuse it across prefabs.

Filters run on a worker thread by default (see **Use Threaded Filter Processing** on the [Voice Player](voice-player.md)), so they cost the main thread almost nothing.

<figure><img src="../../.gitbook/assets/image (42).png" alt="The Audio Filters list on a PurrVoicePlayer with a noise gate at Sender level and a low pass filter at Receiver level"><figcaption></figcaption></figure>

## Adding filters in the inspector

Add entries to the **Audio Filters** list on the `PurrVoicePlayer`. Each entry has:

* **Filter**: the filter asset.
* **Filter Level**: where the filter runs, **Sender** or **Receiver**.
* **Strength**: how strongly it applies, from `0` (off) to `1` (full).

Filters run in list order.

## Filter levels

**Sender** filters run on the speaker's machine, right after the microphone and before encoding. Everyone hears the result. Use them for things that should always apply to a player's voice: noise suppression, a noise gate, a voice changer.

**Receiver** filters run on each listener's machine, after the voice arrives. Each listener can give them a different strength, which makes them right for effects that depend on where the listener is: a voice behind a wall, underwater, or over a radio.

{% hint style="warning" %}
Receiver filters are sent over the network by reference, so every filter asset used at the **Receiver** level must be in your NetworkManager's [Network Assets](../../systems-and-modules/network-manager/network-assets.md). Sender filters never leave the speaker's machine and don't need to be.
{% endhint %}

## Built-in filters

PurrVoice ships a ready-made asset for each filter in its `Filters` folder. Create more with **Create → PurrNet → Voice Chat → Filters**.

| Filter | What it does | Settings | Strength |
| --- | --- | --- | --- |
| **RNNoise Suppression** | Neural network noise suppression. Removes fans, keyboard clicks and background hum while keeping speech. | **VAD Threshold**: silences audio the model thinks isn't speech. `0` only denoises, higher values cut non-speech harder. | Blend between the original and the denoised voice. |
| **Noise Filter** (noise gate) | Silences the microphone when it's below a volume threshold. | **Noise Gate Threshold** in dB, **Gate Attack Time**, **Gate Release Time**. | Scales the volume let through while the gate is open. Keep it at `1`. |
| **Pitch Shift Filter** | Raises or lowers the voice. | **Semitones**, from -12 to 12. | Scales the shift. |
| **Low Pass Filter** | Cuts high frequencies for a muffled sound. | **Cutoff** frequency. | `0` leaves the voice untouched, `1` applies the full cutoff. |
| **Ducking Filter** | Lowers your microphone while other players' voices are playing, which reduces echo for players on speakers. | **Ducking Amount**, **Attack Time**, **Release Time**, **Threshold** in dB. | Scales the ducking amount. |

The RNNoise and Ducking filters belong on the **Sender** level. The Low Pass Filter suits the **Receiver** level for occlusion effects.

{% hint style="info" %}
RNNoise uses a native library shipped for Windows, macOS and Linux. On other platforms the filter passes audio through unchanged and logs a warning once.
{% endhint %}

## Filter strength

`SetFilterStrength` changes a filter's strength on **this machine only**. Strength is not synced, which is what makes receiver filters useful: each listener sets the strength that fits their own situation, without any network traffic.

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer;
[SerializeField] private PurrAudioFilter _muffleFilter;

private void SetMuffle(float strength)
{
    _voicePlayer.SetFilterStrength(_muffleFilter, strength);
}
```

You can also pass the filter's index in the list instead of the asset.

### Example: muffling voices behind walls

Put a Low Pass Filter on the player prefab at the **Receiver** level with strength `0`. Every listener then checks whether a wall is between them and each speaker, and sets the strength locally:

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

Filters can be added and removed while the game runs:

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
    // A filter asset or an index. With an asset, the first match is removed.
    _voicePlayer.RemoveFilter(_robotFilter);
}
```

What happens depends on the level:

* **Sender** filters are local. Add them on the machine that owns the player, since that's the only place sender filters run.
* **Receiver** filters are networked. The add or remove goes through the server to every listener, and players who join later get the current list too. Only the strength you pass to `AddFilter` is sent. Later changes with `SetFilterStrength` stay local.

Only the [controller](../../terminology/controller.md) can add or remove receiver filters. By default that's the **server**. Tick **Owner Auth** in the Audio Filters section to let the owning player do it too.

The server checks every receiver filter change from a client. It rejects filters that aren't valid filter assets, strengths outside `0` to `1`, and anything beyond **16** receiver filters per voice player. `AddFilter` runs the same checks locally first and logs an error instead of applying a filter the server would refuse.

## Writing your own filter

A filter is two classes: a `PurrAudioFilter` asset that holds the settings, and a `FilterInstance` that processes the audio. Each voice player gets its own instance, so instances can keep state between calls.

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

Things to keep in mind:

* Audio is mono, as floats from `-1` to `1`, and is processed in place. `frequency` is the sample rate of the chunk.
* `Process` usually runs on a worker thread. Don't call Unity APIs that need the main thread from it, and read settings from the asset rather than from scene objects.
* Override `Dispose` if your instance holds native memory or other resources. It's called when the filter is removed or the voice player is destroyed.
* For simple per-sample effects, you can instead override `SupportsPerSampleProcessing` to return `true` and implement `Process(ref float sample, int frequency, float strength)`.
* To use your filter at the Receiver level, add its asset to Network Assets like any other receiver filter.
