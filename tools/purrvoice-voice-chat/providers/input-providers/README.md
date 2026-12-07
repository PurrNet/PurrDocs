# Input Providers

An input provider captures microphone audio on the machine that owns the `PurrVoicePlayer`. Remote copies of the player don't use it.

| Provider | Captures with | Platforms | Use it when |
| --- | --- | --- | --- |
| [Default Input Provider](default-input-provider.md) | Unity's `Microphone` | All, including WebGL | You use Unity's audio. The default choice. |
| [Native Input Provider](native-input-provider.md) | A bundled native library (miniaudio) | Windows, macOS, Linux | You want stable device ids, or to capture without Unity's `Microphone`. |
| [FMOD Input Provider](fmod-input-provider.md) | FMOD's recording API | Wherever FMOD runs | Your project uses FMOD, especially with Unity's audio disabled. |

Each provider has its own device list. See [Microphone Input](../../microphone-input.md) for listing and switching devices with each of them.
