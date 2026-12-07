# Debugging

## Common problems

| Problem | What to check |
| --- | --- |
| Nobody can hear me | Make sure your player isn't muted, and that you're the owner of the voice player, as only the owner sends voice. Also check that there's a microphone in the Current Device field. |
| I can't hear anyone | Make sure there's an `AudioListener` in your scene, and that it's close enough to the other player if the voice is 3D. Also check that the Audio Source is assigned on the output provider, and that you're not deafened. |
| Voices are too quiet | Check the Spatial Blend and Max Distance on the Audio Source, or raise the Pre Filter Amplification on the prefab. |
| Voices are choppy | Raise the pre buffer on the output provider. You can also check `packetLossRatio` to see if it's a bad connection. |
| Voices cut off between words | Lower the Peak Threshold or raise the Hangover Chunks in the silence suppression settings. If you use a noise gate, try making it less strict. |
| `Can't add filter ... isn't in your NetworkManager's Network Assets` | Receiver filters need to be in your [Network Assets](../../systems-and-modules/network-manager/network-assets.md). See [Filters](filters.md#filter-level). |
| `Only the controller can add filters` | Only the server can add receiver filters, unless Owner Auth is on. See [Filters](filters.md#adding-filters-at-runtime). |
| No microphones on WebGL | The player hasn't given permission yet. See [WebGL permissions](microphone-input.md#webgl-permissions). |
| Duplicate `Concentus` assembly | You already have Concentus in your project, so remove one of them. |

## The inspector

While in play mode, the `PurrVoicePlayer` inspector shows the microphone you're using (on your own player), the input and playback frequency, and a waveform of the audio along with its peak and RMS. For other players this is the audio coming in over the network, and for your own player it's your microphone, as long as local playback is on.

If the waveform is hard to read, you can tweak it with Visual Amplitude Scale and Visual Time Scale on the component.

## Audio Debug Visualizer

If you want to see exactly where the audio goes wrong, open **Tools → PurrNet → Analysis → Audio Debug Visualizer**. This shows you the voice at every step along the way, from the microphone, to after the sender filters, to what's sent, what's received, and finally what's played.

1. Add the **PurrVoicePlayerDebug** component to your player prefab. Its Time Window is how many seconds of audio the visualizer shows.
2. Enter play mode and open the window.
3. Select a voice player in your hierarchy, or use the buttons in the window to pick one.

It only collects data while the window is open, and only works in the editor.

## Checking the state of a player

`DescribeState()` gives you a single line of text with the state of a voice player, like who owns it, whether it's muted, the frequency, how many packets it got and when it last received audio. It's handy to log when something isn't working:

```csharp
foreach (var player in FindObjectsByType<PurrVoicePlayer>(FindObjectsSortMode.None))
    Debug.Log(player.DescribeState());
```

There are also a few properties you can use if you want to make your own debug UI:

| Property | Description |
| --- | --- |
| `receivedPacketCount` | How many voice packets were received for this player. |
| `decodedPacketCount` | How many of those were turned back into audio. |
| `lostPacketCount`, `packetLossRatio` | How many packets never arrived. |
| `droppedBeforeReadyCount` | Packets that arrived before the player was ready for them. A few of these right after spawning is normal. |
| `droppedByRelayLimitCount` | Packets the server dropped because they went over the [limit](quality-and-bandwidth.md#relay-limits). Only on the server. |
| `secondsSinceLastReceivedSample` | How long ago this player's voice last came in, or -1 if it never has. |

## Diagnostic recordings

Sometimes a player has voice issues that you just can't reproduce yourself. For that you can use a diagnostic recording, which keeps track of what happened to the voice, like when packets came in, how big they were, which ones went missing and how loud the audio was. It records the last 15 seconds, so you can start it early and save it right after the problem happens.

```csharp
// Starts recording on every voice player
PurrVoicePlayer.StartAllDiagnosticRecordings();

// Later, on the voice player having issues
string path = await voicePlayer.StopDiagnosticRecordingAsync();
Debug.Log($"Saved to {path}");
```

You can also start and stop it for a single player with `StartDiagnosticRecording()` and `StopDiagnosticRecording()`. These are easy to hook up to a button, for example a "Report voice issue" button in your game.

The recordings are saved as `.purrvoicecapture` files in `Application.persistentDataPath`. To look at one, open **Tools → PurrNet → Analysis → Inspect Voice Capture**, which logs a summary of it.

{% hint style="info" %}
By default it only records information about the packets, and not the actual audio. If you use `StartDiagnosticRecording(seconds, true)`, it also keeps the packets themselves, which can be turned back into what the player said. So only do this if the player is okay with it.
{% endhint %}

## Testing different microphones

Not every microphone records at the same sample rate, with 48, 44.1 and 16 kHz being common ones. If you want to test this without having a bunch of microphones lying around, add the **VoiceDebugSettings** component to your voice player.

With Override Mic Frequency, PurrVoice treats your microphone as if it records at the Mic Frequency you set. With Use Clone Index, each Multiplayer Play Mode clone gets its own rate from the Clone Frequencies list, so you can test a few of them at once.

Just remember to remove it before you ship your game.
