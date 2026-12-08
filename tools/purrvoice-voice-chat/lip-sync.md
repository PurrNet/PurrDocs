# Lip Sync

Adding lip syncing to your multiplayer game is now easier than ever. We have some pre-built components to make it as easy as possible for you.

The lip sync is worked out locally on each client from the voice they hear, so nothing extra is sent over the network. It works for your own player using your microphone, and for everyone else using their voice as it comes in.

Under the hood it uses [uLipSync](https://github.com/hecomi/uLipSync), which comes included with PurrVoice. It figures out which mouth shape is being made (A, I, U, E, O and S) along with the volume.

## Sprite

Simply add the **PurrLipSyncSprite** component to your player prefab and give it a reference to the `PurrVoicePlayer` component. From here it needs a **Phoneme Sprite Preset**, which holds the sprites for the different mouth shapes.

Lastly you feed it your sprite renderer, and the rest should be handled from there!

<figure><img src="../../.gitbook/assets/image (44).png" alt="The Purr Lip Sync Sprite component with a voice player, sprite renderer and sprite preset assigned"><figcaption></figcaption></figure>

You can make your own Phoneme Sprite Preset under **Create → PurrNet → Voice → Phoneme Sprite Preset**, or start from the `Hecomi` one in the `Phonemes` folder of PurrVoice. Besides a sprite for each mouth shape, it has a neutral sprite for when the player is quiet. The names of the mouth shapes need to match the ones above.

## Other

For anything else, like blend shapes or animator parameters, simply add the **PurrLipSync** component to your player prefab and give it a reference to the `PurrVoicePlayer` component. From there you can either listen to the event, or read the result yourself.

### onPhonemeChanged

The `onPhonemeChanged` event gives you the current mouth shape, up to 50 times per second (also when it hasn't changed). It's smoothed out a bit so the mouth doesn't flicker, and it's an empty string when the player is quiet.

```csharp
using PurrNet.Voice.LipSync;
using UnityEngine;

public class MouthAnimator : MonoBehaviour
{
    [SerializeField] private PurrLipSync _lipSync;
    [SerializeField] private Animator _animator;

    private void OnEnable() => _lipSync.onPhonemeChanged += OnPhoneme;
    private void OnDisable() => _lipSync.onPhonemeChanged -= OnPhoneme;

    private void OnPhoneme(string phoneme)
    {
        _animator.SetBool("Talking", !string.IsNullOrEmpty(phoneme));
        _animator.SetInteger("Mouth", phoneme switch
        {
            "A" => 1,
            "I" => 2,
            "U" => 3,
            "E" => 4,
            "O" => 5,
            "S" => 6,
            _ => 0
        });
    }
}
```

### Result

There's also a public value called `result`, which holds the latest `LipSyncInfo`. You can use this if you want more control, like blending between multiple blend shapes.

| Field | Description |
| --- | --- |
| `phoneme` | The most likely mouth shape right now, without any smoothing. |
| `volume` | The volume, from 0 to 1. |
| `rawVolume` | The volume before it's been normalized. |
| `phonemeRatios` | A `Dictionary<string, float>` with how much each mouth shape matches. |

```csharp
var info = _lipSync.result;
if (info.phonemeRatios != null && info.phonemeRatios.TryGetValue("A", out float a))
    _faceMesh.SetBlendShapeWeight(_mouthOpenIndex, a * info.volume * 100f);
```

### Inheriting from PurrLipSync

You can also make your own component by inheriting from `PurrLipSync` and overriding `OnPhonemeChanged`. This is how `PurrLipSyncSprite` works as well.

```csharp
using PurrNet.Voice.LipSync;
using UnityEngine;

public class PurrLipSyncScale : PurrLipSync
{
    [SerializeField] private Transform _mouth;

    protected override void OnPhonemeChanged(string phoneme)
    {
        float open = string.IsNullOrEmpty(phoneme) ? 0.1f : 1f;
        _mouth.localScale = new Vector3(1f, open, 1f);
    }
}
```

## Profiles

uLipSync uses a profile to recognize the mouth shapes. By default the PurrVoice components use the sample profile from uLipSync, which should work well for most voices. If you want to look at the others (male and female), they're in the `Externals/uLipSync/Assets/Profiles` folder of PurrVoice.

## PurrLobby

If you use [PurrLobby](../purrlobby/in-game.md#lobby-players-and-voice), it can pass the lip sync on to the player list in the lobby, so the avatars there move their mouths too.
