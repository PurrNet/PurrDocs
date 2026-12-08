---
icon: sliders
---

# Voice Player

The `PurrVoicePlayer` is the main component of PurrVoice, and the only one you need on your player. It inherits from `NetworkIdentity`, so on top of the voice settings below you'll also find the usual PurrNet identity settings.

Settings marked as *locked* can't be changed while the object is spawned, so set those on the prefab.

## Settings

### Audio Filters

This is the list of filters applied to the voice. Each one has a filter asset, a filter level (Sender or Receiver) and a strength. The **Owner Auth** toggle decides whether the owner is allowed to add and remove receiver filters at runtime, or only the server. You can read all about filters on the [Filters](filters.md) page.

| Setting | Effect |
| --- | --- |
| Pre Filter Amplification | Boosts (or lowers) the volume before the filters run, from 0 to 10. Good for a quiet microphone. |
| Post Filter Amplification | The same, but after the filters have run. |
| Use Threaded Filter Processing | Runs the filters and encoding on a separate thread, so it doesn't cost your main thread anything. On by default. WebGL doesn't support threads, so it's ignored there. |

### Speaking detection

| Setting | Effect |
| --- | --- |
| Speaking Threshold | How loud the voice needs to be (0 to 1) for the player to count as speaking. Default is 0.02. |
| Speaking Hold Seconds | How long the voice needs to be quiet before the player stops counting as speaking. This stops it from flickering between words. Default is 0.3. |

### Providers and codec

| Setting | Effect |
| --- | --- |
| Input Provider *(locked)* | Where the microphone audio comes from. See [Input Providers](providers/input-providers/). |
| Output Provider *(locked)* | What plays this player's voice for everyone else. See [Output Providers](providers/output-providers/). |
| Codec Settings *(locked)* | How the voice is compressed. Use the `OpusCodecSettings` that comes with PurrVoice. If empty, the audio is sent uncompressed. See [Quality & bandwidth](quality-and-bandwidth.md). |
| Transport → Pipe | Only there if you have PurrPipes installed. Sends the voice through a network pipe instead of RPCs. See [PurrPipes](quality-and-bandwidth.md#purrpipes). |

### Playback

| Setting | Effect |
| --- | --- |
| Muted | Mutes the player. If it's your own player, nothing is sent. If it's someone else, you won't hear them. See [Muting, volume & deafen](muting.md). |
| Enable Local Playback *(locked)* | Plays your own voice back to you, for testing. |
| Local Output Provider *(locked)* | The output used for local playback. This has to be a different component than your main output provider. |
| Silence Suppression | Stops sending audio while the player isn't saying anything. On by default. See [Silence suppression](quality-and-bandwidth.md#silence-suppression). |
| Current Device | Shows which microphone your own player is using while in play mode. |

While in play mode, the inspector also shows the input and playback frequency and a waveform of the audio. More on that in [Debugging](debugging.md).

## Scripting

### Properties

| Property | Description |
| --- | --- |
| `muted` | Mutes the player. See [Muting](muting.md). |
| `volume` | How loud you hear this player, from 0 to 2. Only affects you. |
| `deafened` *(static)* | Stops you from hearing anyone. |
| `isSpeaking` | Whether the player is currently speaking, using the speaking threshold and hold time. |
| `speakingThreshold` | The threshold used for `isSpeaking`. |
| `peak` | The peak level of the latest audio, from your microphone or from the network. |
| `IsSpeaking(float threshold)` | Whether the latest audio is above a threshold of your choosing. |
| `isLocalVoiceOwner` | True if this is the player your microphone is feeding. |
| `isInitialized` | True once the player is ready. |
| `preFilterAmplification`, `postFilterAmplification` | The volume boost before and after the filters. |
| `silenceSuppression` | The silence suppression settings. Can be changed at runtime. |
| `useThreadedFilterProcessing` | Turns threaded processing on or off at runtime. |
| `isLocalPlaybackActive` | Whether local playback is running. |
| `localOutputProvider` | The output for local playback. You can change it at runtime while local playback is stopped. |
| `inputFrequency` | The sample rate of your microphone, or -1 if there's none. |
| `output` | The `IVoiceOutput` created by the output provider. |
| `audioFilters` | A copy of the current list of filters. |
| `packetLossRatio` | How much of this player's voice gets lost on the way to you, from 0 to 1. |

### Methods

| Method | Description |
| --- | --- |
| `ChangeMicrophone(IAudioInputSource mic)` | Switches microphone. Only works on your own player. See [Microphone Input](microphone-input.md). |
| `AddFilter(filter, level, initialStrength)` | Adds a filter at runtime. See [Filters](filters.md#adding-filters-at-runtime). |
| `RemoveFilter(filter)` / `RemoveFilter(index)` | Removes a filter at runtime. |
| `SetFilterStrength(filter, strength)` / `SetFilterStrength(index, strength)` | Changes the strength of a filter, only for you. |
| `StartLocalPlayback()` / `StopLocalPlayback()` | Starts or stops hearing your own voice. Needs a local output provider. |
| `DescribeState()` | Gives you a line of text with the state of the player, handy for logging. |

### Events

| Event | Description |
| --- | --- |
| `onStartedSpeaking` | When the player starts speaking. |
| `onStoppedSpeaking` | When the player has been quiet for the hold time. |
| `onLocalSample` | Your microphone audio after the sender filters, as it gets sent. |
| `onReceivedSample` | This player's audio as it's being played for you. |
| `onInitialized` | When the player is ready. If you subscribe after that, it's called right away. |

### Speaking indicator example

Here's a small example showing an icon above a player while they're talking:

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

For your own player this follows your microphone. For other players it follows what you actually hear, so someone you've muted (or anyone while you're deafened) won't show as speaking.

{% hint style="info" %}
With threaded processing on, `onReceivedSample` can be called from another thread, so don't touch Unity objects in it. For UI, stick to `onStartedSpeaking`, `onStoppedSpeaking` and `isSpeaking`, which are all on the main thread.
{% endhint %}
