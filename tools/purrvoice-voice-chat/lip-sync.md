---
description: Move the mouth of a character with the voice of its player, with sprites, blend shapes or an Animator.
---

# Lip sync

Move the mouth of a character with the voice of its player. PurrVoice works out the mouth shape from the voice you hear, so nothing extra is sent.

## With sprites

1. Add a **PurrLipSyncSprite** component to your player prefab and assign the `PurrVoicePlayer` and your sprite renderer.
2. Assign the `Hecomi` preset from the `Phonemes` folder of PurrVoice, or create your own under **Create → PurrNet → Voice → Phoneme Sprite Preset**.

<figure><img src="../../.gitbook/assets/image (44).png" alt="The Purr Lip Sync Sprite component with a voice player, sprite renderer and sprite preset assigned"><figcaption></figcaption></figure>

A preset has a sprite for each of the mouth shapes `A`, `I`, `U`, `E`, `O` and `S`, and a neutral one for silence.

## With an Animator

Add a **PurrLipSync** component, assign the `PurrVoicePlayer`, and listen to `onPhonemeChanged`:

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
        _animator.SetInteger("Mouth", phoneme switch
        {
            "A" => 1,
            "I" => 2,
            "U" => 3,
            "E" => 4,
            "O" => 5,
            "S" => 6,
            _ => 0 // silence
        });
    }
}
```

It runs up to 50 times per second, also when the shape stays the same.

## With blend shapes

To blend between shapes, read `result` every frame. This opens the mouth with the `A` shape:

```csharp
private void Update()
{
    var info = _lipSync.result;
    if (info.phonemeRatios != null &&
        info.phonemeRatios.TryGetValue("A", out float a))
        _face.SetBlendShapeWeight(_mouthOpen, a * info.volume * 100f);
}
```

| Field of `result` | What it is |
| --- | --- |
| `phoneme` | The most likely mouth shape, without smoothing. |
| `phonemeRatios` | How much each mouth shape matches, by name. |
| `volume` | From 0 to 1. |
| `rawVolume` | The volume as measured. |

## Good to know

* **Your own component.** Inherit from `PurrLipSync` and override `OnPhonemeChanged(string phoneme)`, as `PurrLipSyncSprite` does.
* **Other voices.** The mouth shapes are recognized by [uLipSync](https://github.com/hecomi/uLipSync), which is part of PurrVoice. If they look off, try the male or female profile in `Externals/uLipSync/Assets/Profiles`.
* **In the lobby.** [PurrLobby](../purrlobby/voice-in-the-lobby.md) can move the mouths of the avatars in its player list.

## Next

* [Filters](filters.md): a noise filter keeps the mouth still while nobody talks.
