---
icon: sliders
---

# Voice Player

The `PurrVoicePlayer` is the one component every voice-enabled object needs. It inherits from `NetworkIdentity`, so it has the usual PurrNet identity settings along with the voice settings below.

Fields marked *locked* can't be changed while the object is spawned. Set them on the prefab, or before spawning.

## Settings

### Audio Filters

The filters that process the voice, each with a filter asset, a **Filter Level** (Sender or Receiver) and a **Strength**. **Owner Auth** decides whether the owner may add and remove receiver filters at runtime, or only the server. See [Filters](filters.md).

| Setting | Description |
| --- | --- |
| **Pre Filter Amplification** | Linear gain applied before the filters run, 0 to 10. Use it to boost a quiet microphone. |
| **Post Filter Amplification** | Linear gain applied after the filters run, 0 to 10. |
| **Use Threaded Filter Processing** | Runs the filters (and, on the sending side, the encoding) on a worker thread instead of the main thread. On by default, and ignored on WebGL, which has no threads. |

### Speaking detection

| Setting | Description |
| --- | --- |
| **Speaking Threshold** | Peak level, 0 to 1, above which the player counts as speaking. Default `0.02`. |
| **Speaking Hold Seconds** | How long the voice must stay quiet before the player stops counting as speaking. Keeps short pauses between words from flickering. Default `0.3`. |

### Providers and codec

| Setting | Description |
| --- | --- |
| **Input Provider** *(locked)* | Where the microphone audio comes from. See [Input Providers](providers/input-providers/). |
| **Output Provider** *(locked)* | Where this player's voice is played for others. See [Output Providers](providers/output-providers/). |
| **Codec Settings** *(locked)* | How voice is encoded on the network. Use the shipped `OpusCodecSettings`. Empty sends raw audio. See [Quality & bandwidth](quality-and-bandwidth.md). |
| **Transport → Pipe** | Only shown when PurrPipes is installed. Sends voice through a network pipe instead of RPCs. See [PurrPipes](quality-and-bandwidth.md#purrpipes). |

### Playback

| Setting | Description |
| --- | --- |
| **Muted** | Mutes this player. On your own player nothing is sent, on someone else's their voice isn't played. See [Muting, volume & deafen](muting.md). |
| **Enable Local Playback** *(locked)* | Plays your own voice back to you for testing. |
| **Local Output Provider** *(locked)* | The output used for local playback. Must be a different component from the main output provider. |
| **Silence Suppression** | Stops sending packets while the speaker is quiet. On by default. See [Silence suppression](quality-and-bandwidth.md#silence-suppression). |
| **Current Device** | Read-only. The microphone in use, shown in Play Mode on the player you own. |

The inspector also shows the input and playback frequency and a live waveform while in Play Mode. For more detail, see [Debugging](debugging.md).

## Scripting

### Properties

| Member | Description |
| --- | --- |
| `muted` | Mutes this player. See [Muting](muting.md). |
| `volume` | How loud this player is heard on this machine, 0 to 2. Local only. |
| `deafened` *(static)* | Silences every other player on this machine. |
| `isSpeaking` | True while the player is speaking, based on the speaking threshold and hold time. |
| `speakingThreshold` | The threshold used by `isSpeaking`. |
| `peak` | Peak level of the latest local or received voice audio. |
| `IsSpeaking(float threshold)` | Whether the latest voice audio is above a threshold of your own choosing. |
| `isLocalVoiceOwner` | True on the machine whose microphone feeds this player. |
| `isInitialized` | True once the output and filter chain are set up. |
| `preFilterAmplification`, `postFilterAmplification` | Gain before and after the filters. |
| `silenceSuppression` | Silence suppression settings. Can be changed at runtime. |
| `useThreadedFilterProcessing` | Toggles threaded processing at runtime. |
| `isLocalPlaybackActive` | True while local playback runs. |
| `localOutputProvider` | The local playback output. Can be assigned at runtime while local playback is stopped. |
| `inputFrequency` | Sample rate of the current microphone, or `-1` without one. |
| `output` | The `IVoiceOutput` created by the output provider. |
| `audioFilters` | A copy of the current filter list. |
| `packetLossRatio` | Share of this player's voice packets lost on the way, 0 to 1. |

### Methods

| Method | Description |
| --- | --- |
| `ChangeMicrophone(IAudioInputSource mic)` | Switches to another microphone. Only works on the player you control. See [Microphone Input](microphone-input.md). |
| `AddFilter(filter, level, initialStrength)` | Adds a filter at runtime. See [Filters](filters.md#adding-filters-at-runtime). |
| `RemoveFilter(filter)` / `RemoveFilter(index)` | Removes a filter at runtime. |
| `SetFilterStrength(filter, strength)` / `SetFilterStrength(index, strength)` | Changes a filter's strength locally. |
| `StartLocalPlayback()` / `StopLocalPlayback()` | Starts or stops hearing your own voice. Needs a local output provider. |
| `DescribeState()` | One line describing the voice pipeline, handy for logs. |

### Events

| Event | Description |
| --- | --- |
| `onStartedSpeaking` | Raised on the main thread when the player starts speaking. |
| `onStoppedSpeaking` | Raised on the main thread once the player has been quiet for the hold time. |
| `onLocalSample` | Your processed microphone audio, after the sender filters, as it's sent. |
| `onReceivedSample` | Audio from this player as it's played on this machine. |
| `onInitialized` | Raised once the player is ready. Subscribing after that invokes it immediately. |

### Example: a speaking indicator

```csharp
using PurrNet.Voice;
using UnityEngine;

public class SpeakingIndicator : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private GameObject _icon;

    private void OnEnable()
    {
        _voicePlayer.onStartedSpeaking += Show;
        _voicePlayer.onStoppedSpeaking += Hide;
        _icon.SetActive(_voicePlayer.isSpeaking);
    }

    private void OnDisable()
    {
        _voicePlayer.onStartedSpeaking -= Show;
        _voicePlayer.onStoppedSpeaking -= Hide;
    }

    private void Show() => _icon.SetActive(true);
    private void Hide() => _icon.SetActive(false);
}
```

For your own player, speaking follows your microphone after the sender filters. For other players, it follows what's actually played on your machine, so a muted player, or anyone while you're deafened, never counts as speaking.

{% hint style="info" %}
With threaded processing on, `onReceivedSample` can be raised from a worker thread. Keep its handlers short and don't touch Unity objects in them. For UI, use `onStartedSpeaking`, `onStoppedSpeaking` or `isSpeaking`, which are raised and updated on the main thread.
{% endhint %}
