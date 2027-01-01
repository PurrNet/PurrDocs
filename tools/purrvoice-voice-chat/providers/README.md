---
description: Choose what records the microphone and what plays the voices in PurrVoice, with Unity audio, FMOD or Wwise.
---

# Audio inputs and outputs

Every `PurrVoicePlayer` has an **Input Provider** that records its owner and an **Output Provider** that plays the voice for everyone else. If your game uses Unity's audio, keep the two from [Getting started](../getting-started.md) and skip this page.

## Which ones to use

| Your game uses | Input provider | Output provider |
| --- | --- | --- |
| Unity's audio | `DefaultInputProvider` | `AudioSourceVoiceProvider` |
| [FMOD](fmod.md) | `FMODInputProvider` | `FMODOutputProvider` |
| [Wwise](wwise.md) | `DefaultInputProvider` | `WwiseOutputProvider` |

Click **New** next to a field to add a provider and assign it. You can combine any input with any output.

There are two more for special cases:

* [Several speakers](several-speakers.md): play one voice from many places, like a walkie-talkie or speakers in a map.
* [Native microphone input](native-microphone.md): remember a player's microphone by its id, on Windows, macOS and Linux.

## Settings of the Audio Source output

| Setting | What it does |
| --- | --- |
| Audio Source | Where the voice plays from. |
| Pre Buffer Seconds | How much audio is kept ready before it plays, from 0.05 to 1. Default 0.2. Higher helps on bad connections and adds delay. |
| Buffer Capacity Seconds | The room for that audio, from 0.5 to 5. Default 1. |

To play the voice from another `AudioSource` while the game runs:

```csharp
public void TalkThroughRadio(AudioSource radio)
{
    _output.SetAudioSource(radio);
}
```

`_output` is the `AudioSourceVoiceProvider` of the player.

## Good to know

* **One output per voice.** [Local playback](../getting-started.md#test-your-microphone-alone) needs a second output provider.
* **Muting and volume** work the same with every output. See [Muting, volume & deafen](../muting.md).

## Next

* [Microphone input](../microphone-input.md): let players pick their microphone.
* [Make your own provider](make-your-own.md): record or play audio some other way.
