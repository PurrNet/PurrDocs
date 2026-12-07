# FMOD Input Provider

The FMOD Input Provider captures microphone audio through FMOD's recording API. Use it in FMOD projects, and in particular when Unity's own audio is disabled, since the Default Input Provider relies on Unity's `Microphone`.

{% hint style="info" %}
Needs the [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`). See [FMOD and Wwise support](../#fmod-and-wwise-support).
{% endhint %}

## Settings

| Setting | Description |
| --- | --- |
| **Driver Index** | Which FMOD recording driver to start with. `0` is the system default. |

## Listing and switching devices

`availableDevices` lists the FMOD recording drivers as `FMODInputDevice` entries. Call `RefreshDevices()` to update the list, and pass an entry to `ChangeMicrophone` to switch:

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

Only `FMODInputDevice` entries are accepted. Devices from `AudioDevices.devices` belong to the Default Input Provider.

Pair it with the [FMOD Output Provider](../output-providers/fmod-output-provider.md) to keep voice entirely within FMOD.
