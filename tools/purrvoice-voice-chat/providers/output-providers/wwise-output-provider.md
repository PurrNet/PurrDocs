# Wwise Output Provider

The Wwise Output Provider plays the voice through Wwise, using an event that plays an Audio Input source. This means the voice goes through your Wwise busses, effects and attenuation just like any of your other sounds.

{% hint style="info" %}
This needs the [Wwise Unity integration](https://www.audiokinetic.com/en/products/wwise/) in your project, and doesn't work on WebGL. See [FMOD and Wwise](../#fmod-and-wwise).
{% endhint %}

## Setup

1. In Wwise, create a Sound using the **Wwise Audio Input** source plugin, and an event that plays it. This is where you set up the attenuation and busses for your voice.
2. Generate your SoundBanks, and make sure the event is loaded in your game like you would with any other event.
3. Add the Wwise Output Provider next to your `PurrVoicePlayer`, assign it to the Output Provider field and pick your event in **Audio Input Event**.

## Settings

| Setting | Effect |
| --- | --- |
| Audio Input Event | The Wwise event that plays the Audio Input source. This one is required. |
| Sample Rate *(locked)* | The sample rate given to Wwise. Default is 48000. |
| Pre Buffer Ms *(locked)* | How much audio to buffer before it starts playing, from 20 to 1000 ms. Default is 250. |
| Buffer Capacity Ms *(locked)* | How much room there is for buffered audio, from 250 to 5000 ms. Default is 1000. |
| Volume | The volume before the audio goes into Wwise, from 0 to 2. |
| Tracking Transform | The object the event is played on, which is where Wwise positions the voice. If empty, it uses its own object. |
| Ensure Ak Game Obj | Adds an `AkGameObj` to the tracked object if it doesn't have one. On by default. |

You can also change `volume` and `trackingTransform` at runtime.

If Wwise stops the event by itself, for example because of a voice limit, PurrVoice will post it again so the voice keeps playing. If the event can't be posted at all, you'll get a warning, and it'll keep trying.
