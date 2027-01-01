---
description: Keep a set without duplicates the same for every player with a SyncHashSet, such as the doors that are open.
---

# SyncHashSet

A SyncHashSet is a set without duplicates that every player sees the same way. Use it for "is this in it or not", such as the skills a player has unlocked.

## Sync a set

```csharp
private SyncHashSet<string> unlockedSkills = new();

protected override void OnSpawned()
{
    unlockedSkills.onChanged += OnSkillsChanged;
}

// Call this on the server
private void Unlock(string skill)
{
    if (unlockedSkills.Add(skill))
        Debug.Log($"{skill} is new");
}

private bool CanUse(string skill) => unlockedSkills.Contains(skill);

private void OnSkillsChanged(SyncHashSetChange<string> change)
{
    Debug.Log($"{change.operation}: {change.value}");
}
```

`Remove`, `Clear`, `Count`, `foreach` and set operations such as `UnionWith` work as in a `HashSet<T>`. A change has the `operation` `Added`, `Removed` or `Cleared`.

## Good to know

* **The owner can change it instead.** Use `new(ownerAuth: true)`.
* **The Inspector shows the items** as a list with `[SerializeField]`, for looking only.

<figure><img src="../../../.gitbook/assets/image (5) (1) (1) (1).png" alt="A SyncHashSet with its items in the Inspector"><figcaption></figcaption></figure>

## Next

* [SyncDictionary](syncdictionary.md): a value for each key.
* [Sync Types](README.md): all of them, and what they share.
