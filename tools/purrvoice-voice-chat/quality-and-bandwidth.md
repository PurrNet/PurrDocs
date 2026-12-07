# Quality & bandwidth

Voice can take up quite a bit of bandwidth, so PurrVoice does a few things to keep it low. The audio is compressed with Opus, nothing is sent while someone is quiet, and the server limits how much each player can send.

## Codec

The **Codec Settings** field on the `PurrVoicePlayer` decides how the voice is compressed. You can use the `OpusCodecSettings` asset that comes with PurrVoice, or make your own under **Create → PurrNet → Voice → Opus Codec Settings** if you want a different quality.

| Quality | Sample rate | Bitrate | Roughly | Notes |
| --- | --- | --- | --- | --- |
| Low | 8 kHz | 12 kbps | 1.5 KB/s | Sounds like a phone call. |
| Medium | 16 kHz | 24 kbps | 3 KB/s | Clear speech. |
| High *(default)* | 24 kHz | 40 kbps | 5 KB/s | Very clear speech. This should be good for most games. |
| Ultra | 48 kHz | 64 kbps | 8 KB/s | Full quality, for things like music. |

These numbers are per person while they're talking. Keep in mind that everyone receives the voice of everyone they can hear, so with 8 players all talking at once on High, each player would be receiving around 35 KB/s.

Medium, High and Ultra also use forward error correction, which means a lost packet can partly be rebuilt from the next one. And on all of them, Opus covers up lost packets, so you'll hardly notice when one goes missing.

You don't need to worry about what sample rate the microphone records at, PurrVoice converts it to whatever the codec needs.

{% hint style="warning" %}
If you leave the Codec Settings empty, the voice is sent uncompressed at up to 16 kHz, which is around 32 KB/s per person talking. We'd only recommend this for debugging.
{% endhint %}

The codec settings are part of your prefab, so everyone uses the same ones. Clients can't change them for themselves either, as the server uses its own settings to decide how much each player is allowed to send.

### Custom codecs

If you want to use a different codec, you can inherit from `AudioCodecSettings` and return your own `IAudioCodec` from `CreateCodec()`. The codec encodes and decodes mono audio in frames of a fixed size. If your codec can go above 16 KB/s, also override `maxRelayBytesPerSecond`, otherwise the server will drop what goes over (see [Relay limits](#relay-limits)).

## Silence suppression

With silence suppression, nothing is sent while the player isn't saying anything. On the other end, the gaps are just filled with silence. This is on by default.

| Setting | Effect |
| --- | --- |
| Enabled | Turns silence suppression on or off. |
| Peak Threshold | How quiet (0 to 0.2) the audio has to be to count as silence. Default is 0.005. It's best to set this just above whatever background noise is left after your filters. |
| Hangover Chunks | How much audio is still sent after the player stops talking, so the end of words doesn't get cut off. Each chunk is 20 ms, and the default is 10, so 200 ms. |

This is checked after the sender filters have run. So if you use noise suppression or a noise gate, it works a lot better, as the background noise is gone and the microphone is actually quiet between sentences.

You can also change these settings from code with `silenceSuppression`.

## Relay limits

The server passes on the voice of each `PurrVoicePlayer`, and while doing so it makes sure no client can misbehave.

First of all, only the owner of a voice player can send voice through it, and anything from anyone else is ignored. Each voice player can also only send so much. With Opus that's 16 KB/s, which is twice as much as Ultra uses, so you won't get close to it with normal talking. Uncompressed audio gets what it needs for its sample rate, plus a bit extra. On top of that, there's a limit of 100 packets per second, while voice normally sends 50.

Anything over the limit is dropped, and you'll get a warning about it. On the server, `droppedByRelayLimitCount` tells you how many packets were dropped for a voice player.

## Sending the voice

Voice is sent unreliably. A voice packet that arrives late is of no use anymore, so there's no point in sending it again. Instead, the output provider buffers a bit of audio (200 ms by default with the Audio Source Voice Provider) to smooth things out. If players with bad connections hear choppy voice, you can raise the pre buffer on the output provider, though it does add a bit of delay.

You can see how much of a player's voice gets lost on the way to you with `packetLossRatio`.

## PurrPipes

If you have PurrPipes (`dev.purrnet.purrpipes`) in your project, the `PurrVoicePlayer` gets a **Transport → Pipe** field. Give it a network pipe, and the voice will be sent through that instead of through RPCs.

Since the pipe doesn't go through the server, the server can't do its checks. Instead, each client does the same checks itself, so it ignores audio from anyone but the owner, and drops anything over the same limits.

If you leave the field empty, it'll just use RPCs like normal.
