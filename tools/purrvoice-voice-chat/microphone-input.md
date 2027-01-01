---
description: List the microphones, let players pick one in your settings menu, and ask for permission in the browser with PurrVoice.
---

# Microphone input

PurrVoice records the first microphone it finds. Here you let players pick another one in your settings menu.

This page is about the `DefaultInputProvider`. The [native](providers/native-microphone.md) and [FMOD](providers/fmod.md#record-with-fmod) inputs have their own list of devices.

## Let players pick a microphone

`AudioDevices.devices` lists the microphones, and `ChangeMicrophone` on your own player switches to one:

```csharp
using System.Linq;
using PurrNet.Voice;
using TMPro;
using UnityEngine;

public class MicrophoneDropdown : MonoBehaviour
{
    [SerializeField] private TMP_Dropdown _dropdown;

    private PurrVoicePlayer _myVoice;

    public void SetLocalPlayer(PurrVoicePlayer myVoice) => _myVoice = myVoice;

    private void OnEnable()
    {
        AudioDevices.onDevicesChanged += Refresh;
        _dropdown.onValueChanged.AddListener(Pick);
        Refresh();
    }

    private void OnDisable()
    {
        AudioDevices.onDevicesChanged -= Refresh;
        _dropdown.onValueChanged.RemoveListener(Pick);
    }

    private void Refresh()
    {
        _dropdown.ClearOptions();
        _dropdown.AddOptions(
            AudioDevices.devices.Select(d => d.ToString()).ToList());
    }

    private void Pick(int index)
    {
        if (_myVoice && index < AudioDevices.devices.Count)
            _myVoice.ChangeMicrophone(AudioDevices.devices[index]);
    }
}
```

`ToString()` on a device is its name. `onDevicesChanged` runs when a microphone is plugged in or unplugged.

## Ask for the microphone in the browser

In a WebGL build, the list stays empty until the player allows the microphone. PurrVoice asks when your player spawns, but many browsers only show the question after a click. A "Join voice" button is a good place to ask again:

```csharp
public void OnJoinVoiceClicked()
{
    if (!AudioDevices.hasPermission)
        AudioDevices.RequestPermission();
}
```

`AudioDevices.onPermissionChanged` tells you when the player answers.

## Good to know

* **Unplugging.** If the microphone in use is unplugged, PurrVoice switches to the first one left. To stop that, turn off **React To Device Changes** on the `DefaultInputProvider`.
* **Only your own player.** `ChangeMicrophone` does nothing on someone else's player. To stop sending your voice, [mute](muting.md) your player instead.

## Next

* [Getting started](getting-started.md#test-your-microphone-alone): a microphone test with local playback.
* [Native microphone input](providers/native-microphone.md): remember a player's microphone by its id.
