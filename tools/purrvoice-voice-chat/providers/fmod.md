---
description: Record the microphone and play voices through FMOD with PurrVoice.
---

# FMOD

If your game uses FMOD, PurrVoice can record and play voices through it. You need the [FMOD for Unity](https://www.fmod.com/unity) integration. PurrVoice finds it and turns the two providers on.

## Play voices through FMOD

Next to **Output Provider** on the `PurrVoicePlayer`, click **New** and pick **FMODOutputProvider**. The voice is positioned at the player, and heard by FMOD's listener, so put a `StudioListener` on your camera.

| Setting | What it does |
| --- | --- |
| Volume | From 0 to 1. |
| Spatialize | Plays the voice in 3D. On by default. |
| Tracking Transform | Where the voice comes from. Empty uses its own object. |
| Min Distance, Max Distance | Full volume up to the first, no quieter past the second. Default 5 and 55. |
| Rolloff Mode | How the voice fades in between. Default `InverseTapered`. |
| Channel Priority | From 0, never cut off, to 256. Default 0. |
| Pre Buffer Ms | How much audio is kept ready before it plays, from 50 to 1000. Default 200. Higher helps on bad connections and adds delay. |
| Decode Buffer Ms | FMOD's own buffer, from 20 to 500. Default 100. Raise it if voices click. |

All but the two buffers can change while the game runs. This makes a player sound like they're on the radio, equally loud everywhere:

```csharp
using PurrNet.Voice.FMODIntegration;
using UnityEngine;

public class RadioVoice : MonoBehaviour
{
    [SerializeField] private FMODOutputProvider _output;

    public void SetOnRadio(bool onRadio) =>
        _output.spatialize = !onRadio;
}
```

## Record with FMOD

If Unity's audio is disabled in your project, Unity can't record either. Next to **Input Provider**, click **New** and pick **FMODInputProvider**. **Driver Index** is the microphone to start with, and 0 is the default of the system.

It has its own list of microphones:

```csharp
using PurrNet.Voice;
using PurrNet.Voice.FMODIntegration;
using UnityEngine;

public class FmodMicrophonePicker : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private FMODInputProvider _input;

    public void Pick(int index)
    {
        _input.RefreshDevices();
        _voicePlayer.ChangeMicrophone(_input.availableDevices[index]);
    }
}
```

## Good to know

* **The providers aren't in the list?** Turn them on under **Tools → PurrVoice → FMOD Support**. Without FMOD in the project, they don't compile.

## Next

* [Audio inputs and outputs](README.md): the other providers.
* [Muting, volume & deafen](../muting.md): the same with every provider.
