# Native Input Provider

The Native Input Provider records the microphone through a native library that comes with PurrVoice (built on [miniaudio](https://miniaud.io/)), so it doesn't go through Unity's `Microphone` at all. It works on Windows, macOS and Linux. For any other platform, use the [Default Input Provider](default-input-provider.md).

One nice thing about it is that devices have an id that stays the same, rather than going by their name. So if you save which microphone a player picked, it'll keep pointing to the right one, even if two microphones happen to have the same name.

## Settings

| Setting | Effect |
| --- | --- |
| Device Id | The id of the microphone to use. Leave it empty to use the system default. |
| Sample Rate | The sample rate to record at. Default is 48000. |
| Buffer Capacity Ms | How big the recording buffer is, in milliseconds. Default is 1000. |

## Getting and switching devices

The provider has its own list of devices in `availableDevices`, each with a `name` and an `id`. You can update the list with `RefreshDevices()`.

```csharp
using PurrNet.Voice;
using UnityEngine;

public class NativeMicPicker : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private NativeInputProvider _nativeInput;

    public void ListDevices()
    {
        _nativeInput.RefreshDevices();
        foreach (var device in _nativeInput.availableDevices)
            Debug.Log($"{device.name} ({device.id})");
    }

    public void UseDevice(int index)
    {
        _voicePlayer.ChangeMicrophone(_nativeInput.availableDevices[index]);
    }
}
```

You can also just set the `deviceId`, for example to load the microphone a player picked last time. The voice player will follow along.

```csharp
_nativeInput.deviceId = PlayerPrefs.GetString("mic", "");
```

If no device has that id, it'll use the system default instead.
