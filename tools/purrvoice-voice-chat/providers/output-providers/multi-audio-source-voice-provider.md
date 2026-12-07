# Multi Audio Source Voice Provider

The Multi Audio Source Voice Provider plays one player's voice from several Unity `AudioSource`s at once. Think walkie-talkies, a PA system, or a voice heard both near the player and from a speaker across the room.

The voice is decoded and filtered once, then mirrored to every AudioSource, so extra sources cost very little.

## Setup

1. Add the provider to the object with your `PurrVoicePlayer` and assign it to the **Output Provider** field.
2. Add the AudioSources to its **Audio Sources** list. Each one can have its own spatial settings, mixer group and effects.

{% hint style="warning" %}
The AudioSources must sit on **other objects** than the `PurrVoicePlayer`. The voice player logs an error and doesn't set up its output if there's an AudioSource on its own object while this provider is used.
{% endhint %}

Each AudioSource gets a small `PurrAudioReader` helper component added automatically.

## Changing sources at runtime

```csharp
[SerializeField] private MultiAudioSourceVoiceProvider _output;

public void AddSpeaker(AudioSource speaker) => _output.AddAudioSource(speaker);

public void RemoveSpeaker(AudioSource speaker) => _output.RemoveAudioSource(speaker);
```

`SetAudioSources(List<AudioSource>)` replaces the whole list. Sources added before the output is set up are used once it is.
