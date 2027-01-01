---
description: Await an RPC to get an answer from the server or from a player. Works with Task and UniTask.
---

# Awaitable RPC

An RPC can return a value. The caller waits for the other machine to run the method and gets the result back. Use one to ask the server something, such as whether a player can buy an item.

{% embed url="https://youtu.be/UbcrjcE_DNo?si=UMqMJC9ZR5xwKBPR&t=198" %}

## Ask the server and wait

Return a `Task<T>`, then `await` the call:

```csharp
private int _coins = 100;

private async void OnBuyClicked()
{
    bool bought = await TryBuy(30);

    if (!bought)
        Debug.Log("Not enough coins");
}

[ServerRpc]
private async Task<bool> TryBuy(int price)
{
    if (price < 0 || _coins < price) return false;

    _coins -= price;
    return true;
}
```

Return a plain `Task` if you only need to know when the method is done. The method can also await other things before it answers.

## Handle a missing answer

An RPC waits five seconds by default. `asyncTimeoutInSec` changes that. If no answer comes, the `await` throws:

```csharp
private async void OnReadyClicked()
{
    try
    {
        bool everyoneReady = await SetReady();
        if (!everyoneReady) ShowWaitingScreen();
    }
    catch (Exception e)
    {
        Debug.LogWarning($"No answer from the server: {e.Message}");
    }
}

[ServerRpc(requireOwnership: false, asyncTimeoutInSec: 10)]
private async Task<bool> SetReady(RPCInfo info = default)
{
    _ready.Add(info.sender);
    return _ready.Count == networkManager.playerCount;
}
```

| Exception | Why |
|---|---|
| `RpcRejectedException` | The caller isn't allowed to call it. `error` holds the reason, for example `RequireOwnership` |
| `RpcTargetDisconnectedException` | The player who should answer has left |
| `TimeoutException` | No answer came in time |

## What an RPC can return

| Return type | `ServerRpc` | `TargetRpc` | `ObserversRpc` |
|---|---|---|---|
| `void` | Yes | Yes | Yes |
| `Task`, `Task<T>` | Yes | Yes | No |
| `UniTask`, `UniTask<T>` | Yes | Yes | No |
| `IEnumerator` | Yes | Yes | No |

A `TargetRpc` that returns something can only have one player as its target.

For [UniTask](https://github.com/Cysharp/UniTask), choose **Tools > PurrNet > Packages > Install UniTask**. If it's in your project already, add `UNITASK_PURRNET_SUPPORT` to your scripting define symbols.

## Next

* [More about RPCs](details.md): every option and who can call an RPC.
* [Send your own types](../bitpacker-serialization/networking-custom-classes-structs-and-types.md): send and return your own structs.
