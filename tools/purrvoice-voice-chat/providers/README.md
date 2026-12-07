# Providers

PurrVoice uses providers to decide where audio comes from and where it goes. Each `PurrVoicePlayer` needs one of each:

* An **input provider** reads the microphone on the machine that owns the player.
* An **output provider** plays the player's voice on everyone else's machine.

Providers are components. Add them to the same object as the `PurrVoicePlayer` (the **New** button next to each field does this for you) and assign them in the inspector.

## Which ones to use

| Your project uses | Input provider | Output provider |
| --- | --- | --- |
| Unity's built-in audio | [Default Input Provider](input-providers/default-input-provider.md) | [Audio Source Voice Provider](output-providers/audio-source-voice-provider.md) |
| FMOD | [FMOD Input Provider](input-providers/fmod-input-provider.md) | [FMOD Output Provider](output-providers/fmod-output-provider.md) |
| Wwise | [Default Input Provider](input-providers/default-input-provider.md) or [Native Input Provider](input-providers/native-input-provider.md) | [Wwise Output Provider](output-providers/wwise-output-provider.md) |

If you're not sure, go with the Default Input Provider and the Audio Source Voice Provider. They work on every platform.

The input and output sides are independent, so you can mix them, for example the Native Input Provider for capture with AudioSource playback.

## Local playback needs its own output

[Local playback](../getting-started.md#hearing-yourself) plays your own voice back to you. Each output provider holds the playback state for one stream, so local playback needs a second output provider component, separate from the main one. The `PurrVoicePlayer` refuses the same component in both fields. Two components of the same type are fine.

## FMOD and Wwise support

The FMOD and Wwise providers live in their own assemblies that only compile when the matching integration is installed, guarded by the `PURRVOICE_FMOD` and `PURRVOICE_WWISE` scripting defines. PurrVoice adds and removes these defines for you when it detects FMOD or Wwise in the project.

If you need to set them by hand, toggle **Tools → PurrVoice → FMOD Support** and **Tools → PurrVoice → Wwise Support**. Only enable a define when the integration is actually installed, otherwise the integration scripts won't compile.

## Writing your own provider

To capture or play audio some other way, inherit from `InputProvider` or `OutputProvider`. Your provider shows up in the **New** menu automatically.

An input provider exposes an `IAudioInputSource`, which reports its sample rate, starts and stops recording, and raises `onSampleReady` with mono float samples:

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
        // Create or pick your IAudioInputSource here.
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

An output provider creates an `IVoiceOutput` in `Init`, which is handed the audio source to play, the delegate that runs the filters, and the filter levels to run. The shipped providers are the best reference: `AudioSourceVoiceProvider` for Unity audio, and the FMOD and Wwise providers for playing through another audio engine.
