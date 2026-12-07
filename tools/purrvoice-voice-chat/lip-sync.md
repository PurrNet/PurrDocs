# Lip Sync

PurrVoice can move a character's mouth along with their voice. Lip sync is worked out on every machine from the voice it plays, so nothing extra is sent over the network. It works for your own player (from your microphone) and for everyone else (from their incoming voice).

Lip sync is built on [uLipSync](https://github.com/hecomi/uLipSync), which ships inside PurrVoice. It detects the mouth shape being spoken (the vowels `A`, `I`, `U`, `E`, `O`, plus `S` for sibilants) and the volume.

## Sprite mouths

For 2D characters, or any mouth made of swappable sprites, use **PurrLipSyncSprite**:

1. Add **PurrLipSyncSprite** to your player prefab.
2. Assign the prefab's **PurrVoicePlayer**.
3. Assign the **Sprite Renderer** that shows the mouth.
4. Assign a **Phoneme Sprite Preset**.

<figure><img src="../../.gitbook/assets/image (44).png" alt="The Purr Lip Sync Sprite component with a voice player, sprite renderer and sprite preset assigned"><figcaption></figcaption></figure>

A **Phoneme Sprite Preset** maps each phoneme to a mouth sprite, plus a neutral sprite for silence. Create one with **Create → PurrNet → Voice → Phoneme Sprite Preset**, or start from the `Hecomi` preset in PurrVoice's `Phonemes` folder. Phoneme names must match the profile's, which are `A`, `I`, `U`, `E`, `O` and `S` with the default profile.

## Anything else

For 3D blend shapes, animator parameters or your own setup, use **PurrLipSync** and react to its results. Add it to your prefab and assign the **PurrVoicePlayer**, then either listen to the event or read the result directly.

### Phoneme changes

`onPhonemeChanged` is raised on the main thread up to 50 times per second, also when the phoneme stays the same. It passes the current phoneme, smoothed over the last few readings so the mouth doesn't flicker. It's an empty string while the player is quiet.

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

### Raw results

`result` holds the latest `LipSyncInfo` for finer control, such as blending several blend shapes:

| Field | Description |
| --- | --- |
| `phoneme` | The most likely phoneme right now, unsmoothed. |
| `volume` | Normalized volume, 0 to 1. |
| `rawVolume` | Volume before normalizing. |
| `phonemeRatios` | A `Dictionary<string, float>` with how strongly each phoneme matches. |

```csharp
var info = _lipSync.result;
if (info.phonemeRatios != null && info.phonemeRatios.TryGetValue("A", out float a))
    _faceMesh.SetBlendShapeWeight(_mouthOpenIndex, a * info.volume * 100f);
```

### Subclassing

You can also inherit from `PurrLipSync` and override `OnPhonemeChanged(string phoneme)`, which is how `PurrLipSyncSprite` is built:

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

uLipSync recognizes phonemes using a profile. PurrVoice's lip sync components use the sample profile that ships with uLipSync by default, which works well for most voices. The other bundled profiles (male, female) live in PurrVoice's `Externals/uLipSync/Assets/Profiles` folder.

## Lip sync in PurrLobby

With PurrVoice installed, [PurrLobby](../purrlobby/in-game.md#lobby-players-and-voice) can forward phoneme changes from a `PurrLipSync` to the player's row in the lobby UI, driving the avatar's mouth.
