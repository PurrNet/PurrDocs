---
description: Sync the bones of a skinned mesh with PurrNet Lion, for ragdolls, IK and procedural animation.
icon: bone
---

# Network Bones

Network Bones syncs every bone of a skinned mesh: position, rotation and scale. Use it when something other than an Animator moves the bones, such as a ragdoll, IK or procedural animation.

If an Animator moves them, use [Network Animator](network-animator.md) instead. It sends much less.

{% hint style="info" %}
This component was contributed by [Resolute Games](https://resolutegames.com/).
{% endhint %}

## Add it

1. Add a **Network Bones** to the object with the `SkinnedMeshRenderer`, or to a parent of it (**Add Component > PurrNet > Network Bones**). It finds the bones by itself.
2. Drag bones that no renderer uses, such as an IK target or a weapon mount, into **Extra Bones**.
3. Move the bones only on the machine that controls the object. The others see them move.

<figure><img src="../.gitbook/assets/NetworkBonesComponent.png" alt=""><figcaption><p>The Network Bones component with its default values</p></figcaption></figure>

## Settings

Everything except **Owner Auth** is fixed once the object has spawned.

| Setting | Default | What it does |
| --- | --- | --- |
| Owner Auth | On | The owner moves the bones. When off, or when nobody owns the object, the server does. |
| Send Rate Per Second | 10 | Updates per second, from 1 to 128. Higher is smoother and sends more. |
| Extra Bones | Empty | More bones to sync. |
| Position Accuracy | 0.01 | Positions are rounded to this many meters. A larger step sends less. |
| Angle Accuracy | 0.5 | Rotations are rounded to this many degrees. |
| Scale Accuracy | 0.05 | Scales are rounded to this. |
| Min / Max Buffer Size | 2 / 3 | How many updates other machines keep to smooth with. More hides a bad connection better, and shows the bones later. |

## Good to know

* **Still bones send nothing.** Only bones that moved since the last update are sent.
* **The same skeleton everywhere.** Every machine needs the same bones on the object. If they differ, Lion logs an error and ignores the update.
* **Lost packets.** A lost update isn't sent again. The next one replaces it.

## Next

* [Network Animator](network-animator.md): sync animations that an Animator plays.
* [Bandwidth Profiler](../systems-and-modules/bandwidth-profiler.md): see how much your bones send.
