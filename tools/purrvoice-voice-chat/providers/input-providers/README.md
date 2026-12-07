# Input Providers

The input provider records the microphone of whoever owns the `PurrVoicePlayer`. For everyone else's copy of the player, it isn't used.

| Provider | Records with | Platforms | When to use it |
| --- | --- | --- | --- |
| [Default Input Provider](default-input-provider.md) | Unity's `Microphone` | All, including WebGL | When you use Unity's audio. This is the one to go with in most cases. |
| [Native Input Provider](native-input-provider.md) | A native library that comes with PurrVoice | Windows, macOS, Linux | When you want device ids that don't change, or don't want to go through Unity's `Microphone`. |
| [FMOD Input Provider](fmod-input-provider.md) | FMOD | Wherever FMOD runs | When you use FMOD, especially if Unity's audio is disabled. |

They each have their own list of devices. You can read how to switch between them on the [Microphone Input](../../microphone-input.md) page.
