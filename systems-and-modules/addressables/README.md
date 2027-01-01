---
icon: address-book
description: Use Unity Addressables with PurrNet Lion. Spawn prefabs, load scenes and send asset references over the network.
---

# Addressables

With [Unity's Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@latest), assets are loaded when you need them, not all at the start. Lion can spawn them, load them as scenes and send references to them. This turns on by itself when the Addressables package is in your project.

{% embed url="https://youtu.be/4fNVI2YI2t0" %}

## What you can do

| You want to | Read |
|---|---|
| Spawn a networked prefab that is an Addressable | [Spawning & despawning](addressable-spawning-and-despawning.md) |
| Load an Addressable scene for the players | [Scene handling](addressable-scene-handling.md) |
| Tell other players which asset to use, such as a skin or a sound | [Addressable RPCs](addressable-rpcs.md) |

Every player needs the same Addressables content. Lion sends which asset it is, not the asset.
