---
description: Turn components and objects on or off with PurrNet Lion, depending on who owns the object.
icon: user-police
---

# Network Ownership Toggle

Network Ownership Toggle turns components and objects on for the [owner](../systems-and-modules/network-identity/ownership.md) and off for everyone else, or the other way around. Use it on a player prefab, for a camera or an input script that only its own player should have.

## Add it

1. Add a **Network Ownership Toggle** to the prefab (**Add Component > PurrNet > Network Ownership Toggle**).
2. Drag scripts, colliders and renderers into **Components**, and whole objects into **Game Objects**.
3. Set the toggle on the right of each one. On means "only for the owner". Off means "only for everyone else".

<figure><img src="../.gitbook/assets/image (33).png" alt="Network Ownership Toggle with a script and an object"><figcaption><p>The owner gets the movement script. Everyone else sees the name above the player.</p></figcaption></figure>

## Good to know

* **Nobody owns it.** Then the server counts as the owner.
* **The owner changes.** Everything switches over by itself.
* **Before it spawns**, everything is set as for someone who isn't the owner.
* **Apply In Late Update.** Turn this on if the owner changes right after the object spawns, and you see things switch on and off for a moment.

## Only on the server

If it matters who runs the server instead of who owns the object, use **Network Server Toggle**. You list what the server turns on and what it turns off. On clients it's the other way around. It switches once, when the object spawns.

## Next

* [Setting up a player](../guides/setting-up-a-player.md): use it for the camera of each player.
* [Ownership](../systems-and-modules/network-identity/ownership.md): give an object to a player.
