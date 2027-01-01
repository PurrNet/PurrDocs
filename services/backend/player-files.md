---
icon: file
description: Upload and download files for each player, such as a save slot, a replay or a screenshot.
---

# Player files

Save files for each player: a save slot, a replay, a screenshot. A file is any bytes under a name. For small values such as settings, use [player data](player-data.md).

## Upload and download

```csharp
var files = PurrServices.files;

// Replaces a file with the same name
var uploaded = await files.UploadAsync("slot1.sav", bytes);
if (!uploaded.success) Debug.LogError(uploaded.error);

var downloaded = await files.DownloadAsync("slot1.sav");
if (downloaded.success)
    LoadGame(downloaded.data);   // byte[]
else if (downloaded.errorCode == PlayerDataErrors.NotFound)
    StartNewGame();
```

You can add a content type: `UploadAsync("shot.png", png, "image/png")`.

## Show the save slots

`ListAsync` gives you the names, sizes and dates without downloading the files:

```csharp
var list = await files.ListAsync();
foreach (var file in list.data.files)
    Debug.Log($"{file.name}: {file.size} bytes, {file.updatedAt}");

await files.DeleteAsync("slot1.sav");
```

## Download only what changed

Each file has an `etag`, the SHA-256 of its content. Keep it next to your local copy, and the file is only downloaded again if it changed:

```csharp
var result = await files.DownloadIfChangedAsync("slot1.sav", savedEtag);
if (result.success && !result.data.unchanged)
{
    LoadGame(result.data.data);
    savedEtag = result.data.etag;
}
```

## Let other players download a file

By default, only the player and your servers can read a file. Upload it as public to share it with every signed-in player of your game:

```csharp
await files.UploadAsync("emblem.png", png, "image/png",
    PlayerVisibility.Public);

// Another player
var emblem = await PurrServices.players.Files(otherPlayerId)
    .DownloadAsync("emblem.png");
```

If you leave the visibility out, an upload keeps what the file had.

## Good to know

* **A player can have 20 files of up to 5 MiB each, and 50 MiB in total.** An upload past that fails with `file_limit`, `body_too_large` or `byte_limit`, and the old file stays.
* **`server.` and `private.` files work like [player data](player-data.md#values-the-player-cant-change).** The player can only read a `server.` file, and can't see a `private.` one.
* **File names** have 1 to 64 letters, digits, `.`, `_` or `-`, and start with a letter or digit.
* **If a file is being replaced while you download it,** you get `file_changing`. Try again a second later.
* **A file is always served as a download,** so it can't run as a web page in a browser.

## Next

* [Access policy](access-policy.md): choose which files players can change.
* [Game servers](game-servers.md): read and write any player's files.
* [Limits & errors](limits-and-errors.md): every limit and error code.
