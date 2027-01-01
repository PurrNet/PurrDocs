---
description: Share an avatar texture from a file and update the image when it arrives.
---

# SyncTextureFile

A SyncTextureFile sends an image file to every player and gives them a `Texture2D`. Use it for avatars, logos or other images that players pick from their disk.

## Share a player's avatar

The owner sets the path to a file. Every player gets the texture in `onDataChanged`:

```csharp
[SerializeField] private RawImage avatarImage;
[SerializeField] private SyncTextureFile avatar = new(ownerAuth: true);

protected override void OnSpawned()
{
    avatar.onDataChanged += ShowAvatar;
}

private void PickAvatar(string path)
{
    if (isOwner)
        avatar.filePath = path;
}

private void ShowAvatar(Texture2D texture)
{
    avatarImage.texture = texture;
}
```

With `[SerializeField]` you see it in the Inspector, with its settings and how much has arrived:

<figure><img src="../../../.gitbook/assets/image (1) (1) (1).png" alt="A SyncTextureFile in the Inspector"><figcaption></figcaption></figure>

## Good to know

* **Only the image is sent,** not the path. Other players don't need the file.
* **A path without a file** clears the image. The texture is then `null`.
* **`avatar.content`** is the last texture that arrived.
* **It uses 15 KB per second** unless you set `maxKBPerSec`. An image of 300 KB then takes about 20 seconds.

## Next

* [SyncBigData](README.md): sprites, raw files, and writing your own type.
* [Ownership](../../network-identity/ownership.md): who can set the image.
