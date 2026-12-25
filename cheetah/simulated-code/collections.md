---
description: Keep lists, maps and sets in the match, find out which methods you can call on them, and read them from your HUD.
---

# Lists, maps and sets

Simulated code (code that is part of the match) can keep lists, maps and sets in its fields, as you usually do. They hold the same values on every machine.

## Keep a scoreboard

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
This scoreboard keeps each player's score in a map, the last five scoring ticks in a list, and the scores reached in a set:
{% endtab %}

{% tab title="Unreal" %}
Any `UPROPERTY` that is a `TArray`, `TMap` or `TSet` is part of the match. This scoreboard keeps each player's score in a map, the last five scoring ticks in an array, and the scores reached in a set:

```cpp
UCLASS()
class AScoreboard : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() TArray<int32> Recent;
	UPROPERTY() TMap<FPlayerID, int32> Scores;
	UPROPERTY() TSet<int32> Opened;
	UPROPERTY() int32 Total = 0;

	COMMAND(WithSender) void Score(FPlayerID Sender);
	SIMULATE() void Tally();
};

void AScoreboard::Score(FPlayerID Sender)
{
	Scores.FindOrAdd(Sender) += 1;
	const int32 Now = Scores[Sender];
	Recent.Add(Match::Tick());
	if (Recent.Num() > 5) Recent.RemoveAt(0);
	Opened.Add(Now);
}

void AScoreboard::Tally()
{
	Total = 0;
	for (const auto& Pair : Scores) Total += Pair.Value;   // in the order the keys were added
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;
using PurrNet;
using PurrNet.Cheetah;

public class Scoreboard : SimulatedIdentity
{
    public List<int> recent = new List<int>();
    public List<string> names = new List<string> { "zeta", "Alpha", "beta" };
    public Dictionary<PlayerID, int> scores = new Dictionary<PlayerID, int>();
    public HashSet<int> opened = new HashSet<int>();
    public int total;

    [Command]
    public void Score([Sender] PlayerID sender = default)
    {
        scores[sender] = scores.GetValueOrDefault(sender) + 1;
        recent.Add(Match.tick);
        if (recent.Count > 5) recent.RemoveAt(0);
        opened.Add(scores[sender]);
    }

    [Simulate]
    void Tally()
    {
        names.Sort();                             // "Alpha", "beta", "zeta" on every machine
        total = 0;
        foreach (var pair in scores) total += pair.Value;   // in the order the keys were added
        if (opened.Contains(3) && !names.Contains("three")) names.Add("three");
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="scoreboard.gd" %}
```gdscript
class_name Scoreboard
extends SimulatedIdentity

var recent: Array[int] = []
var names: Array[String] = ["zeta", "Alpha", "beta"]
var scores: Dictionary[int, int] = {}
var opened: Dictionary[int, bool] = {}          # a set: the keys are what it holds
var total := 0


func _ready() -> void:
	Simulated.on(tick, _tally)
	Simulated.command(score).with_sender()


func score(sender: int) -> void:
	scores[sender] = scores.get(sender, 0) + 1
	recent.append(Match.tick)
	if recent.size() > 5:
		recent.remove_at(0)
	opened[scores[sender]] = true


func _tally(_delta: float) -> void:
	names.sort()                                # "Alpha", "beta", "zeta" on every machine
	total = 0
	for player in scores:                       # in the order the keys were added
		total += scores[player]
	if 3 in opened and not names.has("three"):
		names.append("three")
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Scoreboard.cs" %}
```csharp
using System.Collections.Generic;

public partial class Scoreboard : SimulatedIdentity
{
    public List<int> Recent = new List<int>();
    public List<string> Names = new List<string> { "zeta", "Alpha", "beta" };
    public Dictionary<PlayerID, int> Scores = new Dictionary<PlayerID, int>();
    public HashSet<int> Opened = new HashSet<int>();
    public int Total;

    [Command]
    public void Score([Sender] PlayerID sender = default)
    {
        Scores[sender] = Scores.GetValueOrDefault(sender) + 1;
        Recent.Add(Match.Tick);
        if (Recent.Count > 5) Recent.RemoveAt(0);
        Opened.Add(Scores[sender]);
    }

    [Simulate]
    void Tally()
    {
        Names.Sort();                             // "Alpha", "beta", "zeta" on every machine
        Total = 0;
        foreach (var pair in Scores) Total += pair.Value;   // in the order the keys were added
        if (Opened.Contains(3) && !Names.Contains("three")) Names.Add("three");
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { command, Match, simulate, Simulated, type i32, type PlayerID, type Sender } from "@purrnet/cheetah";

export class Scoreboard extends Simulated {
    recent: i32[] = [];
    names: string[] = ["zeta", "Alpha", "beta"];
    scores = new Map<PlayerID, i32>();
    opened = new Set<i32>();
    total: i32 = 0;

    @command score(sender: Sender) {
        const now = (this.scores.get(sender) ?? 0) + 1;
        this.scores.set(sender, now);
        this.recent.push(Match.tick);
        if (this.recent.length > 5) this.recent.splice(0, 1);
        this.opened.add(now);
    }

    @simulate tally() {
        this.names.sort();                        // "Alpha", "beta", "zeta" on every machine
        this.total = 0;
        for (const [, n] of this.scores) this.total += n;   // in the order the keys were added
        if (this.opened.has(3) && !this.names.includes("three")) this.names.push("three");
    }
}
```
{% endtab %}
{% endtabs %}

A map gives its keys in the order they were added, on every machine. See [Order and sorting](#order-and-sorting).

## Choose a type and its methods

{% tabs %}
{% tab title="Unity" %}
You can use these types, and arrays. LINQ works on them too: each chain becomes one loop. See [LINQ](../unity/linq.md).

| Collection | What works |
|---|---|
| `List<T>` | `Add`, `AddRange`, `Insert`, `InsertRange`, `Remove`, `RemoveAt`, `RemoveAll`, `RemoveRange`, `Clear`, `Contains`, `IndexOf` and `LastIndexOf` (of a part too), `Find`, `FindLast`, `FindAll`, `FindIndex`, `FindLastIndex`, `Exists`, `TrueForAll`, `ForEach`, `ConvertAll`, `Sort` (and with a comparison), `BinarySearch` (numbers and enums), `Reverse` (of a part too), `GetRange`, `Slice`, `CopyTo`, `ToArray`, `Count`, the indexer, LINQ |
| `Dictionary<K, V>` | `Add`, `TryAdd`, `Remove` (with the value too), `ContainsKey`, `ContainsValue`, `TryGetValue`, `GetValueOrDefault`, `Clear`, `Count`, the indexer, `Keys` and `Values` (looped over, counted, queried, made into a list), LINQ |
| `HashSet<T>` | `Add`, `Remove`, `RemoveWhere`, `Contains`, `TryGetValue`, `Clear`, `Count`, `UnionWith`, `ExceptWith`, `IntersectWith`, `SymmetricExceptWith`, `Overlaps`, `SetEquals`, `IsSubsetOf`, `IsSupersetOf` and the proper ones, LINQ |
| `Queue<T>` | `Enqueue`, `Dequeue`, `TryDequeue`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |
| `Stack<T>` | `Push`, `Pop`, `TryPop`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |

You can make a collection from another: `new List<int>(set)`, `new List<int>(map.Keys)`, `new HashSet<int>(list)`, `new Queue<int>(list)`.
{% endtab %}

{% tab title="Godot C#" %}
You can use these types, and arrays. LINQ works on them too: each chain becomes one loop. See [LINQ](../godot-csharp/linq.md).

| Collection | What works |
|---|---|
| `List<T>` | `Add`, `AddRange`, `Insert`, `InsertRange`, `Remove`, `RemoveAt`, `RemoveAll`, `RemoveRange`, `Clear`, `Contains`, `IndexOf` and `LastIndexOf` (of a part too), `Find`, `FindLast`, `FindAll`, `FindIndex`, `FindLastIndex`, `Exists`, `TrueForAll`, `ForEach`, `ConvertAll`, `Sort` (and with a comparison), `BinarySearch` (numbers and enums), `Reverse` (of a part too), `GetRange`, `Slice`, `CopyTo`, `ToArray`, `Count`, the indexer, LINQ |
| `Dictionary<K, V>` | `Add`, `TryAdd`, `Remove` (with the value too), `ContainsKey`, `ContainsValue`, `TryGetValue`, `GetValueOrDefault`, `Clear`, `Count`, the indexer, `Keys` and `Values` (looped over, counted, queried, made into a list), LINQ |
| `HashSet<T>` | `Add`, `Remove`, `RemoveWhere`, `Contains`, `TryGetValue`, `Clear`, `Count`, `UnionWith`, `ExceptWith`, `IntersectWith`, `SymmetricExceptWith`, `Overlaps`, `SetEquals`, `IsSubsetOf`, `IsSupersetOf` and the proper ones, LINQ |
| `Queue<T>` | `Enqueue`, `Dequeue`, `TryDequeue`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |
| `Stack<T>` | `Push`, `Pop`, `TryPop`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |

You can make a collection from another: `new List<int>(set)`, `new List<int>(map.Keys)`, `new HashSet<int>(list)`, `new Queue<int>(list)`.
{% endtab %}

{% tab title="Godot" %}
You can use `String`, `Array[T]`, the `Packed*Array`s and `Dictionary[K, V]`. For a set, use a `Dictionary[K, bool]`: its keys are what the set holds.

Always write the type: `Array[int]`, `Dictionary[int, String]`. An untyped `Array` or `Dictionary` gives an error (`PGD0005`, `PGD0008`).

| Collection | What works |
|---|---|
| `Array[T]`, `Packed*Array` | `size`, `is_empty`, `append`, `push_back`, `push_front`, `insert`, `remove_at`, `erase`, `clear`, `has`, `find`, `front`, `back`, `pop_back`, `resize`, `reverse`, `sort` (of `int`, `float` and `String`), `duplicate`, `[i]`, `in`, `for` |
| `Dictionary[K, V]` | `size`, `is_empty`, `has`, `get` (with a default too), `erase`, `clear`, `keys`, `values`, `duplicate`, `[key]`, `in`, `for` |
{% endtab %}

{% tab title="Three.js" %}
You can use `T[]`, `Map<K, V>` and `Set<T>`. Always write the element type: `i32[]`, `new Map<PlayerID, i32>()`, `new Set<i32>()`.

| Collection | What works |
|---|---|
| `T[]` | `length`, `[i]`, `push`, `pop`, `shift`, `splice(i, 1)` (take one out), `splice(i, 0, x)` (put one in), `includes`, `indexOf`, `sort` (with a numeric comparison, or none for `string[]`), `length = 0`, `[...items]`, `for...of` |
| `Map<K, V>` | `size`, `get(k) ?? d`, `set`, `has`, `delete`, `clear`, `new Map(m)`, `for (const [k, v] of map)`, `keys()` and `values()` in a `for...of` |
| `Set<T>` | `size`, `add`, `has`, `delete`, `clear`, `new Set(s)`, `for...of` |

- **A list holds** numbers, booleans, strings, `Vec2`s, `Vec3`s, `Quat`s, players or simulated objects.
- **A key of a map or a set is** an `i32`, a `string`, a `PlayerID` or a simulated object. A `number` key gives an error (`PTS0001`): use `i32`.
{% endtab %}

{% tab title="Unreal" %}
You can use these types as fields, as locals and in your `USTRUCT`s:

| Collection | What works |
|---|---|
| `TArray<T>` | `Num`, `IsEmpty`, `IsValidIndex`, `[I]`, `Last`, `Top`, `Add`, `AddUnique`, `AddDefaulted`, `Emplace`, `Push`, `Pop`, `Insert`, `Append`, `+=`, `Remove`, `RemoveSingle`, `RemoveAt`, `RemoveAtSwap`, `RemoveAll`, `Empty`, `Reset`, `Init`, `SetNum`, `Swap`, `Contains`, `Find`, `FindLast`, `FindByKey`, `FindByPredicate`, `IndexOfByPredicate`, `ContainsByPredicate`, `FilterByPredicate`, `Sort`, `StableSort`, `==`, `for (T& One : Items)` |
| `TMap<K, V>` | `Num`, `IsEmpty`, `Contains`, `Add`, `Emplace`, `[Key]`, `Find`, `FindRef`, `FindChecked`, `FindOrAdd`, `FindKey`, `Remove`, `RemoveAndCopyValue`, `Append`, `Empty`, `Reset`, `GetKeys`, `GenerateKeyArray`, `GenerateValueArray`, `KeySort`, `ValueSort`, `FilterByPredicate`, `CreateIterator`, `for (auto& [Key, Value] : Map)` |
| `TSet<K>` | `Num`, `IsEmpty`, `Contains`, `Add`, `Remove`, `Empty`, `Reset`, `Union`, `Intersect`, `Difference`, `SymmetricDifference`, `Includes`, `Append`, `Array`, `Sort`, `for (K One : Set)` |
| `Algo::` | `AllOf`, `AnyOf`, `NoneOf`, `CountIf`, `Find`, `FindBy`, `IndexOf`, `MinElementBy`, `MaxElementBy`, `Accumulate`, `TransformAccumulate`, `Transform`, `CopyIf`, `ForEach`, `Sort`, `SortBy`, `Reverse` and their like |

- **A lambda** is one you write there, a function, or a field: `Algo::SortBy(Slots, &FSlot::Weight)`.
- **A key of a map or an item of a set is** a whole number, an `FString`, an enum, an `FPlayerID`, an `FIntPoint`, an `FIntVector` or a pointer to a simulated Actor.
- **Starting values** come from the initializer or the Details panel: `TMap<FString, int32> Scores = { {TEXT("ann"), 5}, {TEXT("bo"), 2} };`.
- **You can change a struct's fields in place**: `Stats.FindOrAdd(2).Rounds.Add(5);` or `Rows[1].Books.AddUnique(1);`. A reference works too: `FBagStats& Row = Rows[At];`.

`Find` gives a pointer that you test and write through, as in Unreal:

```cpp
if (int32* Score = Scores.Find(TEXT("ann")))
{
	*Score += 100;
}
```

In a simulated Blueprint graph, array, map and set variables are part of the match too. Use Unreal's own nodes for them. See [Blueprints](../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Reading collections from a HUD or a view

Plain C#, such as a `MonoBehaviour` HUD or a `[View]` method, can read the match's lists, maps and sets directly. For example, a HUD can read the scoreboard's `recent` list above.

It can read:

- Lists of numbers, booleans, enums, vectors, `Entity`, simulated class references, `ScriptableObject` assets, and structs of them.
- A `List<string>`, such as an event log.
- A `Dictionary<int, int>`, such as resource counts.
- A `HashSet<int>`, such as discovered IDs.

The same collection object is refilled every frame. A HUD that keeps a reference to it sees every change.

For example, a HUD needs the current sequence of simulated lighthouses. Declare `public List<Lighthouse> lights;` on the simulated script and assign the scene objects in the Inspector. The HUD then reads `line.lights.Count` and `line.lights[i]`.

To change the match from the HUD, send a [command](commands.md). Editing the collection there only changes the copy on this machine.

{% hint style="warning" %}
Use a `List`, not an array, for anything a HUD reads. Plain C# only ever sees an array's starting value (`PCS0601`). That includes a PlayMode test and every script that reads the field, even if the warning points at only one of them. Write `public List<int> switches = new List<int>();` instead of `int[] switches`. If the HUD only needs a count or one value, you can keep the array and put that value in a simulated field.
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
## Reading collections from the page

The page can read the match's lists, maps and sets:

- A list is a frozen array, a map is a `Map` and a set is a `Set`.
- They keep the match's order.
- Simulated objects in them are the live objects, and text is a plain string.
{% endtab %}

{% tab title="Unreal" %}
## Reading collections in Tick

In `Tick` or a local handler, read an Actor's `TArray`, `TMap` and `TSet` fields like any other field. They hold the match's values every frame.

You can't write to them there. To change the match, send a [command](commands.md).
{% endtab %}
{% endtabs %}

## Order and sorting

**Maps and sets keep the order in which you added things**, on every machine.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
**Sorting gives the same order on every machine.** Text sorts by each character's number in Unicode. Every capital letter comes before every small letter, so `"Banana"` comes before `"apple"`.

**Sorting is stable**: equal elements keep their order.
{% endtab %}

{% tab title="Unreal" %}
**Sorting gives the same order on every machine, and is stable:** equal elements keep their order. `Sort` and `StableSort` are the same here.

Text sorts as an `FString` does in Unreal, which ignores case: `"apple"` comes before `"Banana"`.

To go through a map by key, call `KeySort` first.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
To go through a dictionary by key, sort the keys first:

```csharp
var keys = new List<int>(prices.Keys);
keys.Sort();
```

To sort in another order, see [Sort in your own order](../unity/linq.md#sort-in-your-own-order).

This differs from .NET in three ways:

- .NET promises no order for a dictionary or a set once something is removed. The match always keeps it.
- .NET sorts text by the machine's language. The match doesn't. See [Sort text](../unity/linq.md#sort-text).
- .NET's `List.Sort` isn't stable. A sort that was right in .NET is still right here. `BinarySearch` finds the same element as .NET's among equal ones.
{% endtab %}

{% tab title="Godot C#" %}
To go through a dictionary by key, sort the keys first:

```csharp
var keys = new List<int>(Prices.Keys);
keys.Sort();
```

To sort in another order, see [Sort in your own order](../godot-csharp/linq.md#sort-in-your-own-order).

This differs from .NET in three ways:

- .NET promises no order for a dictionary or a set once something is removed. The match always keeps it.
- .NET sorts text by the machine's language. The match doesn't. See [Sort text](../godot-csharp/linq.md#sort-text).
- .NET's `List.Sort` isn't stable. A sort that was right in .NET is still right here. `BinarySearch` finds the same element as .NET's among equal ones.
{% endtab %}

{% tab title="Three.js" %}
To sort text, use `names.sort()`, or compare with `<` and `>`. `localeCompare` gives an error (`PTS0002`).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Pass a collection to a method

A method that changes a list you pass it changes your list, as in C#:

```csharp
static void Restock(List<int> shelf) { shelf.Add(3); }
...
Restock(items);   // items has the 3
```

## Share a private collection

To keep a collection field private but let others read it, return it from a property:

```csharp
List<ItemStack> slots = new List<ItemStack>();
public IReadOnlyList<ItemStack> Slots => slots;   // or IEnumerable<T>, IReadOnlyCollection<T>, the list's own type
...
if (inventory.Slots.Count > 0) first = inventory.Slots[0];
```

- It works for a `List`, a `Dictionary` (as `IReadOnlyDictionary<K, V>`), a `HashSet` and an array.
- The property can only return the field, with `=>` or a `get`. One that does more, such as `=> full ? slots : spare`, gives an error where it's used.
{% endtab %}

{% tab title="Godot C#" %}
## Pass a collection to a method

A method that changes a list you pass it changes your list, as in C#:

```csharp
static void Restock(List<int> shelf) { shelf.Add(3); }
...
Restock(Items);   // Items has the 3
```

## Share a private collection

To keep a collection field private but let others read it, return it from a property:

```csharp
List<ItemStack> slots = new List<ItemStack>();
public IReadOnlyList<ItemStack> Slots => slots;   // or IEnumerable<T>, IReadOnlyCollection<T>, the list's own type
...
if (Inventory.Slots.Count > 0) First = Inventory.Slots[0];
```

- It works for a `List`, a `Dictionary` (as `IReadOnlyDictionary<K, V>`), a `HashSet` and an array.
- The property can only return the field, with `=>` or a `get`. One that does more, such as `=> full ? slots : spare`, gives an error where it's used.
{% endtab %}

{% tab title="Three.js" %}
## Copy and pass a collection

To copy a list, a map or a set, write the copy: `[...this.items]`, `new Map(m)` or `new Set(s)`.

{% hint style="info" %}
TypeScript shares a collection when you assign it. The match copies it instead. So what you assign to a variable or a field, or return, must be a new collection (`[]`, `new Map<K, V>()`, a call's result) or a copy you write.

A method can read a collection you pass it, but can't change it.
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
## Pass a collection to a method

A method that changes a map you pass it changes your map, as in C++. Declare `void Bump(TMap<FString, int32>& Of)` and call `Bump(Scores);`.

`TMap<FString, int32> Copy = Scores;` makes a copy.
{% endtab %}
{% endtabs %}

## Details

### Read or write past the end

The match never stops because of a missing key or an index past the end:

- A read gives the type's zero.
- A write past the end does nothing.

{% tabs %}
{% tab title="Unity / Godot C#" %}
Your code may expect an exception there. The compiler shows a hint on the lines where it can matter:

| You write | .NET | The match |
|---|---|---|
| `map[key]` of a key that isn't there | Throws `KeyNotFoundException` | Gives the value's zero (hint: ask with `TryGetValue`) |
| `queue.Dequeue()`, `stack.Pop()`, `Peek()` of an empty one | Throws `InvalidOperationException` | Gives the type's zero (hint: use `TryDequeue`) |
| `map.Add(key, value)` of a key that is there | Throws `ArgumentException` | Replaces the value (hint: use `TryAdd`) |
| A collection changed inside a `foreach` over it | Throws `InvalidOperationException` | Carries on: a list's loop reaches what was added (hint: loop over a copy) |
| `list[i]` past the end | Throws `ArgumentOutOfRangeException` | Reads the type's zero; a write does nothing |
| `GetRange`, `RemoveRange`, `IndexOf(x, start, count)` past the end | Throws | Takes the part inside the list |

You get no hint if your code checks first, with `Count`, `ContainsKey` or `TryGetValue` on the same collection.
{% endtab %}

{% tab title="Three.js" %}
**`pop()` on an empty list** gives the element type's zero. In ordinary JavaScript it gives `undefined`, so TypeScript may give `todo.pop()` the type `i32 | undefined` (`PTS0010` when you use it as an `i32`). Write `const at: i32 = todo.pop()!;`. The `!` only affects type checking. If zero is a valid item, check `todo.length` before you pop.

**`charAt` past the end of a text** gives `""`.
{% endtab %}

{% tab title="Unreal" %}
For a key that isn't there, `FindRef` gives zero, or the struct with its declared defaults, as in Unreal. `Find` gives `nullptr`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Set a capacity

The match plans its own memory. Setting a capacity does nothing, and neither do `EnsureCapacity` and `TrimExcess` as statements.
{% endtab %}

{% tab title="Three.js" %}
### Count characters

A text's `length`, `indexOf`, `slice` and `charAt` count characters. TypeScript counts UTF-16 units. The two only differ past U+FFFF: an emoji is one character here and two units in TypeScript.
{% endtab %}
{% endtabs %}

## If you get an error

Some code can't mean the same thing on every machine, so it gives an error when you build. The message names the line and says what to write.

{% tabs %}
{% tab title="Unity" %}
| You write | Why | Write instead |
|---|---|---|
| `var pick = c ? xs : ys; pick.Add(2);` | In C# `pick` is one of the two lists. In the match, a local is a copy | `if (c) xs.Add(2); else ys.Add(2);` |
| `Restock(new List<int>())` where `Restock` changes it | The change would have nowhere to go | `var made = new List<int>(); Restock(made);` |
| `Restock(byKey[1])`, `Restock(slots[0].items)` | An element is kept as a value, and changed by taking it out and putting it back | `var list = new List<int>(byKey[1]); Restock(list); byKey[1] = list;` |
| A comparer kept in a field or a local, or a collection made with one (`new HashSet<int>(comparer)`, `PCS0143`) | A comparer is .NET's own object | Write it in the call, `list.Sort((a, b) => a.CompareTo(b));` or `list.Sort(new ByHealth())`. Keys are compared by their value |
| `GetEnumerator()` | An enumerator is how `foreach` walks a collection | Write the `foreach` |
| `LinkedList`, `SortedDictionary`, `SortedSet`, `PriorityQueue` | They are .NET's own types | A `List`, `Dictionary` or `HashSet`, sorted where you read it in order |
| `IList<T>`, `IEnumerable<T>`, `IDictionary<K, V>` and the like, for a local, a parameter or a field | The match needs to know the exact type | The concrete one: `List<T>`, `Dictionary<K, V>` (a property that returns your field as one of them works, see above) |
| `count = list.RemoveAll(...)` behind `&&`, `\|\|` or `?:` | The loop runs before the line | `int removed = list.RemoveAll(...);` on a line of its own, then the test |

For comparers, see [Comparers](../unity/linq.md#comparers).
{% endtab %}

{% tab title="Godot C#" %}
| You write | Why | Write instead |
|---|---|---|
| `var pick = c ? xs : ys; pick.Add(2);` | In C# `pick` is one of the two lists. In the match, a local is a copy | `if (c) xs.Add(2); else ys.Add(2);` |
| `Restock(new List<int>())` where `Restock` changes it | The change would have nowhere to go | `var made = new List<int>(); Restock(made);` |
| `Restock(byKey[1])`, `Restock(slots[0].items)` | An element is kept as a value, and changed by taking it out and putting it back | `var list = new List<int>(byKey[1]); Restock(list); byKey[1] = list;` |
| A comparer kept in a field or a local, or a collection made with one (`new HashSet<int>(comparer)`, `PCS0143`) | A comparer is .NET's own object | Write it in the call, `list.Sort((a, b) => a.CompareTo(b));` or `list.Sort(new ByHealth())`. Keys are compared by their value |
| `GetEnumerator()` | An enumerator is how `foreach` walks a collection | Write the `foreach` |
| `LinkedList`, `SortedDictionary`, `SortedSet`, `PriorityQueue` | They are .NET's own types | A `List`, `Dictionary` or `HashSet`, sorted where you read it in order |
| `IList<T>`, `IEnumerable<T>`, `IDictionary<K, V>` and the like, for a local, a parameter or a field | The match needs to know the exact type | The concrete one: `List<T>`, `Dictionary<K, V>` (a property that returns your field as one of them works, see above) |
| `count = list.RemoveAll(...)` behind `&&`, `\|\|` or `?:` | The loop runs before the line | `int removed = list.RemoveAll(...);` on a line of its own, then the test |

For comparers, see [Comparers](../godot-csharp/linq.md#comparers).
{% endtab %}

{% tab title="Godot" %}
| You write | Why | Write instead |
|---|---|---|
| `var items := []`, `var bag: Dictionary = {}` | The match needs to know the type inside | `var items: Array[int] = []`, `var bag: Dictionary[int, String] = {}` |
| `items.filter(...)`, `items.map(...)` and other methods not in the table above (`PGD0022`) | Simulated code doesn't have them | A `for` loop, or the call in a view or `_process`, where all of Godot's methods work |
| `sort()` of an `Array` that isn't of `int`, `float` or `String` | The match sorts numbers and text | Keep what you sort by in an `Array[int]`, `Array[float]` or `Array[String]` |
| A command parameter that is an `Array[String]`, a `PackedStringArray`, a `Dictionary` or a nested `Array` (`PGD0055`) | A command carries plain values, `String`, nodes and `Array`s of plain values | Send each text in a command of its own, or a number that stands for it |
{% endtab %}

{% tab title="Three.js" %}
| You write | Why | Write instead |
|---|---|---|
| An untyped `[]`, `new Map()` or `new Set()`, or `any[]` (`PTS0001`) | The match needs to know the type inside | `i32[]`, `new Map<PlayerID, i32>()`, `new Set<i32>()` |
| A `readonly` list, or a list of lists (`PTS0001`) | The match can't hold it | A plain list of one of the types above |
| `map`, `filter`, `find`, `some`, `concat` or `slice(a, b)` of a list (`PTS0002`) | Simulated code doesn't have them | A `for...of` loop |
| `const pick = this.items; pick.push(2);` | In TypeScript `pick` is the field. In the match it would be a copy | `this.items.push(2);`, or copy it on purpose: `const pick = [...this.items];` |
| `items.push(...more)`, `const n = items.push(x)` | `push` takes one value at a time, and returns nothing | Push each in a loop, on a line of its own |
| `items.splice(i, 2)`, `items.splice(i, 1, x)` | `splice` takes one out or puts one in | One `splice` for each |
| `items.sort()` of a list that isn't of text | It would sort numbers as text | `items.sort((a, b) => a - b)` |
| `a === b` of lists, maps or sets | It would ask whether they are the same object | Compare their sizes and elements in a loop |
| A list, a map or a set in an `Input` | An input is sent every tick, and holds plain values | A number for each, or a command |
| A `string[]`, a `Map` or a `Set` as a command's parameter | A command carries text and plain lists | Send each text in a command of its own |
{% endtab %}

{% tab title="Unreal" %}
| You write | Why | Write instead |
|---|---|---|
| `TMap<float, int32>`, a map keyed by a struct, `TSet<FVector>` | A key has to be the same on every machine | A whole number, `FString`, an enum, `FPlayerID` or an Actor pointer |
| `Items.GetData()`, `Heapify`, `SetNumUninitialized` | The match plans its own memory | `Items[Index]`, `Sort`, `SetNum` |
| `while (Scores.FindOrAdd(Key) < 5)`, `if (... && Books.AddUnique(3) == 0)`, `while (Books.Remove(3) > 0)` | A call that changes the collection needs a line of its own | Put it in a local before the line, or, for a `while`, in the loop with a `break` |
| `for (const auto& Pair : Scores) Pair.Value = 1;` | A `const` pair can't be changed | `for (auto& Pair : Scores)` |
| `Pair.Key = ...` | A key can't be changed in place | Remove the pair and add one |
| `TPair<FString, int32> Best;`, `int32* Kept` kept in a field | The match holds collections, not their pairs or pointers into them | Keep the key and the value |
| `Books.Append(Names)` of another type | `Append` takes a `TArray` of what this one holds | A `TArray` of the same type |
| A `TArray<FString>` as a command's parameter | A command can't take a list of text from Unreal yet | Send one `FString`, or a command for each |

A `UPROPERTY` collection with a key or item the match can't hold, such as `TMap<FName, int32>`, isn't part of the match. It stays local, only on this machine.
{% endtab %}
{% endtabs %}

## Next

- [Text and numbers](text.md): keep text in the match and write numbers into it.
- [Random numbers](random.md): roll the same numbers on every machine.
- [Commands: changing the match from UI](commands.md): change the match from a button or a HUD.
