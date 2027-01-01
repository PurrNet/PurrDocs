---
description: Keep an array the same for every player with a SyncArray, such as a hotbar or a board with a fixed number of slots.
---

# SyncArray

A SyncArray is an array that every player sees the same way. Use it when the number of slots matters, such as for a hotbar or a chess board.

## Sync an array

Give it its length when you create it:

```csharp
private SyncArray<int> hotbar = new(8);

protected override void OnSpawned()
{
    hotbar.onChanged += OnHotbarChanged;
}

// Call this on the server
private void Equip(int slot, int itemId)
{
    hotbar[slot] = itemId;
}

private void OnHotbarChanged(SyncArrayChange<int> change)
{
    if (change.operation == SyncArrayOperation.Set)
        Debug.Log($"Slot {change.index} now has {change.value}");
}
```

To change the number of slots, set `hotbar.Length`. `Clear()` sets every slot to its default value.

## What a change tells you

| `operation` | What happened |
|---|---|
| `Set` | The slot `index` changed from `oldValue` to `value` |
| `Cleared` | Every slot is back to its default value |
| `Resized` | The array has a new `Length` |

## Good to know

* **The owner can change it instead.** Use `new(8, ownerAuth: true)`.
* **If you change something inside an item**, call `SetDirty(index)` to send that slot again.
* **It has no `Add` or `Remove`.** Use a [SyncList](synclist.md) for that.

## Next

* [SyncList](synclist.md): a list that grows and shrinks.
* [Sync Types](README.md): all of them, and what they share.
