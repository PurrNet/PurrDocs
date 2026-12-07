# Muting, volume & deafen

## Muting

Handling muting with the `PurrVoicePlayer` is simple. There's a **Muted** bool in the inspector, and what it does depends on whose player it is.

**Locally muted:** If you mute your own player, no audio is sent over the network, and no processing happens at all.

**Remote muted:** If you mute someone else's player, you just won't play back their audio. Everyone else can still hear them.

You can easily handle this through script like so:

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer;

private void SetMute(bool mute)
{
    _voicePlayer.muted = mute;
}
```

When you mute yourself, anything that was still waiting to be sent is thrown away, so nothing you said right before muting slips through.

### Push-to-talk

Push-to-talk is really just muting your own player while the key isn't held down. Here's an example using the Input System:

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
        if (!isOwner)
            return;

        _voicePlayer.muted = !Keyboard.current[_talkKey].isPressed;
    }
}
```

## Volume

With `volume` you can change how loud you hear a specific player, from 0 to 2, where 1 is normal. This only affects you, so it's perfect for a volume slider per player in something like a player list.

```csharp
public void OnVolumeSliderChanged(PurrVoicePlayer player, float value)
{
    player.volume = value;
}
```

If you instead want to change how loud your own voice is for everyone, use the Pre Filter Amplification or Post Filter Amplification on your own player. See [Voice Player](voice-player.md).

## Deafen

`PurrVoicePlayer.deafened` lets you stop hearing everyone at once. Your own voice will still be sent though, so if you want deafening to mute you as well (like most voice chat apps do), mute your own player along with it:

```csharp
public void SetDeafened(bool deafened)
{
    PurrVoicePlayer.deafened = deafened;
    _localVoicePlayer.muted = deafened;
}
```

Deafen is reset whenever you enter play mode.

## Speaking indicators

Players you've muted, or everyone while you're deafened, won't count as speaking for you. So `isSpeaking`, `onStartedSpeaking` and `onStoppedSpeaking` always match what you actually hear. There's an example of a speaking indicator on the [Voice Player](voice-player.md#speaking-indicator-example) page.
