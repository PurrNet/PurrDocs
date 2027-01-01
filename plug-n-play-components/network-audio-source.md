---
description: Sync an AudioSource with PurrNet Lion, so every player hears the same sound.
icon: megaphone
---

# Network Audio Source

Network Audio Source syncs an `AudioSource`. Use it for sounds that start and stop during the game, such as a jukebox, an engine or a siren.

## Add it

1. Add a **Network Audio Source** next to the Audio Source (**Add Component > PurrNet > Network Audio Source**).
2. Leave **Owner Auth** on if the owner controls the sound. Turn it off if the server does. When nobody owns the object, the server always does.
3. Add every clip it plays to your [Network Assets](../systems-and-modules/network-manager/network-assets.md), also the one set on the prefab. Other players don't hear a clip that isn't in the list.

## Play a sound

Use it like an Audio Source, on the machine that controls it. On the others, these calls do nothing:

```csharp
using PurrNet;
using UnityEngine;

public class Jukebox : NetworkBehaviour
{
    [SerializeField] private NetworkAudioSource _audio;
    [SerializeField] private AudioClip _song;
    [SerializeField] private AudioClip _coin;

    // Call it on the server, with Owner Auth off
    public void InsertCoin()
    {
        _audio.PlayOneShot(_coin);
        _audio.volume = 0.8f;
        _audio.Play(_song);
    }
}
```

| Member | What it does |
| --- | --- |
| `Play()`, `Play(clip)` | Plays from the start, with a new clip if you give one |
| `PlayOneShot(clip, volume)` | Plays a clip once, over what is playing |
| `Pause()`, `UnPause()`, `Stop()` | Pauses, continues or stops |
| `clip`, `volume`, `pitch`, `loop`, `mute` | The same as on an Audio Source |
| `spatialBlend`, `minDistance`, `maxDistance` | The same as on an Audio Source |
| `time` | Where in the clip it is, in seconds. Set it to jump there |
| `isPlaying` | Whether it's playing on this machine |

Other settings of the Audio Source aren't synced. Set them on the prefab.

## Good to know

* **Players who join later** hear what is playing, from where it is now, if the server controls the sound. If a client controls it, they only hear what is played after they joined.
* **Fading.** You can change `volume` or `pitch` every frame. It's sent once per tick at most.
* **For a sound that belongs to an action**, such as a shot, you don't need this component. Play it on a normal Audio Source in the [ObserversRpc](../systems-and-modules/remote-procedure-call-rpc/README.md) that shows the shot.

## Next

* [Network Assets](../systems-and-modules/network-manager/network-assets.md): the list your clips have to be in.
* [Network Reflection](network-reflection-auto-sync.md): sync a setting that isn't in the table.
