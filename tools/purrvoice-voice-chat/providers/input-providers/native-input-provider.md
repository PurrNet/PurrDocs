# Native Input Provider

The Native Input Provider captures audio through a native library that ships with PurrVoice (built on [miniaudio](https://miniaud.io/)), without going through Unity's `Microphone` class.

It's available on **Windows, macOS and Linux**. On other platforms, use the [Default Input Provider](default-input-provider.md).

Devices are identified by a persistent native id rather than a display name, so a saved microphone choice keeps pointing at the same device even if names change or two devices share one.

## Settings

| Setting | Description |
| --- | --- |
| **Device Id** | Native id of the microphone to use. Leave empty to use the system default. |
| **Sample Rate** | Capture rate requested from the device. Default `48000`. |
| **Buffer Capacity Ms** | Size of the native capture buffer in milliseconds. Default `1000`. |

## Listing and switching devices

The provider has its own device list, `availableDevices`, made of `NativeInputDevice` entries with a `name` and an `id`. Call `RefreshDevices()` to update it.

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

You can also set `deviceId` directly, for example to restore a saved choice. The provider switches device and the voice player follows:

```csharp
_nativeInput.deviceId = PlayerPrefs.GetString("mic", "");
```

If the id doesn't match any device, the system default is used instead.
