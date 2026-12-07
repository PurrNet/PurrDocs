# Audio Source Voice Provider

The Audio Source Voice Provider plays a player's voice through a regular Unity `AudioSource`. Add it to the object with your `PurrVoicePlayer`, assign it to the **Output Provider** field, and give it an AudioSource.

PurrVoice manages the AudioSource's clip, looping and playback. Everything else is yours to set, so the voice behaves like any other sound in your game:

* **Spatial Blend** `1` for positional voice, `0` for voice that sounds the same everywhere.
* **Min/Max Distance** and the rolloff curve for how far voices carry.
* An **Output** mixer group to route voice through your own mixer, with its own volume slider and effects.
* Unity audio effects, like a reverb zone or an Audio Low Pass Filter component, apply as usual.

## Settings

| Setting | Description |
| --- | --- |
| **Audio Source** *(locked)* | The AudioSource to play from. Can also be set at runtime with `SetAudioSource`. |
| **Pre Buffer Seconds** *(locked)* | Audio buffered before playback starts, 0.05 to 1 seconds. Default `0.2`. Higher values prevent dropouts on unstable connections but add delay. |
| **Buffer Capacity Seconds** *(locked)* | Total space reserved for buffered audio, 0.5 to 5 seconds. Default `1`. Must be larger than the pre-buffer. Only affects memory. |

## Changing the AudioSource at runtime

```csharp
[SerializeField] private AudioSourceVoiceProvider _output;
[SerializeField] private AudioSource _radioSource;

private void PlayFromRadio()
{
    _output.SetAudioSource(_radioSource);
}
```
