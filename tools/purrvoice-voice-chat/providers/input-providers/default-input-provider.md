# Default Input Provider

The Default Input Provider captures audio through Unity's `Microphone` API. It works on every platform PurrVoice supports, WebGL included, where it uses a bundled browser microphone plugin instead.

Add it to the object with your `PurrVoicePlayer` and assign it to the **Input Provider** field. It starts with the first microphone in [`AudioDevices.devices`](../../microphone-input.md), the list Unity reports.

## Settings

| Setting | Description |
| --- | --- |
| **React To Device Changes** | On by default. When a microphone is plugged in or out, the voice player picks up the change, and if the microphone in use disappears it falls back to the first one left. Turn it off to keep the current device no matter what. |

## Switching microphones

Pass any `Device` from `AudioDevices.devices` to `ChangeMicrophone` on your own player:

```csharp
_voicePlayer.ChangeMicrophone(AudioDevices.devices[1]);
```

See [Microphone Input](../../microphone-input.md) for a full device picker.

## WebGL

Browsers only reveal microphones once the player grants permission. PurrVoice asks the first time the device list is read, and the list stays empty until permission is granted. See [Microphone Input](../../microphone-input.md#webgl-permissions).
