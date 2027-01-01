---
description: Components for PurrNet Lion that sync movement, physics, animations, sound and more, without code.
icon: unity
---

# Plug n' play components

Add one of these components to an object, and Lion syncs that part of it for you. You find them all under **Add Component > PurrNet**.

| To sync | Add |
| --- | --- |
| Movement: position, rotation, scale and parent | [Network Transform](network-transform.md) |
| A Rigidbody that players push and throw | [Network Rigidbody](network-rigidbody.md) or [Network Rigidbody 2D](network-rigidbody-2d.md) |
| Animations played by an Animator | [Network Animator](network-animator.md) |
| Bones that no Animator moves, such as a ragdoll | [Network Bones](network-bones.md) |
| Sound | [Network Audio Source](network-audio-source.md) |
| Rounds, phases and other states of your game | [Network State Machine](state-machine-auto-networked.md) |
| Values of any component, without a script | [Network Reflection](network-reflection-auto-sync.md) |

[Network Ownership Toggle](network-ownership-toggle.md) syncs nothing. It turns objects and components on or off depending on who owns the object, such as a camera only its player should have.

## Good to know

* **Owner Auth.** Most of these components have this setting. When it's on, the object's owner controls it. When it's off, only the server does. See [Owner Auth](../terminology/owner-auth.md).
* **Your own values.** For health, ammo or a name, write a script with a [SyncVar](../systems-and-modules/network-modules/sync-types/syncvar.md).
