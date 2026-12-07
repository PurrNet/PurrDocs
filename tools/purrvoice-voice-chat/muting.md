# Muting, volume & deafen

## Muting

Every `PurrVoicePlayer` has a **Muted** toggle, also available from code as `muted`. What it does depends on whose player it is:

* **Your own player:** nothing is sent. The microphone audio isn't processed or sent over the network at all, so muting also saves bandwidth and CPU.
* **Someone else's player:** you stop hearing them. Their audio still arrives, it just isn't played on your machine. Other players still hear them.

```csharp
[SerializeField] private PurrVoicePlayer _voicePlayer;

private void SetMute(bool mute)
{
    _voicePlayer.muted = mute;
}
```

Muting your own player drops any audio that was still waiting to be sent, so nothing said just before the mute goes out after it.

### Push-to-talk

Push-to-talk is muting your own player whenever the key isn't held. With the Input System:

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

`volume` sets how loud a player is heard **on your machine**, from `0` to `2`, with `1` as normal. It's local only, which makes it right for a per-player volume slider in a player list.

```csharp
public void OnVolumeSliderChanged(PurrVoicePlayer player, float value)
{
    player.volume = value;
}
```

To change how loud **your** voice is for everyone, use **Pre Filter Amplification** or **Post Filter Amplification** on your own player instead. See [Voice Player](voice-player.md).

## Deafen

`PurrVoicePlayer.deafened` is a static toggle that silences every other player on your machine at once. Your own voice is still sent, so set `muted` on your own player too if deafening should also mute you, as most voice chat apps do.

```csharp
public void SetDeafened(bool deafened)
{
    PurrVoicePlayer.deafened = deafened;
    _localVoicePlayer.muted = deafened;
}
```

Deafen resets to `false` when entering Play Mode.

## Speaking indicators

Muted and deafened players never count as speaking on your machine, so `isSpeaking`, `onStartedSpeaking` and `onStoppedSpeaking` always match what you actually hear. See [Voice Player](voice-player.md#example-a-speaking-indicator).
