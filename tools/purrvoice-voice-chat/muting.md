---
description: Mute a player, add push-to-talk, a volume slider per player, deafen and a speaking icon to PurrVoice.
---

# Muting, volume & deafen

The controls players expect from a voice chat are a few fields on the `PurrVoicePlayer`. All of them only change things on your own machine.

## Mute a player

```csharp
_voicePlayer.muted = true;
```

* On **your own player**, nobody hears you anymore, and nothing is sent.
* On **someone else's player**, you stop hearing them. Everyone else still does.

## Push-to-talk

Push-to-talk mutes your own player while the key isn't held:

```csharp
using PurrNet;
using PurrNet.Voice;
using UnityEngine;
using UnityEngine.InputSystem;

public class PushToTalk : NetworkBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private Key _talkKey = Key.V;

    private void Update()
    {
        if (isOwner)
            _voicePlayer.muted = !Keyboard.current[_talkKey].isPressed;
    }
}
```

## Show who is talking

This shows an icon above a player while they talk:

```csharp
using PurrNet.Voice;
using UnityEngine;

public class SpeakingIcon : MonoBehaviour
{
    [SerializeField] private PurrVoicePlayer _voicePlayer;
    [SerializeField] private GameObject _icon;

    private void OnEnable()
    {
        _voicePlayer.onStartedSpeaking += Show;
        _voicePlayer.onStoppedSpeaking += Hide;
        _icon.SetActive(_voicePlayer.isSpeaking);
    }

    private void OnDisable()
    {
        _voicePlayer.onStartedSpeaking -= Show;
        _voicePlayer.onStoppedSpeaking -= Hide;
    }

    private void Show() => _icon.SetActive(true);
    private void Hide() => _icon.SetActive(false);
}
```

The icon matches what you hear, so it stays off for players you muted.

## Change the volume of a player

`volume` runs from 0 to 2, and 1 is normal. Connect it to a slider in your player list:

```csharp
public void OnVolumeSliderChanged(PurrVoicePlayer player, float value)
{
    player.volume = value;
}
```

To make your own voice louder for everyone, raise `preFilterAmplification` on your own player.

## Deafen

`PurrVoicePlayer.deafened` silences everyone for you. Others still hear you, so mute yourself too if deafening should do both, as most voice chat apps do:

```csharp
public void SetDeafened(bool deafened)
{
    PurrVoicePlayer.deafened = deafened;
    _localVoicePlayer.muted = deafened;
}
```

## Next

* [Microphone input](microphone-input.md): let players pick their microphone.
* [Voice Player](voice-player.md): every setting, property and event.
