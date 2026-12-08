# FMOD Output Provider

The FMOD Output Provider plays the voice through FMOD instead of a Unity Audio Source. If your project uses FMOD, use this instead of the Audio Source Voice Provider.

{% hint style="info" %}
This needs the [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`) in your project. See [FMOD and Wwise](../#fmod-and-wwise).
{% endhint %}

## Settings

| Setting | Effect |
| --- | --- |
| Channel Priority | The FMOD channel priority, from 0 (highest, never culled) to 256 (lowest). Default is 0, so voice doesn't get cut off when lots of other sounds are playing. |
| Decode Buffer Ms *(locked)* | FMOD's internal buffer, from 20 to 500 ms. Default is 100. Raise it if you hear clicking. |
| Pre Buffer Ms *(locked)* | How much audio to buffer before it starts playing, from 50 to 1000 ms. Default is 200. |
| Volume | The volume, from 0 to 1. |
| Spatialize | Whether the voice should be positioned in 3D. On by default. |
| Tracking Transform | The transform the voice plays from. If empty, it uses its own object. |
| Min Distance | Within this distance the voice is at full volume. Default is 5. |
| Max Distance | Past this distance the voice stops getting quieter. Default is 55. |
| Rolloff Mode | How the voice fades over distance. Can be `Inverse`, `Linear`, `LinearSquared` or `InverseTapered` (default). |

When Spatialize is on, the position is relative to FMOD's listener, so you'll want something like a `StudioListener` on your camera.

All the settings that aren't locked can also be changed at runtime, with `channelPriority`, `volume`, `spatialize`, `trackingTransform`, `minDistance`, `maxDistance` and `rolloffMode`. For example, to make someone sound like they're on a radio:

```csharp
using PurrNet.Voice.FMODIntegration;
using UnityEngine;

public class RadioVoice : MonoBehaviour
{
    [SerializeField] private FMODOutputProvider _output;

    public void SetOnRadio(bool onRadio)
    {
        _output.spatialize = !onRadio;
    }
}
```

If Unity's audio is disabled in your project, use it together with the [FMOD Input Provider](../input-providers/fmod-input-provider.md).
