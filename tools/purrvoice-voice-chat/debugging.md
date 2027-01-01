---
description: Fix PurrVoice when nobody hears you, you hear nobody, or voices are choppy or cut off.
---

# Debugging

Find your problem in the table first. While you play, the inspector of a `PurrVoicePlayer` also helps: it shows the microphone in use and a waveform of the voice.

## Common problems

| Problem | What to check |
| --- | --- |
| Nobody hears me | You own the player and aren't muted. **Current Device** in the inspector shows a microphone. |
| I hear nobody | The scene has an `AudioListener`, close enough for proximity chat. The output provider has an Audio Source. You aren't deafened. |
| Voices are too quiet | **Spatial Blend** and **Max Distance** of the Audio Source, or raise **Pre Filter Amplification** on the prefab. |
| Voices are choppy | Raise **Pre Buffer Seconds** on the output provider. `packetLossRatio` tells you if the connection is bad. |
| Voices cut off between words | Lower the **Peak Threshold** or raise the **Hangover Chunks** of [silence suppression](quality-and-bandwidth.md#send-nothing-while-its-quiet). A noise gate can also be too strict. |
| It echoes while I test | Two editors share your microphone and speakers. Use headphones. |
| `Can't add filter … isn't in your NetworkManager's Network Assets` | Add the receiver filter to your [Network Assets](../../systems-and-modules/network-manager/network-assets.md). |
| `Only the controller can add filters` | Add receiver filters on the server, or turn on [Owner Auth](filters.md#add-and-remove-filters-while-playing). |
| No microphones in the browser | The player hasn't [allowed the microphone](microphone-input.md#ask-for-the-microphone-in-the-browser) yet. |
| Duplicate `Concentus` assembly | Your project already has Concentus. Remove one of the two. |

## Log the state of every player

`DescribeState()` is one line with the owner, whether they're muted, and the packets that arrived:

```csharp
foreach (var voice in FindObjectsByType<PurrVoicePlayer>(
             FindObjectsSortMode.None))
    Debug.Log(voice.DescribeState());
```

## See where the audio stops

The Audio Debug Visualizer draws the voice at each step: microphone, after the sender filters, sent, received and played.

1. Add a **PurrVoicePlayerDebug** component to your player prefab.
2. Enter play mode and open **Tools → PurrNet → Analysis → Audio Debug Visualizer**.
3. Pick a voice player in the window.

## Next

* [Debugging tools](debugging/tools.md): record what happened on a player's machine, test other microphones, and build your own debug screen.
