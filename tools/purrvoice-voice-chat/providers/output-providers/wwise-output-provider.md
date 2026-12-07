# Wwise Output Provider

The Wwise Output Provider plays a player's voice through Wwise, using an event that plays an **Audio Input** source. The voice then goes through your Wwise busses, effects, attenuation and positioning like any other Wwise sound.

{% hint style="info" %}
Needs the [Wwise Unity integration](https://www.audiokinetic.com/en/products/wwise/). Not available on WebGL. See [FMOD and Wwise support](../#fmod-and-wwise-support).
{% endhint %}

## Setup

1. In Wwise, create a Sound with the **Wwise Audio Input** source plugin, and an event that plays it. Set up attenuation and busses on it the way you want voice to sound.
2. Generate your SoundBanks and make sure the event is loaded at runtime, the same as any other Wwise event in your project.
3. Add the Wwise Output Provider to the object with your `PurrVoicePlayer`, assign it to the **Output Provider** field, and pick the event in **Audio Input Event**.

## Settings

| Setting | Description |
| --- | --- |
| **Audio Input Event** | The Wwise event that plays the Audio Input source. Required. |
| **Sample Rate** *(locked)* | Sample rate handed to Wwise. Default `48000`. |
| **Pre Buffer Ms** *(locked)* | Audio buffered before playback starts, 20 to 1000 ms. Default `250`. |
| **Buffer Capacity Ms** *(locked)* | Total space reserved for buffered audio, 250 to 5000 ms. Default `1000`. |
| **Volume** | Gain applied before the audio enters Wwise, 0 to 2. |
| **Tracking Transform** | The object the event plays on, so Wwise positions the voice there. Defaults to the provider's own object. |
| **Ensure Ak Game Obj** | Adds an `AkGameObj` to the tracked object when it's missing. On by default. |

`volume` and `trackingTransform` can also be changed at runtime.

If Wwise stops the event on its own, for example through a voice limit or virtual voice behaviour, PurrVoice posts it again so the voice keeps playing. If the event can't be posted at all, PurrVoice logs a warning and keeps retrying.
