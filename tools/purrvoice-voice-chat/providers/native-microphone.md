---
description: Record with PurrVoice's native library on Windows, macOS and Linux, and remember a player's microphone by its id.
---

# Native microphone input

The `NativeInputProvider` records through a native library instead of Unity's `Microphone`. Its microphones have an id, so a saved choice still finds the right one, even if two have the same name. It works on Windows, macOS and Linux.

## Pick a microphone and remember it

```csharp
using PurrNet.Voice;
using UnityEngine;

public class NativeMicrophonePicker : MonoBehaviour
{
    [SerializeField] private NativeInputProvider _input;

    private void Start() =>
        _input.deviceId = PlayerPrefs.GetString("microphone", "");

    public void LogMicrophones()
    {
        _input.RefreshDevices();
        foreach (var device in _input.availableDevices)
            Debug.Log($"{device.name} ({device.id})");
    }

    public void Pick(int index)
    {
        _input.deviceId = _input.availableDevices[index].id;
        PlayerPrefs.SetString("microphone", _input.deviceId);
    }
}
```

An empty id, or one that isn't there anymore, uses the default microphone of the system.

## Settings

| Setting | What it does |
| --- | --- |
| Device Id | The microphone to start with. Empty uses the default of the system. |
| Sample Rate | Default 48000. |
| Buffer Capacity Ms | The size of the recording buffer. Default 1000. |

## Next

* [Microphone input](../microphone-input.md): the same with Unity's microphones, on every platform.
