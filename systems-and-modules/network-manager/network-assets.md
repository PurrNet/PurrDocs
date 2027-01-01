---
description: List project assets such as materials, sprites and ScriptableObjects, so PurrNet Lion can send them in RPCs and synced values.
---

# Network Assets

With a Network Assets list, you can send an asset in an RPC or a [SyncVar](../network-modules/sync-types/syncvar.md): a material, a sprite, an audio clip or a ScriptableObject. You only need the list if your game does that.

{% embed url="https://youtu.be/fj61Q8NEL9o" %}

## Create the list

1. On your [Network Manager](README.md), click **New** next to **Network Assets**.
2. Under **Filter Types**, tick the types you want to send, for example **Material**. If a type you added is missing, click **Refresh Type List**.
3. Set **Folder / Scene** to where those assets are, and click **Generate**. With **Auto generate** on, the list updates by itself when your assets change.

You can also drag assets into the list by hand. A large list can link other Network Assets.

## Send an asset

Use the asset as a parameter. Only its number in the list is sent, not the asset itself:

```csharp
using PurrNet;
using UnityEngine;

public class PaintedWall : NetworkBehaviour
{
    [SerializeField] private Renderer _renderer;

    [ObserversRpc(runLocally: true)]
    public void SetMaterial(Material material)
    {
        _renderer.sharedMaterial = material;
    }
}
```

## Good to know

* **An asset that isn't in the list can't be sent.** A warning in the sender's console names it.
* **The list has to match.** Make a new build for every player after you change it.
* **Prefabs you spawn have their own list**, [Network Prefabs](network-prefabs.md).
* **Your own serialization still works.** The list is only used for types that have none.

## Next

* [Scene Scoped Prefabs & Assets](scene-scoped-prefabs-and-assets.md): load a level's assets only with that level
* [Remote Procedure Calls](../remote-procedure-call-rpc/README.md): send the asset to other players
