---
description: Choose the quality of PurrVoice, see how much bandwidth it takes, and send nothing while players are quiet.
---

# Quality & bandwidth

Voices are compressed with Opus and only sent while someone talks. The defaults work for most games. Here you change the quality or save more bandwidth.

## Choose a quality

The **Codec Settings** of the `PurrVoicePlayer` decide the quality. The `OpusCodecSettings` that comes with PurrVoice is set to High. For another one, create your own under **Create → PurrNet → Voice → Opus Codec Settings**.

| Quality | Per person talking | Sample rate | Sounds like |
| --- | --- | --- | --- |
| Low | 1.5 KB/s | 8 kHz | A phone call. |
| Medium | 3 KB/s | 16 kHz | Clear speech. |
| **High** (default) | 5 KB/s | 24 kHz | Very clear speech. |
| Ultra | 8 KB/s | 48 kHz | Full quality, good for music. |

Everyone receives the voices of all others. With 8 players who all talk on High, each one receives about 35 KB/s.

{% hint style="warning" %}
Without Codec Settings, the voice isn't compressed and takes about 32 KB/s per person. Only use that for debugging.
{% endhint %}

## Send nothing while it's quiet

**Silence Suppression** stops sending while a player doesn't talk. It's on by default and has two settings:

| Setting | What it does |
| --- | --- |
| Peak Threshold | How quiet counts as silence, from 0 to 0.2. Default 0.005. Set it right above the background noise. |
| Hangover Chunks | How much is still sent after the last word, in pieces of 20 ms. Default 10, so 200 ms. |

It works best with a noise filter on the [Sender level](filters.md#choose-who-applies-it), because the pauses between sentences are then really silent.

## Good to know

* **One quality for everyone.** The settings are part of your prefab, and players can't raise their own quality.
* **Lost packets.** A voice packet that gets lost isn't sent again. Opus covers the gap, and Medium, High and Ultra can also rebuild part of it from the next packet.
* **Delay.** The [output](providers/README.md) keeps 200 ms of audio ready to even out the connection. Raise it if voices are choppy, lower it for less delay.

## Next

* [More about bandwidth](quality-and-bandwidth/details.md): your own codec, limits on the server and PurrPipes.
* [Filters](filters.md): remove background noise.
* [Debugging](debugging.md): find out why a voice is choppy.
