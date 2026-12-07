# Microphone Input

Players can pick which microphone to use, and switch at any time while playing. While in Play Mode, the `PurrVoicePlayer` you own shows the microphone in use in its **Current Device** field.

This page covers the [Default Input Provider](providers/input-providers/default-input-provider.md). The [Native](providers/input-providers/native-input-provider.md) and [FMOD](providers/input-providers/fmod-input-provider.md) input providers have their own device lists, covered on their pages, and switching works the same way.

## Listing microphones

`AudioDevices.devices` lists the microphones Unity can see, as `Device` entries. It can be read from any script:

```csharp
using System.Collections.Generic;
using PurrNet.Voice;

private IReadOnlyList<Device> GetDevices()
{
    return AudioDevices.devices;
}
```

`device.ToString()` gives the microphone's name, for showing in a dropdown.

`AudioDevices.onDevicesChanged` is raised when a microphone is plugged in or removed, so you can refresh your settings menu.

## Changing microphone

Call `ChangeMicrophone` on **your own** `PurrVoicePlayer`. On anyone else's it does nothing.

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer; // The local player's voice player

private void UseMicrophone(int index)
{
    _voicePlayer.ChangeMicrophone(AudioDevices.devices[index]);
}
```

To stop sending voice, [mute](muting.md) the player rather than removing its microphone.

### Example: a microphone dropdown

```csharp
using System.Linq;
using PurrNet.Voice;
using TMPro;
using UnityEngine;

public class MicrophoneDropdown : MonoBehaviour
{
    [SerializeField] private TMP_Dropdown _dropdown;

    private PurrVoicePlayer _voicePlayer;

    public void SetLocalPlayer(PurrVoicePlayer voicePlayer) => _voicePlayer = voicePlayer;

    private void OnEnable()
    {
        AudioDevices.onDevicesChanged += Refresh;
        _dropdown.onValueChanged.AddListener(OnSelected);
        Refresh();
    }

    private void OnDisable()
    {
        AudioDevices.onDevicesChanged -= Refresh;
        _dropdown.onValueChanged.RemoveListener(OnSelected);
    }

    private void Refresh()
    {
        _dropdown.ClearOptions();
        _dropdown.AddOptions(AudioDevices.devices.Select(d => d.ToString()).ToList());
    }

    private void OnSelected(int index)
    {
        if (_voicePlayer && index < AudioDevices.devices.Count)
            _voicePlayer.ChangeMicrophone(AudioDevices.devices[index]);
    }
}
```

## Unplugged microphones

When the microphone in use is unplugged, the Default Input Provider switches to the first microphone left, and back to a microphone when one appears. Turn off **React To Device Changes** on the provider to keep the current choice instead.

## WebGL permissions

Browsers only list microphones after the player allows microphone access. PurrVoice asks for permission the first time `AudioDevices.devices` is read, which the Default Input Provider does when your player spawns. Until permission is granted, the list is empty.

* `AudioDevices.hasPermission` tells you whether access was granted.
* `AudioDevices.onPermissionChanged` is raised when that changes.
* `AudioDevices.RequestPermission()` asks again, for example from a button.

Browsers often only show the permission prompt after the player has interacted with the page, so a "Join voice" button is a good place to call `RequestPermission()`.
