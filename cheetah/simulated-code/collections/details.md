---
description: Look up which methods work on lists, maps and sets in simulated code, what is different, and what to write instead when you get an error.
---

# What works on lists, maps and sets

Look up a method, or an error you got. [Lists, maps and sets](../collections.md) has the first examples.

## Methods

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Type | What works |
|---|---|
| `List<T>` | `Add`, `AddRange`, `BinarySearch`, `Clear`, `Contains`, `ConvertAll`, `CopyTo`, `Count`, `Exists`, `Find`, `FindAll`, `FindIndex`, `FindLast`, `FindLastIndex`, `ForEach`, `GetRange`, `IndexOf`, `Insert`, `InsertRange`, `LastIndexOf`, `Remove`, `RemoveAll`, `RemoveAt`, `RemoveRange`, `Reverse`, `Slice`, `Sort`, `ToArray`, `TrueForAll` |
| `Dictionary<K, V>` | `Add`, `Clear`, `ContainsKey`, `ContainsValue`, `Count`, `GetValueOrDefault`, `Keys`, `Remove`, `TryAdd`, `TryGetValue`, `Values` |
| `HashSet<T>` | `Add`, `Clear`, `Contains`, `Count`, `ExceptWith`, `IntersectWith`, `IsSubsetOf`, `IsSupersetOf`, `Overlaps`, `Remove`, `RemoveWhere`, `SetEquals`, `SymmetricExceptWith`, `TryGetValue`, `UnionWith` |
| `Queue<T>` | `Clear`, `Contains`, `Count`, `Dequeue`, `Enqueue`, `Peek`, `ToArray`, `TryDequeue`, `TryPeek` |
| `Stack<T>` | `Clear`, `Contains`, `Count`, `Peek`, `Pop`, `Push`, `ToArray`, `TryPeek`, `TryPop` |
| `T[]` | `Clone`, `Length`, and `Array.Clear`, `Copy`, `Empty`, `Fill`, `IndexOf`, `Resize`, `Reverse`, `Sort` |
| `T[,]`, `T[,,]` | `Clone`, `GetLength`, `GetUpperBound`, `Length`, `Rank`, and `Array.Clear` |

All of them work with `foreach`, and all but `T[,]` and `T[,,]` with LINQ. You can also make one from another, such as `new List<int>(map.Keys)`.
{% endtab %}
{% tab title="Godot" %}
| Type | What works |
|---|---|
| `Array[T]` | `all`, `any`, `append`, `append_array`, `assign`, `back`, `bsearch`, `clear`, `count`, `duplicate`, `erase`, `fill`, `filter`, `find`, `find_custom`, `front`, `has`, `insert`, `is_empty`, `map`, `max`, `min`, `pick_random`, `pop_at`, `pop_back`, `pop_front`, `push_back`, `push_front`, `reduce`, `remove_at`, `resize`, `reverse`, `rfind`, `shuffle`, `size`, `slice`, `sort`, `sort_custom`, `[-1]`, `in` |
| `Dictionary[K, V]` | `assign`, `clear`, `duplicate`, `erase`, `get`, `get_or_add`, `has`, `has_all`, `is_empty`, `keys`, `merge`, `merged`, `size`, `values`, `in` |
| `PackedInt32Array`, `PackedFloat32Array`, `PackedVector2Array`, `PackedVector3Array`, `PackedColorArray` | The same as `Array[T]` |

* `sort`, `max`, `min` and `bsearch` work on `int`, `float` and `String`. For anything else, use `sort_custom`.
* `pick_random` and `shuffle` give the same result on every machine.
* For `PackedStringArray`, use `Array[String]`.

Methods such as `filter` take a function of your script by its name, one with a single `return` written in the line, or one you keep in a local:

```gdscript
var limit := 4
var heavy := func(weight: int) -> bool: return weight > limit
total = weights.filter(heavy).size()
```
{% endtab %}
{% tab title="Three.js" %}
| Type | What works |
|---|---|
| `T[]` | `every`, `filter`, `find`, `findIndex`, `includes`, `indexOf`, `length`, `map`, `pop`, `push`, `reduce`, `shift`, `some`, `sort`, `splice(i, 1)`, `splice(i, 0, x)`, `[...items, 3, ...more]` |
| `Map<K, V>` | `clear`, `delete`, `get`, `has`, `keys`, `set`, `size`, `values`, `new Map(other)` |
| `Set<T>` | `add`, `clear`, `delete`, `has`, `size`, `new Set(other)` |

* All of them work with `for...of`.
* A key of a map or an item of a set is an `i32`, a `string`, a `PlayerID` or a simulated object. For a `number`, use `i32` (PTS0001).
{% endtab %}
{% tab title="Unreal" %}
| Type | What works |
|---|---|
| `TArray<T>` | `Add`, `AddDefaulted`, `AddUnique`, `Append`, `Contains`, `ContainsByPredicate`, `Emplace`, `Empty`, `FilterByPredicate`, `Find`, `FindByKey`, `FindByPredicate`, `FindLast`, `IndexOfByPredicate`, `Init`, `Insert`, `IsEmpty`, `IsValidIndex`, `Last`, `Num`, `Pop`, `Push`, `Remove`, `RemoveAll`, `RemoveAt`, `RemoveAtSwap`, `RemoveSingle`, `Reset`, `SetNum`, `Sort`, `StableSort`, `Swap`, `Top`, `+=`, `==` |
| `TMap<K, V>` | `Add`, `Append`, `Contains`, `CreateIterator`, `Emplace`, `Empty`, `FilterByPredicate`, `Find`, `FindChecked`, `FindKey`, `FindOrAdd`, `FindRef`, `GenerateKeyArray`, `GenerateValueArray`, `GetKeys`, `IsEmpty`, `KeySort`, `Num`, `Remove`, `RemoveAndCopyValue`, `Reset`, `ValueSort` |
| `TSet<K>` | `Add`, `Append`, `Array`, `Contains`, `Difference`, `Empty`, `Includes`, `Intersect`, `IsEmpty`, `Num`, `Remove`, `Reset`, `Sort`, `SymmetricDifference`, `Union` |
| `Algo::` | `Accumulate`, `AllOf`, `AnyOf`, `CopyIf`, `CountIf`, `Find`, `FindBy`, `ForEach`, `IndexOf`, `MaxElementBy`, `MinElementBy`, `NoneOf`, `Reverse`, `Sort`, `SortBy`, `Transform`, `TransformAccumulate` |

* All of them work with a ranged `for`.
* A key of a map or an item of a set is a whole number, an `FString`, an enum, an `FPlayerID`, an `FIntPoint`, an `FIntVector` or a pointer to a simulated Actor.
* `T&`, a pointer from `Find` and a loop's `auto&` are the item itself, as in C++.
{% endtab %}
{% endtabs %}

## What is different

{% tabs %}
{% tab title="Unity / Godot C#" %}
| You write | .NET | The match |
|---|---|---|
| `map[key]` for a key that isn't there | Throws | Gives zero |
| `queue.Dequeue()`, `stack.Pop()` or `Peek()` when it is empty | Throws | Gives zero |
| `map.Add(key, value)` for a key that is there | Throws | Replaces the value |
| `list[i]` past the end | Throws | Reads zero, and a write does nothing |
| `GetRange` or `RemoveRange` past the end | Throws | Takes the part inside the list |
| Change a list inside a `foreach` over it | Throws | The loop goes on, and reaches what you added |
| `Sort()` with equal items | Any order | They keep their order |
| `Sort()` of text | The machine's language | The same everywhere, capitals first |

You get a hint where one of these can matter. It goes away if you check first, with `Count`, `ContainsKey` or `TryGetValue`.
{% endtab %}
{% tab title="Godot" %}
* `max`, `min`, `pop_front`, `pop_at` and `pick_random` of an empty array give zero or `""`, and never `null`.
* A function you keep in a local has the numbers and nodes from the line where you wrote it. Arrays and dictionaries are as they are when it runs.
{% endtab %}
{% tab title="Three.js" %}
* `pop()` of an empty list gives zero, and not `undefined`. TypeScript doesn't know that, so write `const last: i32 = todo.pop()!;`.
* `items[items.length] = x` adds `x`. A write further past the end does nothing.
* An object you get from a list is a copy. If another line may have changed the one in the list, get it again before you read it (PTS0002).
{% endtab %}
{% tab title="Unreal" %}
* `Items[I]` past the end, `Map[Key]` for a key that isn't there and `Pop()` of an empty array give zero. Unreal would stop the game.
* `Sort` keeps equal items in their order, like `StableSort`.
* A map or a set keeps its order after you remove something.
* `Reserve` and `Shrink` do nothing.
{% endtab %}
{% endtabs %}

## Share a private list

{% tabs %}
{% tab title="Unity / Godot C#" %}
To let other scripts read a private list, return it from a property:

```csharp
List<Slot> slots = new List<Slot>();
public IReadOnlyList<Slot> Slots => slots;
```

This also works for a `Dictionary`, a `HashSet` and an array. The property can only return the field.
{% endtab %}
{% tab title="Godot" %}
Read the other node's field: `backpack.slots.size()`. A function that returns an array gives a copy of it.
{% endtab %}
{% tab title="Three.js" %}
A method you give a list to can read it, but not change it. To keep a list twice, write the copy: `[...this.items]`, `new Map(map)` or `new Set(set)`.
{% endtab %}
{% tab title="Unreal" %}
Take a reference to change the caller's collection, as in C++: `void Bump(TMap<FString, int32>& Scores)`.
{% endtab %}
{% endtabs %}

## If you get an error

{% tabs %}
{% tab title="Unity / Godot C#" %}
| You wrote | Write instead |
|---|---|
| `team.items = items; items.Add(3);` (PCS0402) | `team.items = new List<int>(items);` for a copy |
| `var pick = big ? xs : ys; pick.Add(2);` | `if (big) xs.Add(2); else ys.Add(2);` |
| `kept.AddRange(bags)` for structs that hold a list (PCS0401) | A new struct for each, with its own `new List<int>(bag.items)` |
| `items == other` (PCS0155) | `items.SequenceEqual(other)` |
| `points.Contains(p)` for your own struct (PCS0156) | `points.Any(one => one.id == p.id)` |
| `Take(ref row[0])` where `Take` uses `row` too (PCS0158) | `var one = row[0]; Take(ref one); row[0] = one;` |
| `Restock(map[1])` where `Restock` changes the list | `var list = new List<int>(map[1]); Restock(list); map[1] = list;` |
| `new HashSet<int>(comparer)` (PCS0143) | A set without a comparer. For a sort, write the comparer in the call: `list.Sort(new ByHealth())` |
| `GetEnumerator()` | `foreach` |
| `LinkedList`, `SortedDictionary`, `SortedSet`, `PriorityQueue` | A `List`, `Dictionary` or `HashSet`, sorted where you read it |
| `IList<T>` or `IEnumerable<T>` for a field, a local or a parameter | `List<T>` |
| `if (full && list.RemoveAll(...) > 0)` | `int removed = list.RemoveAll(...);` on its own line |
{% endtab %}
{% tab title="Godot" %}
| You wrote | Write instead |
|---|---|
| `var items := []` (PGD0005), `var bag: Dictionary = {}` (PGD0008) | `var items: Array[int] = []`, `var bag: Dictionary[int, String] = {}` |
| `var cells := [[1, 2], [3, 4]]` or `Array[Array]` with numbers (PGD0005) | `var cells: Array[PackedInt32Array] = [[1, 2], [3, 4]]`. You still read it with `cells[y][x]` |
| The same with nodes or text (PGD0005) | `class Row:` with `var items: Array[Block] = []`, and `var rows: Array[Row] = []`. Read it with `rows[y].items[x]` |
| `const MAP := [[1, 2], [3, 4]]` (PGD0031) | `const MAP: Array[int] = [1, 2, 3, 4]` and `MAP[y * WIDTH + x]`, or a field as above |
| A method that isn't in the table (PGD0022) | A `for` loop, or the same call in `_process` |
| `speed in [1, 2]` for a `float` (PGD0014) | `speed in [1.0, 2.0]` |
| `last = hand`, and then `hand.append(3)` (PGD0124) | `last = hand.duplicate()` for a copy |
| `get_hand().append(3)` (PGD0124) | `hand.append(3)` |
| `other.append(slots[0])` for your own class (PGD0124) | `other.append(slots.pop_front())` |
| `slot.count` after `slots.remove_at(0)` (PGD0125) | Read what you need before you remove it |
| `a == b` or `slots.has(slot)` for your own class (PGD0126) | `a.item == b.item` |
| A class inside the script that `extends` another, or has a `signal` or a `static` (PGD0123) | A field that holds the other class |
| A function in a field or an array (PGD0127) | A field that says which one, and a `match` where you call it |
| A command that takes an `Array[String]` or a `Dictionary` (PGD0055) | One command for each text |
{% endtab %}
{% tab title="Three.js" %}
| You wrote | Write instead |
|---|---|
| `[]`, `new Map()` or `new Set()` without a type, or a list of lists (PTS0001) | `const items: i32[] = []`, `new Map<PlayerID, i32>()` |
| `forEach`, `concat` or `slice(a, b)` (PTS0002) | A `for...of` loop |
| `const pick = this.items; pick.push(2);` | `this.items.push(2);`, or `const pick = [...this.items];` for a copy |
| `this.low = this.slots.filter(...)`, and then a change to `this.slots[0]` (PTS0002) | A copy of each: `.map(s => ({ ...s }))` |
| `items.push(...more)` | `this.items = [...this.items, ...more];` |
| `items.splice(i, 2)`, `items.splice(i, 1, x)` | One `splice` for each |
| `items.sort()` for numbers | `items.sort((a, b) => a - b)` |
| `a === b` for two lists | A loop that compares their items |
| A `string[]`, `Map` or `Set` in a command, or any list in an `Input` | One command for each text |
{% endtab %}
{% tab title="Unreal" %}
| You wrote | Write instead |
|---|---|
| `TMap<float, int32>`, or a struct as the key | `FMath::RoundToInt(X)`, or an `FIntVector` |
| `const FSlot* Best` kept in a field | Its index or its key |
| `Items.GetData()`, `Heapify`, `SetNumUninitialized` | `Items[I]`, `Sort`, `SetNum` |
| `TArray<TArray<int32>>` as a `UPROPERTY` | A `USTRUCT` that holds the inner array |
| A change to a list in `Tick` or a widget | A [command](../commands.md) |
{% endtab %}
{% endtabs %}

## Next

* [Lists, maps and sets](../collections.md): examples, and how to show them on a HUD.

{% tabs %}
{% tab title="Unity" %}
* [LINQ](../../unity/linq.md): search, sort and count in one line.
{% endtab %}
{% tab title="Godot C#" %}
* [LINQ](../../godot-csharp/linq.md): search, sort and count in one line.
{% endtab %}
{% endtabs %}
