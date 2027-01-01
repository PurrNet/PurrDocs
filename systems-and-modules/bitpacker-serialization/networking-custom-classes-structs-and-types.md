---
description: Send your own structs and classes in RPCs, SyncVars and broadcasts, or write yourself how a type is packed.
---

# Send your own types

You can send a struct or a class like a number or a string. Lion packs all of its fields for you, as long as they are types that [can be sent](README.md#what-you-can-send).

{% embed url="https://youtu.be/Ck13MQuYBV0?si=AUuMKixhUCXphEkK" %}

## Send a struct or a class

For RPCs and sync types, there is nothing to add:

```csharp
public struct Shot
{
    public Vector3 origin;
    public Vector3 direction;
    [DontPack] public float localTime;
}

public class Gun : NetworkBehaviour
{
    [ServerRpc]
    private void Shoot(Shot shot) { }
}
```

`[DontPack]` leaves a field out. It has its default value when it arrives.

For [broadcasts](../broadcast.md), and for types that you pack in your own code, add the `IPackedAuto` interface. It tells Lion to prepare the type:

```csharp
public struct ChatMessage : IPackedAuto
{
    public string text;
}
```

## Write it yourself

With `IPackedSimple`, one method both writes and reads. Use it to send a field in fewer bits, or only when it's needed:

```csharp
public struct Hit : IPackedSimple
{
    public int damage;
    public bool isCritical;
    public string effect;

    public void Serialize(BitPacker packer)
    {
        Packer<int>.Serialize(packer, ref damage);
        Packer<bool>.Serialize(packer, ref isCritical);

        if (isCritical)
            Packer<string>.Serialize(packer, ref effect);
    }
}
```

If writing and reading differ, use `IPacked`. Read in the same order as you write:

```csharp
public struct Percent : IPacked
{
    public float value;

    public void Write(BitPacker packer)
    {
        Packer<byte>.Write(packer, (byte)Mathf.RoundToInt(value * 100));
    }

    public void Read(BitPacker packer)
    {
        value = Packer<byte>.Read(packer) / 100f;
    }
}
```

## Pack a type that isn't yours

You can't add an interface to a type from Unity or a plugin. Write a static class with a `Write` and a `Read` method instead. Lion finds it by itself:

```csharp
public static class RectPacker
{
    public static void Write(this BitPacker packer, Rect value)
    {
        Packer<Vector2>.Write(packer, value.position);
        Packer<Vector2>.Write(packer, value.size);
    }

    public static void Read(this BitPacker packer, ref Rect value)
    {
        value.position = Packer<Vector2>.Read(packer);
        value.size = Packer<Vector2>.Read(packer);
    }
}
```

## Send loose data

An RPC can also take a `BitPacker`. Write what you want into it, and read it in the same order:

```csharp
private void SendProfile()
{
    using var writer = BitPackerPool.Get();
    Packer<string>.Write(writer, "Whiskers");
    Packer<int>.Write(writer, 7);
    ReceiveProfile(writer);
}

[ServerRpc]
private void ReceiveProfile(BitPacker data)
{
    using (data)
    {
        string name = Packer<string>.Read(data);
        int level = Packer<int>.Read(data);
        Debug.Log($"{name} is level {level}");
    }
}
```

The `using` returns the packer to its pool.

## Next

* [BitPacker](README.md): what can be sent, and types that take fewer bits.
* [Async serialization](async-serialization-packing.md): load something before the method runs.
* [Delta packing](delta-packers.md): send only what changed.
