---
description: Write your own PurrVoice input or output provider to record or play voices another way.
---

# Make your own provider

Record from somewhere else than a microphone, or play voices through another audio engine. A class that inherits from `InputProvider` or `OutputProvider` shows up in the **New** menu of the `PurrVoicePlayer`.

## An input

An input provider holds an `IAudioInputSource`: something that starts, stops, and calls `onSampleReady` with mono samples between -1 and 1. This one plays an audio clip as the voice of the player, for bots or tests:

```csharp
using System;
using System.Collections;
using PurrNet.Voice;
using UnityEngine;

public class ClipInputProvider : InputProvider, IAudioInputSource
{
    [SerializeField] private AudioClip _clip; // mono, Decompress On Load

    public override IAudioInputSource input => this;
    public override event Action onDeviceChanged;
    public event Action<ArraySegment<float>> onSampleReady;

    public int frequency => _clip.frequency;
    public bool isRecording { get; private set; }

    StartDeviceResult IAudioInputSource.Start()
    {
        StopAllCoroutines();
        StartCoroutine(Play());
        isRecording = true;
        return StartDeviceResult.Success;
    }

    void IAudioInputSource.Stop()
    {
        isRecording = false;
        StopAllCoroutines();
    }

    private IEnumerator Play()
    {
        var samples = new float[_clip.samples];
        _clip.GetData(samples, 0);
        float time = 0;
        int sent = 0;

        while (sent < samples.Length)
        {
            time += Time.deltaTime;
            int end = Mathf.Min((int)(time * frequency), samples.Length);
            onSampleReady?.Invoke(
                new ArraySegment<float>(samples, sent, end - sent));
            sent = end;
            yield return null;
        }
    }
}
```

If your input can switch between devices, override `ChangeInput` and call `onDeviceChanged` after the switch. `Init` and `Cleanup` run when the voice player starts and stops.

## An output

An output provider creates an `IVoiceOutput` in its `Init`, which gets the audio to play and a delegate that runs the filters. Start from a copy of one that is close to yours: `AudioSourceVoiceProvider` for Unity's audio, or the FMOD and Wwise ones for another engine.

## Next

* [Audio inputs and outputs](README.md): the providers that come with PurrVoice.
