---
description: Keep a list the same for every player with a SyncList, such as an inventory or a scoreboard.
---

# SyncList

A SyncList is a list that every player sees the same way. The server changes it like any `List<T>`, and only the change is sent.

## Sync a list

```csharp
private SyncList<string> items = new();

protected override void OnSpawned()
{
    items.onChanged += OnItemsChanged;
}

// Call this on the server
private void PickUp(string item)
{
    items.Add(item);
}

private void OnItemsChanged(SyncListChange<string> change)
{
    if (change.operation == SyncListOperation.Added)
        Debug.Log($"{change.value} is now in slot {change.index}");
}
```

You can use `Add`, `Insert`, `Remove`, `RemoveAt`, `Clear`, `Sort`, `items[0] = "Sword"` and `foreach` as usual.

## What a change tells you

| `operation` | `value` | `oldValue` | `index` |
|---|---|---|---|
| `Added` | The new item | | Where it was added |
| `Insert` | The new item | | Where it was inserted |
| `Set` | The new item | The item before | Which one changed |
| `Removed` | The removed item | | Where it was |
| `Cleared` | | | |

## Good to know

* **The owner can change it instead.** Use `new(ownerAuth: true)`.
* **Start with items** by passing a list: `new(new List<string> { "Torch" })`.
* **If you change something inside an item**, call `SetDirty(index)` to send that item again.
* **For lists that change very often**, raise `sendIntervalInSeconds` to send less often.
* **The Inspector shows the items** with `[SerializeField]`. That view is for looking, so change the list in code.

<figure><img src="../../../.gitbook/assets/image (7) (1) (1).png" alt="A SyncList with its items in the Inspector"><figcaption></figcaption></figure>

## Next

* [SyncArray](synclist-1.md): a fixed number of slots.
* [SyncDictionary](syncdictionary.md): find values by a key.
* [Sync Types](README.md): all of them, and what they share.
