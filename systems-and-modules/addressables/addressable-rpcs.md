---
description: Send an Addressable asset reference in an RPC. The other players load the asset before the method runs.
---

# Addressable RPCs

An RPC can carry a reference to an Addressable asset, such as a skin, a sound or an effect. The receiver loads the asset first, then the method runs.

## Send a reference

Use `NetworkAddressable` as the type of the parameter, and pass any `AssetReference`:

```csharp
[SerializeField] private AssetReferenceT<AudioClip> victorySound;
[SerializeField] private AudioSource speaker;

// Call this on the server
private void Win()
{
    PlaySound(victorySound);
}

[ObserversRpc]
private void PlaySound(NetworkAddressable sound)
{
    if (sound.IsValid)
        speaker.PlayOneShot((AudioClip)sound.Asset);
}
```

| Property | What it is |
|---|---|
| `Asset` | The loaded asset |
| `IsValid` | Whether it has loaded |

## Good to know

* **The method can run a little later** the first time, as the asset has to load.
* **To spawn a networked prefab**, you don't need an RPC. See [Spawning & despawning](addressable-spawning-and-despawning.md).

## Next

* [Async serialization](../bitpacker-serialization/async-serialization-packing.md): do the same for your own types.
* [Remote Procedure Calls](../remote-procedure-call-rpc/README.md): the three kinds of RPCs and their options.
