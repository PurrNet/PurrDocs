---
icon: share-nodes
---

# Data sharing

A project can share anonymous data with PurrNet, or not. The project's owner chooses on the project's **Billing** tab on purrnet.dev, under **Data sharing**, when it is offered. Sharing is on unless the owner turns it off, and the owner can change it at any time. Members see the choice but can't change it.

Your game can ask what the owner chose, so it never records anything the owner said no to.

## Asking from the game

```csharp
var status = await PurrServices.dataSharing.GetStatusAsync();
if (status.success)
{
    _record = status.data.record;
}
// A failed request is no answer, not a "no": keep the answer you had.
```

The answer, a `DataSharingStatus`:

| Field | Meaning |
| --- | --- |
| `dataSharing` | `false` once the owner turned sharing off |
| `record` | whether this project's games should record: the project shares data and recording is on for it. `false` means record nothing, on the server, the host and every client alike |

It uses the project key PurrServices is set up with. The player does not need to be signed in.

## Good to know

- **Ask when recording would start**, and again now and then on a server that runs for a long time: the owner can change the choice at any moment. The answer may be up to **30 seconds** old.
- **A failed request is not a "no".** Offline, an invalid key, or 429 (wait `retryAfterSeconds`) gives no answer: keep using the last one you had.
