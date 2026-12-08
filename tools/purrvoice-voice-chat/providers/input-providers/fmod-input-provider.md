# FMOD Input Provider

The FMOD Input Provider records the microphone through FMOD. If your project uses FMOD, and especially if you've disabled Unity's audio, this is the one you want, since the Default Input Provider relies on Unity's `Microphone`.

{% hint style="info" %}
This needs the [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`) in your project. See [FMOD and Wwise](../#fmod-and-wwise).
{% endhint %}

## Settings

| Setting | Effect |
| --- | --- |
| Driver Index | Which FMOD recording device to start with. 0 is the system default. |

## Getting and switching devices

The FMOD recording devices are in `availableDevices`, and you can update the list with `RefreshDevices()`. To switch, pass one of them to `ChangeMicrophone`:

```csharp
using PurrNet.Voice;
using PurrNet.Voice.FMODIntegration;
using UnityEngine;

public class FmodMicPicker : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private FMODInputProvider _fmodInput;

    public void UseDevice(int index)
    {
        _fmodInput.RefreshDevices();
        _voicePlayer.ChangeMicrophone(_fmodInput.availableDevices[index]);
    }
}
```

Keep in mind it only accepts its own FMOD devices, so the devices from `AudioDevices.devices` won't work here.

If you want to keep voice entirely in FMOD, use it together with the [FMOD Output Provider](../output-providers/fmod-output-provider.md).
