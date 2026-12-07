# Quality & bandwidth

Voice is one of the heavier things a multiplayer game sends, so PurrVoice keeps it small: Opus encoding, nothing sent during silence, and a server-side cap per speaker.

## Codec

The **Codec Settings** field on the `PurrVoicePlayer` decides how voice is encoded. Assign the `OpusCodecSettings` asset that ships with PurrVoice, or create your own with **Create → PurrNet → Voice → Opus Codec Settings** to pick a different quality.

| Quality | Sample rate | Bitrate | Roughly | Notes |
| --- | --- | --- | --- | --- |
| **Low** | 8 kHz | 12 kbps | 1.5 KB/s | Phone-call quality. |
| **Medium** | 16 kHz | 24 kbps | 3 KB/s | Clear speech. |
| **High** *(default)* | 24 kHz | 40 kbps | 5 KB/s | Very clear speech. A good default for most games. |
| **Ultra** | 48 kHz | 64 kbps | 8 KB/s | Full band, for music or high-fidelity voice. |

Figures are per speaker while talking, before packet headers. Each listener receives every speaker they can hear, so a lobby of 8 players talking at once on **High** means up to about 35 KB/s down per player.

**Medium**, **High** and **Ultra** include forward error correction, which lets a lost packet be partly rebuilt from the next one. On every preset, Opus also conceals lost packets, so a dropped packet becomes a barely noticeable blip instead of a click.

PurrVoice resamples the microphone to the codec's rate for you, whatever rate the microphone records at.

{% hint style="warning" %}
With **Codec Settings** left empty, voice is sent as raw 16-bit audio at up to 16 kHz, about 32 KB/s per speaker. Use it for debugging only.
{% endhint %}

Codec settings are part of the prefab, so every player uses the same ones. Clients can't pick their own, since the server uses its own copy of the settings to decide how much each speaker may send.

### Custom codecs

To use another codec, inherit from `AudioCodecSettings` and return your own `IAudioCodec` from `CreateCodec()`. The codec encodes and decodes fixed-size mono frames. If its bitrate can go above 16 KB/s, override `maxRelayBytesPerSecond` too, or the server drops the excess (see [Relay limits](#relay-limits)).

## Silence suppression

With silence suppression on, the speaker stops sending packets while they're quiet. Listeners fill the gap with silence. On by default.

| Setting | Description |
| --- | --- |
| **Enabled** | Turns silence suppression on or off. |
| **Peak Threshold** | Level (0 to 0.2) below which a 20 ms chunk counts as silence. Default `0.005`. Set it slightly above whatever background noise is left after your filters. |
| **Hangover Chunks** | How many quiet chunks are still sent after speech stops, so the ends of words aren't cut off. Default `10`, which is 200 ms. |

Silence is judged **after** the sender filters, so a noise suppression or noise gate filter makes it far more effective: with background noise removed, the microphone actually goes quiet between sentences.

The settings can also be changed from code through `silenceSuppression`.

## Relay limits

The server forwards voice for each `PurrVoicePlayer`, and protects everyone else from a misbehaving or modified client:

* Only the **owner** of a voice player can send voice through it. Audio from anyone else is ignored.
* Each voice player may relay up to its codec's budget. For Opus that's **16 KB/s**, twice the Ultra preset, so normal speech never gets close. Raw audio gets what its sample rate needs plus some headroom.
* At most **100 packets per second** per voice player. Voice normally sends 50.

Anything over the limit is dropped. `droppedByRelayLimitCount` on the server tells you how many packets were dropped for a voice player, and PurrVoice logs a warning when it starts dropping.

## Network delivery

Voice packets are sent **unreliably**. A late voice packet is useless, so it's never resent. Instead, the output provider buffers a little audio (200 ms by default for AudioSources) to smooth out uneven arrival. If players on bad connections hear choppy voice, raise the output provider's pre-buffer, at the cost of a little more delay.

`packetLossRatio` on each voice player tells you how much of their voice is getting lost on the way to you.

## PurrPipes

When the PurrPipes package (`dev.purrnet.purrpipes`) is in the project, the `PurrVoicePlayer` gets a **Transport → Pipe** field. Assign a network pipe to send voice through it instead of through RPCs.

Pipe data doesn't pass through the server, so the server's relay checks can't run on it. Each receiver runs the same checks itself instead: it ignores audio from anyone but the voice player's owner and drops whatever goes over the same limits.

Leave the field empty to keep using the regular RPC path.
