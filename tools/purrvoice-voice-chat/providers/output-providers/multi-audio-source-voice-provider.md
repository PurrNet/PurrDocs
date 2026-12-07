# Multi Audio Source Voice Provider

The Multi Audio Source Voice Provider plays the voice of a player from several Audio Sources at the same time. This is useful for things like walkie-talkies or speakers around a map, where you want to hear someone both from where they're standing and from somewhere else.

The voice is only decoded and filtered once and then copied to each Audio Source, so adding more of them is very cheap.

## Setup

1. Add the provider next to your `PurrVoicePlayer` and assign it to the Output Provider field.
2. Add your Audio Sources to its **Audio Sources** list. They can each have their own settings, mixer group and effects.

{% hint style="warning" %}
The Audio Sources need to be on other objects than the `PurrVoicePlayer`. If there's an Audio Source on the same object as the voice player, it'll log an error and won't set up the output.
{% endhint %}

Each Audio Source will automatically get a small `PurrAudioReader` component added to it, which it needs to work.

## Changing Audio Sources at runtime

```csharp
[SerializeField] private MultiAudioSourceVoiceProvider _output;

public void AddSpeaker(AudioSource speaker) => _output.AddAudioSource(speaker);

public void RemoveSpeaker(AudioSource speaker) => _output.RemoveAudioSource(speaker);
```

You can also replace the whole list with `SetAudioSources`. If you add Audio Sources before the output has been set up, they'll be used once it is.
