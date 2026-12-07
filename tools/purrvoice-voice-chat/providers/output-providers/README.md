# Output Providers

The output provider plays a player's voice for everyone who can hear them. This is where things like the position of the voice, how far it carries and which mixer it goes through are decided.

| Provider | Plays through | When to use it |
| --- | --- | --- |
| [Audio Source Voice Provider](audio-source-voice-provider.md) | A Unity `AudioSource` | When you use Unity's audio. This is the one to go with in most cases. |
| [Multi Audio Source Voice Provider](multi-audio-source-voice-provider.md) | Multiple Unity `AudioSource`s | When the same voice should play from several places, like radios or speakers. |
| [FMOD Output Provider](fmod-output-provider.md) | FMOD | When you use FMOD. |
| [Wwise Output Provider](wwise-output-provider.md) | A Wwise event | When you use Wwise. |

All of them buffer a little bit of audio before they start playing, to smooth out the audio arriving unevenly over the network. A bigger buffer means fewer hiccups on bad connections, but also more delay. The defaults should work well for most games.

Muting, volume and deafening are all handled before the audio reaches the output, so they work the same no matter which provider you use. See [Muting, volume & deafen](../../muting.md).
