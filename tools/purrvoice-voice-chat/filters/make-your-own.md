---
description: Write a PurrVoice filter in C# that changes the audio samples of a voice.
---

# Make your own filter

A filter is two classes: a `PurrAudioFilter`, the asset with your settings, and a `FilterInstance`, which changes the audio. Every voice player has its own instance, so you can keep state in it.

This one is a bitcrusher:

```csharp
using System;
using PurrNet.Voice;
using UnityEngine;

[CreateAssetMenu(menuName = "Voice Filters/Bitcrusher")]
public class BitcrusherFilter : PurrAudioFilter
{
    [Range(1, 16)] public int bits = 6;

    public override FilterInstance CreateInstance() =>
        new BitcrusherInstance(this);
}

public class BitcrusherInstance : FilterInstance
{
    private readonly BitcrusherFilter _settings;

    public BitcrusherInstance(BitcrusherFilter settings) =>
        _settings = settings;

    public override void Process(ArraySegment<float> samples,
        int frequency, float strength)
    {
        float steps = Mathf.Pow(2, _settings.bits);
        int end = samples.Offset + samples.Count;

        for (int i = samples.Offset; i < end; i++)
        {
            float sample = samples.Array[i];
            float crushed = Mathf.Round(sample * steps) / steps;
            samples.Array[i] = Mathf.Lerp(sample, crushed, strength);
        }
    }
}
```

Create the asset, then add it to the **Audio Filters** list like any other filter.

## Good to know

* **The samples** are mono, between -1 and 1. Change them right in the array. `frequency` is their sample rate.
* **Threads.** `Process` usually runs on another thread, so don't use Unity objects in it.
* **Cleaning up.** Override `Dispose` if your filter holds native memory.
* **One sample at a time.** If that's all your effect needs, return true from `SupportsPerSampleProcessing` and override `Process(ref float sample, int frequency, float strength)`.
* **Receiver level.** Add your asset to the [Network Assets](../../../systems-and-modules/network-manager/network-assets.md) to use it there.

## Next

* [Filters](../filters.md): add your filter to a player, and change it while playing.
