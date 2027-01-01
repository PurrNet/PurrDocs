---
icon: share-nodes
description: A project can share anonymous usage data with PurrNet. How to turn it off, and how your game asks before it records.
---

# Data sharing

A project can share anonymous usage data with PurrNet. It is on until the project's owner turns it off.

To change it, open your project on the [dashboard](https://purrnet.dev/dashboard), go to **Membership** and use the switch next to **Data sharing**. Only the owner can change it. If there is no switch, data sharing isn't offered to your project.

## Ask from your game

If your game records something itself, ask first whether the project wants recordings:

```csharp
var status = await PurrServices.dataSharing.GetStatusAsync();
if (status.success)
    _record = status.data.record;
// Without an answer, keep the last one you had
```

| Field | Meaning |
| --- | --- |
| `record` | Whether to record. When it is `false`, record nothing on the server, the host or a client. |
| `dataSharing` | `false` after the owner turned data sharing off. |

The player doesn't have to be signed in.

## Good to know

* **Ask when a recording would start.** On a server that runs for a long time, ask again now and then, because the owner can change it at any moment. An answer can be up to 30 seconds old.
* **A failed request isn't a "no".** Without a connection, or after too many requests, keep using the last answer you had.

## Next

* [Services](README.md): what PurrNet hosts for your game.
