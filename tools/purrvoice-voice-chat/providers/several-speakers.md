---
description: Play the voice of a player from several Audio Sources, like a walkie-talkie or speakers around the map.
---

# Several speakers

Use the `MultiAudioSourceVoiceProvider` when one voice plays from several places, like a walkie-talkie, or an announcer heard through speakers around the map. Extra speakers cost very little.

## Set it up

1. Next to **Output Provider** on the `PurrVoicePlayer`, click **New** and pick **MultiAudioSourceVoiceProvider**.
2. Add your Audio Sources to its **Audio Sources** list. Each one keeps its own settings, mixer group and effects.

{% hint style="warning" %}
Put the Audio Sources on other objects than the `PurrVoicePlayer`. With one on the same object, you get an error and hear nothing.
{% endhint %}

## Add and remove speakers

```csharp
public void PickUpRadio(AudioSource radio) =>
    _output.AddAudioSource(radio);

public void DropRadio(AudioSource radio) =>
    _output.RemoveAudioSource(radio);
```

`SetAudioSources` replaces the whole list.

## Next

* [Audio inputs and outputs](README.md): the other providers.
