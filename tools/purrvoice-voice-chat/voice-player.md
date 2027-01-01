---
description: Every setting, property, method and event of the PurrVoicePlayer component.
icon: sliders
---

# Voice Player

The `PurrVoicePlayer` is the component that sends and plays the voice of a player. This page lists everything on it. [Getting started](getting-started.md) shows how to add one.

## Settings

Set the ones marked with *(prefab)* on the prefab, as they can't change while the object is spawned.

| Setting | What it does |
| --- | --- |
| Audio Filters | The [filters](filters.md) on the voice. **Owner Auth** lets the owner add and remove receiver filters, not only the server. |
| Pre Filter Amplification | Makes the voice louder or quieter before the filters, from 0 to 10. |
| Post Filter Amplification | The same, after the filters. |
| Use Threaded Filter Processing | Runs filters and compression on another thread. On by default, ignored on WebGL. |
| Speaking Threshold | How loud a player has to be to count as speaking, from 0 to 1. Default 0.02. |
| Speaking Hold Seconds | How long they have to be quiet to stop counting as speaking. Default 0.3. |
| Input Provider *(prefab)* | [Where the voice comes from](providers/README.md). |
| Output Provider *(prefab)* | [What plays the voice](providers/README.md). |
| Codec Settings *(prefab)* | [The compression](quality-and-bandwidth.md). Empty sends uncompressed audio. |
| Transport → Pipe | Sends the voice through [PurrPipes](quality-and-bandwidth/details.md#send-voice-through-purrpipes), if you have it. |
| Muted | [Mutes](muting.md) the player. |
| Enable Local Playback *(prefab)* | Plays your own voice back to you, to [test your microphone](getting-started.md#test-your-microphone-alone). |
| Local Output Provider *(prefab)* | What plays it. Has to be another component than the Output Provider. |
| Silence Suppression | [Sends nothing while it's quiet](quality-and-bandwidth.md#send-nothing-while-its-quiet). On by default. |

## Properties

| Property | What it is |
| --- | --- |
| `muted` | Mutes the player, [for you or for everyone](muting.md#mute-a-player). |
| `volume` | How loud you hear this player, from 0 to 2. |
| `deafened` (static) | Silences every player for you. |
| `isSpeaking` | Whether the player is talking. |
| `speakingThreshold` | How loud that has to be. |
| `peak` | The peak level of the latest audio. |
| `packetLossRatio` | How much of this voice got lost on the way to you, from 0 to 1. |
| `isLocalVoiceOwner` | True on the player your microphone records for. |
| `isInitialized` | True when the player is ready. |
| `preFilterAmplification`, `postFilterAmplification` | The volume before and after the filters. |
| `silenceSuppression` | The silence suppression settings. |
| `useThreadedFilterProcessing` | Whether filters run on another thread. |
| `audioFilters` | A copy of the list of filters. |
| `inputFrequency` | The sample rate of your microphone, or -1 without one. |
| `isLocalPlaybackActive` | Whether local playback is running. |
| `localOutputProvider` | The output for local playback. Change it while local playback is stopped. |
| `output` | The `IVoiceOutput` that plays the voice. |

## Methods

| Method | What it does |
| --- | --- |
| `ChangeMicrophone(microphone)` | [Switches microphone](microphone-input.md). Only on your own player. |
| `AddFilter(filter, level, strength)` | [Adds a filter](filters.md#add-and-remove-filters-while-playing). |
| `RemoveFilter(filter)` | Removes a filter. An index works too. |
| `SetFilterStrength(filter, strength)` | Changes the strength of a filter, only for you. An index works too. |
| `IsSpeaking(threshold)` | Whether the latest audio is louder than your own threshold. |
| `StartLocalPlayback()`, `StopLocalPlayback()` | Starts and stops hearing yourself. |
| `DescribeState()` | One line with the state of the player, for your logs. |

## Events

| Event | When it runs |
| --- | --- |
| `onStartedSpeaking`, `onStoppedSpeaking` | The player starts or stops talking. |
| `onInitialized` | The player is ready. Runs right away if it already is. |
| `onLocalSample` | A piece of your own voice is sent, after the sender filters. |
| `onReceivedSample` | A piece of this player's voice is played. |

{% hint style="info" %}
`onReceivedSample` can run on another thread, so don't use Unity objects in it. The speaking events always run on the main thread.
{% endhint %}
