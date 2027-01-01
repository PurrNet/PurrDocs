---
description: Send only the difference between an old and a new value, in an RPC or in your own code.
icon: box-open-full
---

# Delta Packing

A delta is the difference between an old value and a new one. When a value changes little, sending the delta takes far fewer bits. If nothing changed, almost nothing is sent.

## In an RPC

Add `deltaPacked: true`. Lion remembers the last values it sent and sends what is different:

```csharp
[ObserversRpc(deltaPacked: true)]
private void ShowTurret(Vector3 aim, int ammo, bool isFiring) { }
```

It works for `ObserversRpc` and `TargetRpc`, and not together with `bufferLast`.

## In your own code

`DeltaPacker<T>` writes the difference. To read it, the receiver needs the same old value:

```csharp
private void WriteMove(BitPacker packer, Vector3 before, Vector3 now)
{
    DeltaPacker<Vector3>.Write(packer, before, now);
}

private Vector3 ReadMove(BitPacker packer, Vector3 before)
{
    Vector3 now = default;
    DeltaPacker<Vector3>.Read(packer, before, ref now);
    return now;
}
```

`Write` returns `true` if the value changed.

## Write your own delta

Lion makes a delta for your structs and classes, field by field. To do better, write a static class with a `Write` and a `Read` method. Lion finds it by itself. This one sends hit points as a small step:

```csharp
public struct HitPoints
{
    public int value;
}

public static class HitPointsDelta
{
    public static bool Write(
        BitPacker packer, HitPoints before, HitPoints now)
    {
        bool changed = before.value != now.value;
        Packer<bool>.Write(packer, changed);

        if (changed)
            Packer<PackedInt>.Write(packer, now.value - before.value);
        return changed;
    }

    public static void Read(
        BitPacker packer, HitPoints before, ref HitPoints now)
    {
        now = before;
        if (Packer<bool>.Read(packer))
            now.value += Packer<PackedInt>.Read(packer);
    }
}
```

`Read` has to read exactly what `Write` wrote.

## Next

* [BitPacker](README.md): types that take fewer bits.
* [Bandwidth Profiler](../bandwidth-profiler.md): see whether it helped.
* [More about RPCs](../remote-procedure-call-rpc/details.md): every option of an RPC.
