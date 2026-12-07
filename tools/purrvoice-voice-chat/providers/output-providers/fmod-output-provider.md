# FMOD Output Provider

The FMOD Output Provider plays a player's voice through FMOD instead of a Unity AudioSource. Use it in place of the Audio Source Voice Provider in FMOD projects.

{% hint style="info" %}
Needs the [FMOD for Unity](https://www.fmod.com/unity) integration (`com.fmod.unity`). See [FMOD and Wwise support](../#fmod-and-wwise-support).
{% endhint %}

## Settings

| Setting | Description |
| --- | --- |
| **Channel Priority** | FMOD channel priority, `0` (highest, never culled) to `256` (lowest). Default `0`, so voice isn't culled when many other sounds play. |
| **Decode Buffer Ms** *(locked)* | FMOD's internal decode buffer, 20 to 500 ms. Default `100`. Raise it if you hear clicks. |
| **Pre Buffer Ms** *(locked)* | Audio buffered before playback starts, 50 to 1000 ms. Default `200`. |
| **Volume** | Playback volume, 0 to 1. |
| **Spatialize** | Positions the voice in 3D through FMOD. On by default. |
| **Tracking Transform** | The transform the voice follows in 3D. Defaults to the provider's own object. |
| **Min Distance** | Distance within which the voice plays at full volume. Default `5`. |
| **Max Distance** | Distance beyond which the voice stops getting quieter. Default `55`. |
| **Rolloff Mode** | How the voice fades with distance: `Inverse`, `Linear`, `LinearSquared` or `InverseTapered` (default). |

With **Spatialize** on, the voice is positioned relative to FMOD's listener, such as a `StudioListener` on your camera.

Everything except the locked settings can be changed at runtime through the matching properties: `channelPriority`, `volume`, `spatialize`, `trackingTransform`, `minDistance`, `maxDistance` and `rolloffMode`.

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

Pair it with the [FMOD Input Provider](../input-providers/fmod-input-provider.md) if Unity's own audio is disabled.
