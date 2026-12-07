# Debugging

## Common problems

| Problem | Things to check |
| --- | --- |
| Nobody hears me | Is your player's **Muted** off? Do you **own** the voice player? Voice is only sent by the owner. Is a microphone listed in **Current Device**? |
| I can't hear anyone | Is there an `AudioListener` in the scene, and is it near the speaker if the voice is 3D? Is the output provider's AudioSource assigned? Is `PurrVoicePlayer.deafened` off? |
| Voice is quiet or far away | Check the AudioSource's **Spatial Blend** and **Max Distance**, or raise **Pre Filter Amplification** on the speaker's prefab. |
| Voice is choppy | Raise the output provider's pre-buffer. Check `packetLossRatio` for a bad connection. |
| Voice cuts off between words | Lower the silence suppression **Peak Threshold**, raise **Hangover Chunks**, or make the noise gate less aggressive. |
| `Can't add filter ... isn't in your NetworkManager's Network Assets` | Receiver filters must be in [Network Assets](../../systems-and-modules/network-manager/network-assets.md). See [Filters](filters.md#filter-levels). |
| `Only the controller can add filters` | Receiver filters can only be added by the server, or by the owner with **Owner Auth** on. See [Filters](filters.md#adding-filters-at-runtime). |
| No microphones on WebGL | The player hasn't granted permission yet. See [WebGL permissions](microphone-input.md#webgl-permissions). |
| Duplicate `Concentus` assembly | Your project already has Concentus. Keep one copy. |

## The inspector

In Play Mode, the `PurrVoicePlayer` inspector shows:

* **Current Device**: the microphone in use, on the player you own.
* The **input** and **playback frequency**.
* A live waveform of the **network audio** on other players, and of your **microphone** on your own player while local playback runs, each with its peak and RMS level.

**Visual Amplitude Scale** and **Visual Time Scale** on the component adjust how the waveforms are drawn.

## Audio Debug Visualizer

For a closer look at where audio goes wrong, open **Tools → PurrNet → Analysis → Audio Debug Visualizer**. It shows the voice at every step: microphone input, after the sender filters, as sent, as received, and as played.

1. Add a **PurrVoicePlayerDebug** component to your voice player prefab. Its **Time Window** sets how many seconds of audio the visualizer keeps.
2. Enter Play Mode and open the window.
3. Select a voice player in the hierarchy, or use the quick-select buttons in the window.

The visualizer only collects data while the window is open, and only in the Editor.

## Pipeline state

`DescribeState()` returns a one-line summary of a voice player's state: owner, whether it's muted and initialized, the stream frequency, packet counts and the last received audio. Log it when something is off, or show it in a debug console:

```csharp
foreach (var player in FindObjectsByType<PurrVoicePlayer>(FindObjectsSortMode.None))
    Debug.Log(player.DescribeState());
```

These properties are useful for your own debug UI:

| Property | Description |
| --- | --- |
| `receivedPacketCount` | Voice packets received for this player. |
| `decodedPacketCount` | Voice packets decoded into audio. |
| `lostPacketCount`, `packetLossRatio` | Packets that never arrived. |
| `droppedBeforeReadyCount` | Packets that arrived before the stream was set up. A few right after spawning is normal. |
| `droppedByRelayLimitCount` | Packets the server dropped for going over the [relay limit](quality-and-bandwidth.md#relay-limits). Server only. |
| `secondsSinceLastReceivedSample` | Time since this player's voice last arrived, or `-1` if it never did. |

## Diagnostic recordings

When a player reports voice problems you can't reproduce, a diagnostic recording captures what the voice stream did: packet timing, sizes, sequence numbers, loss and levels. Recording keeps a rolling window, so you can start it early and save it right after the problem happens.

```csharp
// Start a 15 second rolling recording on every voice player.
PurrVoicePlayer.StartAllDiagnosticRecordings();

// Later, on the voice player with the problem:
string path = await voicePlayer.StopDiagnosticRecordingAsync();
Debug.Log($"Saved to {path}");
```

You can also start and stop a single player with `StartDiagnosticRecording()` and `StopDiagnosticRecording()`, which are easy to hook up to a UnityEvent such as a "Report voice issue" button.

Recordings are saved as `.purrvoicecapture` files in `Application.persistentDataPath`. Open one with **Tools → PurrNet → Analysis → Inspect Voice Capture** to log a summary.

{% hint style="info" %}
By default only packet metadata is recorded, never the audio itself. `StartDiagnosticRecording(seconds, true)` also keeps the encoded packets, which can be decoded back into speech, so only use that with the player's consent.
{% endhint %}

## Testing different microphone rates

Microphones record at different sample rates, commonly 48, 44.1 or 16 kHz. To test how your game handles that without owning several microphones, add a **VoiceDebugSettings** component to the voice player:

* **Override Mic Frequency** makes PurrVoice treat the microphone as if it recorded at **Mic Frequency**.
* **Use Clone Index** gives each Multiplayer Play Mode clone its own rate from **Clone Frequencies**, so one test session covers several rates at once.

Remove it before shipping.
