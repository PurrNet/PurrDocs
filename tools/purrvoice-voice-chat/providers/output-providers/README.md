# Output Providers

An output provider plays a player's voice on every machine that hears them. It's where the voice gets its position, volume falloff and mixing.

| Provider | Plays through | Use it when |
| --- | --- | --- |
| [Audio Source Voice Provider](audio-source-voice-provider.md) | One Unity `AudioSource` | You use Unity's audio. The default choice. |
| [Multi Audio Source Voice Provider](multi-audio-source-voice-provider.md) | Several Unity `AudioSource`s | The same voice should play from several places, such as radios or speakers. |
| [FMOD Output Provider](fmod-output-provider.md) | An FMOD channel | Your project uses FMOD. |
| [Wwise Output Provider](wwise-output-provider.md) | A Wwise Audio Input event | Your project uses Wwise. |

Every provider buffers a little audio before it starts playing to absorb network jitter. A bigger pre-buffer means fewer dropouts on bad connections and more delay. The defaults suit most games.

The player's `volume`, `muted` and the global `deafened` apply before audio reaches the output, so they work the same with every provider. See [Muting, volume & deafen](../../muting.md).
