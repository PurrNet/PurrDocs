---
description: Install UniTask for PurrNet Lion, so your RPCs can return a UniTask.
---

# UniTask

[UniTask](https://github.com/Cysharp/UniTask) is a faster replacement for `Task` in Unity. With it installed, an [RPC that returns a value](../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md) can return a `UniTask`:

```csharp
using Cysharp.Threading.Tasks;
using PurrNet;

public class Shop : NetworkBehaviour
{
    [ServerRpc(requireOwnership: false)]
    public async UniTask<int> GetPrice(int itemId)
    {
        await UniTask.Delay(100);
        return itemId * 10;
    }
}
```

## Install it

Choose **Tools > PurrNet > Packages > Install UniTask**. Unity needs [Git](https://git-scm.com/) for this. Once it is installed, the same menu removes it again.

<figure><img src="../.gitbook/assets/image (1) (2).png" alt="The Packages menu under Tools, PurrNet"><figcaption></figcaption></figure>

If you already have UniTask from the Package Manager, Lion finds it by itself. If you copied it into your **Assets** folder, add `UNITASK_PURRNET_SUPPORT` to **Scripting Define Symbols** in the Player settings.
