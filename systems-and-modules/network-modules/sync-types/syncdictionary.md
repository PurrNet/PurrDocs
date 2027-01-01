---
description: Keep a dictionary the same for every player with a SyncDictionary, such as a score for each player.
---

# SyncDictionary

A SyncDictionary holds values by key, and every player sees the same ones. Use it for things you look up, such as the score of each player.

## Sync a dictionary

```csharp
private SyncDictionary<PlayerID, int> scores = new();

protected override void OnSpawned()
{
    scores.onChanged += OnScoresChanged;
}

// Call this on the server
private void AddPoint(PlayerID player)
{
    scores.TryGetValue(player, out int score);
    scores[player] = score + 1;
}

private void OnScoresChanged(SyncDictionaryChange<PlayerID, int> change)
{
    Debug.Log($"{change.key} now has {change.value} points");
}
```

`Add`, `Remove`, `Clear`, `ContainsKey`, `Keys`, `Values` and `foreach` work as in a `Dictionary`.

## What a change tells you

| `operation` | `key` and `value` |
|---|---|
| `Added` | The new key and its value |
| `Set` | The key that changed and its new value |
| `Removed` | The key that was removed and the value it had |
| `Cleared` | |

## Good to know

* **The owner can change it instead.** Use `new(ownerAuth: true)`.
* **If you change something inside a value**, call `SetDirty(key)` to send it again.
* **For values that change very often**, raise `sendIntervalInSeconds` to send less often.
* **The Inspector shows the entries** with `[SerializeField]`.

<figure><img src="../../../.gitbook/assets/image (8) (1).png" alt="A SyncDictionary with its entries in the Inspector"><figcaption></figcaption></figure>

## Next

* [SyncHashSet](synchashset.md): keys without values.
* [SyncList](synclist.md): values in an order.
* [Sync Types](README.md): all of them, and what they share.
