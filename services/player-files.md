---
icon: file
---

# Player files

Saved files of the signed-in player: a save slot, a replay, a screenshot. Any bytes, under a name.

| | |
| --- | --- |
| Files per player | **20** |
| Size of one file | **5 MiB** |
| All of a player's files together | **50 MiB** |
| File names | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit |
| Requests | **120 per player per minute**, shared with player data |

## Upload, download, list, delete

```csharp
var files = PurrServices.instance.files;

var uploaded = await files.UploadAsync("slot1.sav", bytes);               // replaces a file of the same name
var shot = await files.UploadAsync("shot.png", png, "image/png");          // content type is optional

var downloaded = await files.DownloadAsync("slot1.sav");
if (downloaded.success) Load(downloaded.data);                            // byte[]
else if (downloaded.errorCode == PlayerDataErrors.NotFound) StartNewGame();

var list = await files.ListAsync();                                       // names, sizes and hashes, no bytes
foreach (var file in list.data.files)
    Debug.Log($"{file.name}: {file.size} bytes, {file.contentType}, {file.updatedAt}");

await files.DeleteAsync("slot1.sav");
```

`PlayerFileInfo` also has `visibility`: see below. `PlayerFileInfo.etag` is the SHA-256 of the content, in lower-case hex. Keep it with the copy you saved, and download with it the next time: the file only crosses the network if it changed.

```csharp
var result = await files.DownloadIfChangedAsync("slot1.sav", savedEtag);
if (result.success && !result.data.unchanged)
{
    Load(result.data.data);
    savedEtag = result.data.etag;
}
```

## When a player is full

| `errorCode` | Status | Means |
| --- | --- | --- |
| `body_too_large` | 413 | this file is over 5 MiB |
| `file_limit` | 403 | the player already has 20 files |
| `byte_limit` | 403 | this upload would take the player's files over 50 MiB |

Replacing a file counts its new size, not both. A refused upload changes nothing: the old file is still there.

## Files the player must not change

The [access policy](access-policy.md) covers files too. With nothing configured, `server.*` files are read-only for the player (an authoritative save your server writes), `private.*` files do not exist for them, and everything else is theirs.

## Files other players may download

A file is owner-only unless it is uploaded as public. Pass a visibility with the upload; an upload without one keeps what the file had (owner-only for a new file):

```csharp
await PurrServices.instance.files.UploadAsync("emblem.png", png, "image/png", PlayerVisibility.Public);

// Another player's client, by their player id:
var files = PurrServices.instance.players.Files(otherPlayerId);
var list = await files.ListAsync();                         // their public files only
var emblem = await files.DownloadAsync("emblem.png");      // not_found when it is missing or not public
```

On the wire the upload is `PUT /api/player/files/<name>?visibility=public` (`owner` or `public`; any other value is 400 `invalid_visibility`). `players.Files(id)` only reads (`ListAsync`, `DownloadAsync`, `DownloadIfChangedAsync`), and the access policy keeps the last word exactly as for [values](player-data.md#values-other-players-may-read): a `private.*` file is never shown to another player, whatever its visibility, and only your server makes a `server.*` file public. Downloads by other players are served with the same safe headers as the player's own.

## Good to know

- The content type you upload with is kept and sent back on download. Anything that is not a plain `type/subtype` is stored as `application/octet-stream`.
- Files are always served as downloads, never shown as a web page: a player's upload can't run in a browser.
- Every download is checked against the stored hash. If a file is being replaced at that moment, the answer is 503 `file_changing`: try again a second later.
- Files are not meant to be big assets: there is no direct download from storage yet, which is why a file is at most 5 MiB.
