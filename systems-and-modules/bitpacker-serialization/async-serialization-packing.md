---
description: Wait for something, such as a download or an asset, before a type is sent or before the RPC that carries it runs.
---

# Async Serialization

Sometimes a type can't be sent as it is, for example because the receiver has to load an asset first. With `IAsyncPackable`, a type can wait for that. The RPC that carries it runs when it's ready.

For Addressables, [this exists already](../addressables/addressable-rpcs.md).

## Load something when it arrives

This type sends the address of an image. The receiver downloads it before the RPC runs:

```csharp
public struct WebImage : IAsyncPackable
{
    public string url;
    [DontPack] public Texture2D texture;

    // On the sender, before it's sent
    public ValueTask<IAsyncPackable> PrepareForPackAsync()
    {
        return new ValueTask<IAsyncPackable>(this);
    }

    // On the receiver, before the RPC runs
    public async ValueTask<IAsyncPackable> PrepareAfterUnpackAsync()
    {
        using var request = UnityWebRequestTexture.GetTexture(url);
        var operation = request.SendWebRequest();

        while (!operation.isDone)
            await Task.Yield();

        if (request.result == UnityWebRequest.Result.Success)
            texture = DownloadHandlerTexture.GetContent(request);

        return this;
    }
}
```

`[DontPack]` keeps the texture out of the message, as the receiver gets it from the address. Both methods return the type itself after they have changed it.

## Use it in an RPC

```csharp
[ObserversRpc]
private void ShowPoster(WebImage image)
{
    if (image.texture)
        poster.material.mainTexture = image.texture;
}
```

## Good to know

* **It works in RPCs only.** A SyncVar or a broadcast doesn't wait.
* **Check the result.** If the download fails, the RPC still runs, without the texture.

## Next

* [Addressable RPCs](../addressables/addressable-rpcs.md): send a reference to an asset that the receiver loads.
* [Send your own types](networking-custom-classes-structs-and-types.md): everything that doesn't have to wait.
