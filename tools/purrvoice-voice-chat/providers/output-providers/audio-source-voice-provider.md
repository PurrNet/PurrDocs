# Audio Source Voice Provider

The Audio Source Voice Provider is the simplest way to play back voice, using a normal Unity Audio Source. Simply add it to the Output Provider field, give it your Audio Source, and that's it!

PurrVoice takes care of the clip and playing it, and the rest is up to you. This means you can set up the Audio Source just like you would for any other sound. Set the Spatial Blend to 1 for positional voice, change the distance and rolloff to decide how far voices carry, give it a mixer group, or add audio effects to it. There shouldn't be any limitations in that regard.

## Settings

| Setting | Effect |
| --- | --- |
| Audio Source *(locked)* | The Audio Source to play from. You can also change it at runtime with `SetAudioSource`. |
| Pre Buffer Seconds *(locked)* | How much audio to buffer before it starts playing, from 0.05 to 1 second. Default is 0.2. Higher means fewer hiccups on bad connections, but more delay. |
| Buffer Capacity Seconds *(locked)* | How much room there is for buffered audio, from 0.5 to 5 seconds. Default is 1. Has to be bigger than the pre buffer, and only affects memory. |

## Changing the Audio Source at runtime

```csharp
[SerializeField] private AudioSourceVoiceProvider _output;
[SerializeField] private AudioSource _radioSource;

private void PlayFromRadio()
{
    _output.SetAudioSource(_radioSource);
}
```
