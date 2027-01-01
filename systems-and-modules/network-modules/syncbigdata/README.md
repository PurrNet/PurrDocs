---
description: Send large data such as images, maps or saves to every player with SyncBigData, at a speed you choose.
---

# SyncBigData

SyncBigData sends large data in small pieces, so the rest of your game keeps running smoothly. Use it for images, custom maps or replays. You set the data and how fast to send it, and players who join later get it too.

## Pick one

| Module | Give it | Players get |
|---|---|---|
| `SyncBigData` | A byte array | The bytes |
| `SyncRawFile` | A file path | The bytes of the file |
| [`SyncTextureFile`](synctexturefile.md) | A path to an image | A `Texture2D` |
| `SyncSpriteFile` | A path to an image | A `Sprite` |
| `SyncTextureAsset` | A `Texture2D` | A `Texture2D` |

## Send bytes

Set the data on the server after the object has spawned:

```csharp
private SyncBigData map = new(maxKBPerSec: 100);

protected override void OnSpawned()
{
    map.onSyncStatusChanged += OnStatusChanged;
}

// Call this on the server
private void ShareMap(byte[] bytes)
{
    map.SetData(bytes);
}

private void OnStatusChanged(SyncStatus status)
{
    if (status.isDone)
        LoadMap(map.data);
    else
        Debug.Log($"Loading the map: {status.percent:P0}");
}
```

`ClearData()` removes the data for everyone.

## Options

| Option | Default | What it does |
|---|---|---|
| `ownerAuth` | `false` | The owner sets the data, not the server |
| `maxKBPerSec` | `15` | The most it sends per second. You can also change it later |
| `ownerOnly` | `false` | Only the owner [gets the data](../owner-only.md) |
| `maxSizeMB` | `512` | The largest data it takes. Set it as a property or in the Inspector |

## Write your own type

To turn the bytes of a file into something else, inherit from `SyncFile<T>`:

```csharp
[Serializable]
public class SyncTextFile : SyncFile<string>
{
    public override void FromBytes(
        ArraySegment<byte> bytes, ref string content)
    {
        content = Encoding.UTF8.GetString(bytes);
    }
}
```

For a Unity asset that is already loaded, inherit from `SyncAsset<T>` and write `GetBytes` as well.

## Good to know

* **It's compressed for you** before it's sent.
* **If the owner loses ownership while sending**, the upload stops and the last complete data stays. If they disconnect, the incomplete data is cleared.
* **A player who reconnects** gets the latest data from the server again.
* **`SyncTextureAsset` sends a JPG**, so transparency is lost. The texture needs **Read/Write** turned on in its import settings.

## Next

* [SyncTextureFile](synctexturefile.md): share a player's avatar.
* [Network Assets](../../network-manager/network-assets.md): refer to assets that every player already has, without sending them.
