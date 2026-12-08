# Providers

PurrVoice uses providers to decide where the audio comes from and where it's played. This makes it easy to use, but also lets you swap things out if you use something like FMOD or Wwise. Every `PurrVoicePlayer` needs both an input provider, which records the microphone of the owner, and an output provider, which plays the voice for everyone else.

Providers are just components. You add them next to your `PurrVoicePlayer` and assign them in the inspector. The **New** button next to each field does this for you.

## Which ones should I use?

| Your project uses | Input provider | Output provider |
| --- | --- | --- |
| Unity's audio | [Default Input Provider](input-providers/default-input-provider.md) | [Audio Source Voice Provider](output-providers/audio-source-voice-provider.md) |
| FMOD | [FMOD Input Provider](input-providers/fmod-input-provider.md) | [FMOD Output Provider](output-providers/fmod-output-provider.md) |
| Wwise | [Default Input Provider](input-providers/default-input-provider.md) or [Native Input Provider](input-providers/native-input-provider.md) | [Wwise Output Provider](output-providers/wwise-output-provider.md) |

If you're unsure, go with the Default Input Provider and the Audio Source Voice Provider, as those work on every platform. You can also mix and match however you like, since the input and output don't depend on each other.

## Local playback

If you want to use [local playback](../getting-started.md#hearing-yourself), you'll need a second output provider for it. This is because an output provider handles playback for one stream only, so the local and non-local playback can't share one. The `PurrVoicePlayer` will tell you if you try to use the same one for both. Using two components of the same type is fine though.

## FMOD and Wwise

The FMOD and Wwise providers only compile when you have the FMOD or Wwise integration in your project. This is handled with the `PURRVOICE_FMOD` and `PURRVOICE_WWISE` scripting defines, which PurrVoice adds and removes for you when it finds FMOD or Wwise.

If you ever need to toggle them yourself, you can do so under **Tools → PurrVoice → FMOD Support** and **Tools → PurrVoice → Wwise Support**. Just make sure you actually have the integration installed, otherwise the scripts won't compile.

## Making your own provider

If you want to record or play audio in some other way, you can make your own provider by inheriting from `InputProvider` or `OutputProvider`. It'll show up in the **New** menu by itself.

An input provider gives the voice player an `IAudioInputSource`. That's what reports the sample rate, starts and stops recording, and calls `onSampleReady` with the samples (mono floats). Here's the basic shape of one:

```csharp
using System;
using PurrNet.Voice;

public class MyInputProvider : InputProvider
{
    private IAudioInputSource _input;

    public override IAudioInputSource input => _input;
    public override event Action onDeviceChanged;

    public override void Init(PurrVoicePlayer purrVoicePlayer)
    {
        // Set up your IAudioInputSource here
    }

    public override void Cleanup()
    {
        _input?.Stop();
    }

    public override void ChangeInput(IAudioInputSource newInput)
    {
        if (_input == newInput)
            return;

        Cleanup();
        _input = newInput;
        onDeviceChanged?.Invoke();
    }
}
```

An output provider creates an `IVoiceOutput` in its `Init`, where it gets the audio to play, the delegate that runs the filters and which filter levels to run. The easiest way to get going is to look at the providers that come with PurrVoice. The `AudioSourceVoiceProvider` is a good one for Unity audio, and the FMOD and Wwise ones show how to play through another audio engine.
