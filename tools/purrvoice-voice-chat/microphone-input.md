# Microphone Input

You can easily see all microphone devices and change device whenever you want, which makes it simple to set up a settings menu for it. While playing, you can also see which microphone your player is using in the **Current Device** field of the `PurrVoicePlayer`.

This page is about the [Default Input Provider](providers/input-providers/default-input-provider.md). The [Native](providers/input-providers/native-input-provider.md) and [FMOD](providers/input-providers/fmod-input-provider.md) input providers have their own list of devices, which you can read about on their pages, but switching works the same way.

## Getting microphone devices

Getting the devices is easy, as we've already set up the class you need for this. You can call `AudioDevices` from any script, which holds a "read only" list of all devices:

```csharp
private IReadOnlyList<Device> GetDevices()
{
    return AudioDevices.devices;
}
```

Calling `ToString()` on a device gives you its name, if you want to show it in a dropdown or similar. There's also `AudioDevices.onDevicesChanged`, which is called whenever a microphone is plugged in or out, so you know when to update your list.

## Changing microphone

Changing microphone is just a single call to your local `PurrVoicePlayer`. This simple example will set your microphone to the first device in the list:

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer; // This should be our local player

private void MicChangeTest()
{
    _voicePlayer.ChangeMicrophone(AudioDevices.devices[0]);
}
```

Calling this on someone else's player won't do anything. And if you want to stop sending voice, [mute](muting.md) the player instead.

### Microphone dropdown example

Here's a full example of a dropdown for picking your microphone, which also updates when microphones are plugged in or out:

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

## Unplugging microphones

If the microphone you're using gets unplugged, the Default Input Provider moves over to the first microphone that's left. If there aren't any left, it'll pick one up again once one is plugged in. If you'd rather it didn't do this, you can turn off **React To Device Changes** on the provider.

## WebGL permissions

In the browser, microphones only show up once the player has allowed access to them. PurrVoice asks for this the first time `AudioDevices.devices` is read, which happens when your player spawns with the Default Input Provider. Until the player says yes, the list will be empty.

You can check whether you have access with `AudioDevices.hasPermission`, and listen for changes to it with `AudioDevices.onPermissionChanged`. To ask again, call `AudioDevices.RequestPermission()`.

Browsers often only show the permission popup after the player has clicked something on the page, so a "Join voice" button can be a good place to call `RequestPermission()`.
