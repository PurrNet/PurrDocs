---
description: Keep a queue the same for every player with a SyncQueue, such as a build queue or a turn order.
---

# SyncQueue

A SyncQueue is a first in, first out queue that every player sees the same way. Use it for things that wait for their turn, such as units in a build queue.

## Sync a queue

```csharp
private SyncQueue<string> buildQueue = new();

protected override void OnSpawned()
{
    buildQueue.onChanged += OnQueueChanged;
}

// Call these on the server
private void Order(string unit)
{
    buildQueue.Enqueue(unit);
}

private void FinishNext()
{
    if (buildQueue.TryDequeue(out var unit))
        Debug.Log($"Built {unit}");
}

private void OnQueueChanged(SyncQueueChange<string> change)
{
    Debug.Log($"{change.operation}: {change.value}");
}
```

`Peek`, `TryPeek`, `Contains`, `Clear` and `Count` work as in a `Queue<T>`.

## What a change tells you

| `operation` | `value` |
|---|---|
| `Enqueued` | The item that was added at the end |
| `Dequeued` | The item that was taken from the front |
| `Cleared` | |

## Good to know

* **The owner can change it instead.** Use `new(ownerAuth: true)`.
* **The Inspector shows the items** with `[SerializeField]`, for looking only. Types that Unity can't show appear as their `ToString()`.

<figure><img src="../../../.gitbook/assets/image (7) (1).png" alt="A SyncQueue with its items in the Inspector"><figcaption></figcaption></figure>

## Next

* [SyncList](synclist.md): a list where you can change any item.
* [Sync Types](README.md): all of them, and what they share.
