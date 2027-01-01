---
description: What the Everyone option in PurrNet Lion's Network Rules allows, and when it is safe to use.
---

# Client Auth/Everyone (Unsafe)

**Everyone** is an option in your [Network Rules](../systems-and-modules/network-manager/network-rules.md). An action set to **Everyone**, such as spawning, can be done by every player and by the server. The **Unsafe** preset uses it for almost everything.

It is the quickest way to build something, because nobody has to ask the server first. It also lets a cheater do anything to everyone.

* **Use it** for prototypes, and for games between friends who trust each other.
* **Don't use it** for anything a player could gain from, such as points or items. Use [Server Auth](server-auth-safe.md) and check the request on the server.
* **To let players change only what is theirs,** use [Owner Auth](owner-auth.md).
