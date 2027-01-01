---
description: Record voice problems of your players, test other microphone sample rates, and read the voice counters of PurrVoice.
---

# Debugging tools

For problems you can't reproduce yourself, and for your own debug screen.

## Record a problem on a player's machine

A diagnostic recording keeps the last 15 seconds of what happened to each voice: when packets arrived, how big they were, which ones got lost, and how loud the audio was. It covers the players who are there when you start it. Save it when a player presses a "Report voice problem" button:

```csharp
public void StartRecording() =>
    PurrVoicePlayer.StartAllDiagnosticRecordings();

public async void OnReportVoiceProblem()
{
    string path =
        await PurrVoicePlayer.StopAllDiagnosticRecordingsAsync();
    Debug.Log($"Saved to {path}");
}
```

The `.purrvoicecapture` file is saved in `Application.persistentDataPath`. Open it with **Tools → PurrNet → Analysis → Inspect Voice Capture** to get a summary in the console.

For one voice player, use `StartDiagnosticRecording()` and `StopDiagnosticRecordingAsync()` on it.

{% hint style="info" %}
A recording has no audio in it. `StartDiagnosticRecording(seconds, true)` keeps the voice too, so ask the player first.
{% endhint %}

## Test other microphones

Microphones record at different sample rates. Add a **VoiceDebugSettings** component to your voice player to test with another one:

* **Override Mic Frequency** treats your microphone as if it records at **Mic Frequency**.
* **Use Clone Index** gives every ParrelSync clone another rate from the **Clone Frequencies** list.

Remove the component before you ship.

## Counters

Properties of the `PurrVoicePlayer` for your own debug screen:

| Property | What it counts |
| --- | --- |
| `receivedPacketCount` | Voice packets that arrived. |
| `decodedPacketCount` | Packets that became audio. |
| `lostPacketCount` | Packets that never arrived. |
| `packetLossRatio` | The share of lost packets, from 0 to 1. |
| `droppedBeforeReadyCount` | Packets that arrived before the player was ready. A few after spawning are normal. |
| `droppedByRelayLimitCount` | Packets over the [limits](../quality-and-bandwidth/details.md#limits-on-the-server). Only on the server. |
| `secondsSinceLastReceivedSample` | Seconds since the last audio, or -1 if there was none yet. |

## Next

* [Debugging](../debugging.md): common problems and what to check.
