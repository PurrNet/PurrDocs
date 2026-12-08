# Default Input Provider

The Default Input Provider uses Unity's own microphone handling for the voice chat, and works on all platforms, including WebGL. All you have to do is add it to the Input Provider field of the `PurrVoicePlayer` and you're good to go.

It starts out with the first microphone in [`AudioDevices.devices`](../../microphone-input.md), which is the list Unity gives us.

## Settings

| Setting | Effect |
| --- | --- |
| React To Device Changes | On by default. When a microphone is plugged in or out, the voice player reacts to it, and if your current microphone is unplugged, it moves over to the first one left. Turn it off if you want it to stick with the current microphone no matter what. |

## Switching microphone

To switch, give `ChangeMicrophone` on your own player any of the devices from `AudioDevices.devices`:

```csharp
_voicePlayer.ChangeMicrophone(AudioDevices.devices[1]);
```

There's a full example of a microphone dropdown on the [Microphone Input](../../microphone-input.md) page.

## WebGL

In the browser, microphones only show up after the player has given permission. PurrVoice asks for this the first time the device list is read, and until then the list will be empty. You can read more about this [here](../../microphone-input.md#webgl-permissions).
