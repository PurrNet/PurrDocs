---
description: Use your own codec with PurrVoice, know the limits the server puts on voices, and send voice through PurrPipes.
---

# More about bandwidth

Custom codecs, the limits the server puts on every voice, and sending voice through PurrPipes.

## Use your own codec

Inherit from `AudioCodecSettings` and return your `IAudioCodec` from `CreateCodec()`. It encodes and decodes mono audio in frames of a fixed size. PurrVoice converts the microphone to the sample rate your codec asks for.

If your codec can take more than 16 KB/s, override `maxRelayBytesPerSecond` too. The server drops what goes over it, and never lets through more than 64 KB/s.

## Limits on the server

The server passes a voice on to the other players, and drops what doesn't belong there:

| Limit | Value |
| --- | --- |
| Who may send | Only the owner of the voice player. |
| Data per voice player | 16 KB/s with Opus, twice what Ultra needs. |
| Packets per voice player | 100 per second. A voice normally sends 50. |

Normal voices never get near these limits. If one does, you see a warning, and `droppedByRelayLimitCount` counts the packets on the server.

## Send voice through PurrPipes

If your project has PurrPipes (`dev.purrnet.purrpipes`), the `PurrVoicePlayer` has a **Transport → Pipe** field. Assign a network pipe, and the voice is sent through it instead of through RPCs.

A pipe doesn't run through the server, so each client applies the same limits to the voices it receives.

## Next

* [Quality & bandwidth](../quality-and-bandwidth.md): the quality levels and silence suppression.
