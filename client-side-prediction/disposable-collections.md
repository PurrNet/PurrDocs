---
description: >-
  Keep a list, dictionary, set or array in predicted state with PurrNet's
  pooled collections, and dispose them correctly.
icon: recycling
---

# Disposable collections

PurrDiction copies your state every tick. With a normal `List` in it, every copy creates a new list, which makes a lot of garbage. These collections come from a pool instead and are used again.

| Collection | Works like |
| --- | --- |
| `DisposableList<T>` | `List<T>` |
| `DisposableDictionary<TKey, TValue>` | `Dictionary<TKey, TValue>`, with the same order on every machine |
| `DisposableHashSet<T>` | `HashSet<T>` |
| `DisposableArray<T>` | An array. It has a fixed size, and `Resize` changes it. |

## Keep a list in state

Create it in `GetInitialState` and dispose it in `Dispose`:

```csharp
public struct InventoryState : IPredictedData<InventoryState>
{
    public DisposableList<int> items;
    public void Dispose() => items.Dispose();
}

public class Inventory : PredictedIdentity<InventoryState>
{
    protected override InventoryState GetInitialState()
        => new InventoryState { items = DisposableList<int>.Create() };

    // Call this from Simulate in another predicted script
    public void Add(int item) => currentState.items.Add(item);
}
```

PurrDiction calls `Dispose` when it no longer needs a copy of the state. Always create a collection with `Create`, not with `new` or `default`.

## Copy one

`var copy = items;` gives you the same list twice, and disposing one also disposes the other. For a copy of your own, call `items.Duplicate()` and dispose it yourself.

## Use a list for a moment

For a list you need only inside one method, take one from the pool:

```csharp
var nearby = ListPool<Collider>.Instantiate();
// Fill it and use it
ListPool<Collider>.Destroy(nearby);
```

`DictionaryPool<TKey, TValue>` works the same way.

## Make big states faster

By default, PurrDiction copies a struct by writing it and reading it back. If a struct inside your state holds collections, `IDuplicate<T>` lets you copy it directly:

```csharp
public struct Slots : IDuplicate<Slots>
{
    public DisposableList<int> items;
    public float weight;

    public Slots Duplicate() => new Slots
    {
        items = items.Duplicate(),
        weight = weight
    };
}

public struct BackpackState : IPredictedData<BackpackState>
{
    public Slots slots;
    public void Dispose() => slots.items.Dispose();
}
```

Implement `IEquatable<T>` as well to make comparing two states faster.

## Good to know

* **Don't add or remove while you loop over a collection.** Collect the changes first.
* **Find a missing `Dispose`** with **Tools > PurrNet > Features > Debug > Enable Leak Detection**. In the editor, PurrNet then tracks collections that were never given back.

## Next

* [State handling](state-handling.md): what belongs in state.
* [Predicted object references](predicted-object-references.md): a list of targets or items.
