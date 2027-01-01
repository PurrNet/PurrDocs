---
description: Write one RPC that takes any type. Generic methods work with ServerRpc, ObserversRpc and TargetRpc.
---

# Generic RPC

An RPC can have type parameters, so one method can send different kinds of data.

{% embed url="https://youtu.be/UbcrjcE_DNo?si=YGN-tsZxVZ03RCQR&t=104" %}

## Write a generic RPC

Every call can use other types. The server gets the values with their types:

```csharp
private void SendExamples()
{
    Send("Purrfect!", true);
    Send(69, 4.20f);
}

[ServerRpc]
private void Send<T, P>(T first, P second)
{
    Debug.Log($"{typeof(T).Name}: {first}, {typeof(P).Name}: {second}");
}
```

It works with `ServerRpc`, `ObserversRpc` and `TargetRpc`, and with [static](static-rpc.md) and [awaitable](awaitable-rpc.md) ones.

## Next

* [Remote Procedure Calls](README.md): the three kinds of RPCs and their options.
* [Send your own types](../bitpacker-serialization/networking-custom-classes-structs-and-types.md): what can be sent, and how to write it yourself.
