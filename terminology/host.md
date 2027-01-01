---
description: What a host is in PurrNet Lion, and why some of your code runs twice on it.
---

# Host

A host is a player who is also the server. When you press Play in the editor, you are a host by default.

A host runs both sides on one machine, so everything with an `asServer` parameter runs twice there: once for the server and once for the client.

| | `OnSpawned(true)` | `OnSpawned(false)` |
| --- | --- | --- |
| Dedicated server | Yes | |
| Client | | Yes |
| Host | Yes | Yes |

Use `asServer` to split the work:

```csharp
protected override void OnSpawned(bool asServer)
{
    if (asServer)
        SetupServerSide();
    else
        SetupClientSide();
}
```

* **On the server side:** spawning, damage, score and other rules of your game.
* **On the client side:** input, camera, UI, sound and effects.

If code should run only once, use `OnSpawned()` without a parameter. A host calls that one once.

## Good to know

* **Something happens twice on the host?** If input is sent twice or a sound plays twice, your code probably doesn't check `asServer`.
* **`asServer` doesn't mean "is this a host".** It says which side this call is for. To ask whether this machine is a host, use `isHost`.
