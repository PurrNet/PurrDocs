---
description: Read or change the data of every RPC before it is sent and after it arrives.
---

# Pre/Post Processors

Two static events let you read or change the data of every RPC. Use them for logging, encryption or your own compression. Lion's own compression works this way too.

| Event | When it's called | What you get |
|---|---|---|
| `RPCModule.onPreProcessRpc` | Before an RPC is sent | `RPCSignature signature, ref BitPacker packer` |
| `RPCModule.onPostProcessRpc` | When an RPC has arrived, before it runs | `RPCInfo info, ref BitData packer` |

This logs the size of everything you send and receive:

```csharp
using PurrNet;
using PurrNet.Modules;
using PurrNet.Packing;
using UnityEngine;

public class RpcLogger : MonoBehaviour
{
    private void OnEnable()
    {
        RPCModule.onPreProcessRpc += OnSending;
        RPCModule.onPostProcessRpc += OnReceived;
    }

    private void OnDisable()
    {
        RPCModule.onPreProcessRpc -= OnSending;
        RPCModule.onPostProcessRpc -= OnReceived;
    }

    private void OnSending(RPCSignature signature, ref BitPacker packer)
    {
        int bits = packer.positionInBits;
        Debug.Log($"Sending {signature.rpcName}: {bits} bits");
    }

    private void OnReceived(RPCInfo info, ref BitData packer)
    {
        Debug.Log($"Received {packer.bitLength} bits from {info.sender}");
    }
}
```

What you change when sending, you have to change back when it arrives. Every machine needs the same processors.

## Next

* [More about RPCs](details.md): `compressionLevel` compresses an RPC without any code.
* [Bandwidth Profiler](../bandwidth-profiler.md): see what your RPCs send, without any code.
