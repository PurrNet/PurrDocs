---
description: Keep lists, maps and sets in match state, which methods you can call on them, and where they behave differently.
---

# Lists, maps and sets

Your simulated code keeps its state in the lists, maps and sets you already use. A collection in a simulated field is part of the match like any other field: it is sent, rolled back, replayed and checked every tick, and it holds the same values on every machine.

You call the methods you already know. The few that can't mean the same thing on every machine are refused on the line, with what to write instead.

## A scoreboard

This scoreboard keeps each player's score in a map, the last five scoring ticks in a list, and the scores reached in a set:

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

{% tab title="Unreal" %}
A `UPROPERTY` that is a `TArray`, `TMap` or `TSet` is the match's. Unreal's version keeps the scores, the recent ticks and the scores reached; it has no list of names, because simulated code can't sort a `TArray` yet (see [Order and sorting](#order-and-sorting)).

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

Notice the two comments in `Tally`: the names sort the same way on every machine, and the map is walked in the order its keys were added. Both are explained under [Order and sorting](#order-and-sorting).

## What you can call

{% tabs %}
{% tab title="Unity" %}
You can use `List<T>`, `Dictionary<K, V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>` and arrays. You can also use LINQ on them, and each chain becomes one loop (see [LINQ](../unity/linq.md)).
{% endtab %}

{% tab title="Godot C#" %}
You can use `List<T>`, `Dictionary<K, V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>` and arrays. You can also use LINQ on them, and each chain becomes one loop (see [LINQ](../godot-csharp/linq.md)).
{% endtab %}

{% tab title="Unreal" %}
You can use `TArray<T>`, `TMap<K, V>` and `TSet<T>`, as fields, locals, and fields of your `USTRUCT`s, and an `FString` in them. A field starts with what its initializer or the Details panel gives it: `TMap<FString, int32> Scores = { {TEXT("ann"), 5}, {TEXT("bo"), 2} };`.

| Collection | What works |
|---|---|
| `TArray<T>` | `Num`, `IsEmpty`, `Contains`, `Find` and `IndexOfByKey` (`INDEX_NONE` where it isn't there), `Last`, `IsValidIndex`, `Add`, `Push`, `Emplace`, `AddUnique`, `Insert(Item, Index)`, `Append` (a `TArray`, or `{1, 2}`), `Remove` (every one), `RemoveSingle` (the first), `RemoveAt`, `Swap`, `SetNum`, `Empty`, `Reset`, `[Index]`, and `for` over it |
| `TMap<K, V>` | `Num`, `IsEmpty`, `Contains`, `[Key]`, `Find`, `FindRef`, `FindOrAdd`, `FindChecked`, `Add(Key, Value)`, `Add(Key)`, `Emplace`, `Remove`, `Empty`, `Reset`, `GenerateKeyArray(Out)`, `GenerateValueArray(Out)`, and `for (auto& Pair : Map)` or `for (auto& [Key, Value] : Map)` |
| `TSet<T>` | `Num`, `IsEmpty`, `Contains`, `Add`, `Remove`, `Empty`, `Reset`, and `for (const auto& Item : Set)` |

A map's key or a set's item is a whole number, `FString`, an enum, an `FPlayerID` or a pointer to a simulated Actor. A struct's fields can be changed in place: `Stats.FindOrAdd(2).Rounds.Add(5);`, `Rows[1].Books.AddUnique(1);`, or through a reference, `FBagStats& Row = Rows[At];`.

`Find` gives a pointer you test and write through, as in Unreal:

```cpp
if (int32* Score = Scores.Find(TEXT("ann")))
{
	*Score += 100;
}
```

A method that changes a map you hand it changes your map, as in C++: `void Bump(TMap<FString, int32>& Of)`, called as `Bump(Scores);`. A copy, `TMap<FString, int32> Copy = Scores;`, is a copy.

In a simulated Blueprint graph, an array, map or set variable is the match's too, with Unreal's own nodes for them ([Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Collection | What works |
|---|---|
| `List<T>` | `Add`, `AddRange`, `Insert`, `InsertRange`, `Remove`, `RemoveAt`, `RemoveAll`, `RemoveRange`, `Clear`, `Contains`, `IndexOf` and `LastIndexOf` (of a part too), `Find`, `FindLast`, `FindAll`, `FindIndex`, `FindLastIndex`, `Exists`, `TrueForAll`, `ForEach`, `ConvertAll`, `Sort` (and with a comparison), `BinarySearch` (numbers and enums), `Reverse` (of a part too), `GetRange`, `Slice`, `CopyTo`, `ToArray`, `Count`, the indexer, LINQ |
| `Dictionary<K, V>` | `Add`, `TryAdd`, `Remove` (with the value too), `ContainsKey`, `ContainsValue`, `TryGetValue`, `GetValueOrDefault`, `Clear`, `Count`, the indexer, `Keys` and `Values` (looped over, counted, queried, made into a list), LINQ |
| `HashSet<T>` | `Add`, `Remove`, `RemoveWhere`, `Contains`, `TryGetValue`, `Clear`, `Count`, `UnionWith`, `ExceptWith`, `IntersectWith`, `SymmetricExceptWith`, `Overlaps`, `SetEquals`, `IsSubsetOf`, `IsSupersetOf` and the proper ones, LINQ |
| `Queue<T>` | `Enqueue`, `Dequeue`, `TryDequeue`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |
| `Stack<T>` | `Push`, `Pop`, `TryPop`, `Peek`, `TryPeek`, `Contains`, `Clear`, `Count`, `ToArray`, `foreach`, LINQ |

You make a collection from another as in C#: `new List<int>(set)`, `new List<int>(map.Keys)`, `new HashSet<int>(list)`, `new Queue<int>(list)`.

Setting a capacity, and `EnsureCapacity` and `TrimExcess` as statements, do nothing. The simulation plans its own memory.

### Passing a collection to a method

A method that changes a list you hand it changes your list, as in C#:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
static void Restock(List<int> shelf) { shelf.Add(3); }
...
Restock(items);   // items has the 3
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
static void Restock(List<int> shelf) { shelf.Add(3); }
...
Restock(Items);   // Items has the 3
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Exposing a collection through a property

To keep a collection field private, you can hand it out through a property that returns the field as it is. Wherever that property is used, by your class or by another class through a reference, it is the field itself:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
List<ItemStack> slots = new List<ItemStack>();
public IReadOnlyList<ItemStack> Slots => slots;   // or IEnumerable<T>, IReadOnlyCollection<T>, the list's own type
...
if (inventory.Slots.Count > 0) first = inventory.Slots[0];
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
List<ItemStack> slots = new List<ItemStack>();
public IReadOnlyList<ItemStack> Slots => slots;   // or IEnumerable<T>, IReadOnlyCollection<T>, the list's own type
...
if (Inventory.Slots.Count > 0) First = Inventory.Slots[0];
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
This works for a `List`, a `Dictionary` (as `IReadOnlyDictionary<K, V>`), a `HashSet` and an array, with an `=>` or a `get` that only returns the field. A property whose code does more (`=> full ? slots : spare`) is refused where it's used, and the message says so.
{% endtab %}

{% tab title="Godot" %}
You can use `String`, `Array[T]`, the `Packed*Array`s and `Dictionary[K, V]`. A `Dictionary[K, bool]` works as a set: what it holds is its keys.

An untyped `Array` or `Dictionary` is refused (`PGD0005`, `PGD0008`). Write the typed one: `Array[int]`, `Dictionary[int, String]`.

| Collection | What works |
|---|---|
| `Array[T]`, `Packed*Array` | `size`, `is_empty`, `append`, `push_back`, `push_front`, `insert`, `remove_at`, `erase`, `clear`, `has`, `find`, `front`, `back`, `pop_back`, `resize`, `reverse`, `sort` (of `int`, `float` and `String`), `duplicate`, `[i]`, `in`, `for` |
| `Dictionary[K, V]` | `size`, `is_empty`, `has`, `get` (with a default too), `erase`, `clear`, `keys`, `values`, `duplicate`, `[key]`, `in`, `for` |

A method of an `Array` or a `Dictionary` that isn't in the table is refused (`PGD0022`), and the message says where to move it: a view or `_process`, where all of Godot's methods work.
{% endtab %}

{% tab title="Three.js" %}
You can use `T[]`, `Map<K, V>` and `Set<T>`, each with its element type written out: `i32[]`, `new Map<PlayerID, i32>()`, `new Set<i32>()`. An untyped `[]`, `new Map()` or `new Set()`, `any[]`, a `readonly` list and a list of lists are refused (`PTS0001`).

| Collection | What works |
|---|---|
| `T[]` | `length`, `[i]`, `push`, `pop`, `shift`, `splice(i, 1)` (take one out), `splice(i, 0, x)` (put one in), `includes`, `indexOf`, `sort` (with a numeric comparison, or none for `string[]`), `length = 0`, `[...items]`, `for...of` |
| `Map<K, V>` | `size`, `get(k) ?? d`, `set`, `has`, `delete`, `clear`, `new Map(m)`, `for (const [k, v] of map)`, `keys()` and `values()` in a `for...of` |
| `Set<T>` | `size`, `add`, `has`, `delete`, `clear`, `new Set(s)`, `for...of` |

A map's or a set's keys are `i32`, `string`, `PlayerID` or a simulated object. A `number` key is refused (`PTS0001`, naming `i32`). A list holds numbers, booleans, strings, `Vec2`s, `Vec3`s, `Quat`s, players or simulated objects.

`map`, `filter`, `find`, `some`, `concat` and `slice(a, b)` of a list are refused (`PTS0002`): write a `for...of` instead.

{% hint style="info" %}
A list, a map or a set is copied where TypeScript would share it. One assigned whole to a variable, a field or a return value is either a new one (`[]`, `new Map<K, V>()`, a call's result) or a copy you write (`[...this.items]`, `new Map(m)`, `new Set(s)`). One handed to a method is read there, never changed.
{% endhint %}
{% endtab %}
{% endtabs %}

## Where it differs

Nothing a simulated game does can stop a tick with an exception, and nothing touches memory it shouldn't. So where your language would throw or fail, the match carries on by one rule: a read past the end of a list, or of a key that isn't there, gives the type's zero, and a write past the end does nothing.

{% tabs %}
{% tab title="Unity / Godot C#" %}
Where that can matter, the compiler shows a hint on the line:

| You write | .NET | The simulation |
|---|---|---|
| `map[key]` of a key that isn't there | Throws `KeyNotFoundException` | Gives the value's zero (hint: ask with `TryGetValue`) |
| `queue.Dequeue()`, `stack.Pop()`, `Peek()` of an empty one | Throws `InvalidOperationException` | Gives the type's zero (hint: use `TryDequeue`) |
| `map.Add(key, value)` of a key that is there | Throws `ArgumentException` | Replaces the value (hint: use `TryAdd`) |
| A collection changed inside a `foreach` over it | Throws `InvalidOperationException` | Carries on: a list's loop reaches what was added (hint: loop over a copy) |
| `list[i]` past the end | Throws `ArgumentOutOfRangeException` | Reads the type's zero; a write does nothing |
| `GetRange`, `RemoveRange`, `IndexOf(x, start, count)` past the end | Throws | Takes the part inside the list |

No hint appears where your code checks first (`Count`, `ContainsKey` or `TryGetValue` on the same collection before the line).
{% endtab %}

{% tab title="Three.js" %}
In simulated code, `pop()` on an empty list gives the element type's zero. TypeScript still checks the standard array signature, though, so `todo.pop()` on an `i32[]` can have the type `i32 | undefined` (`PTS0010` when you use it as an `i32`). Write `const at: i32 = todo.pop()!;` in simulated code. The `!` only affects type checking. If zero is a valid item and you need to tell an empty list apart, check `todo.length` before popping. In ordinary JavaScript, an empty array's `pop()` returns `undefined`.

`charAt` past the end of a text gives `""`.
{% endtab %}

{% tab title="Unreal" %}
`FindRef` of a key that isn't there gives zero, or the struct as it declares itself, as in Unreal. `Find` of one gives `nullptr`.
{% endtab %}
{% endtabs %}

## Order and sorting

**Maps and sets keep insertion order.** A map and a set go through their keys in the order they were added, always, on every machine.

{% tabs %}
{% tab title="Unity / Godot C#" %}
.NET does the same until something is removed, and from then on promises no order. If your code reads a dictionary's keys in order, sort them:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
var keys = new List<int>(prices.Keys);
keys.Sort();
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
var keys = new List<int>(Prices.Keys);
keys.Sort();
```
{% endtab %}
{% endtabs %}

**Sorting is stable**: equal elements keep their order. Text is sorted ordinally, by each character's number in Unicode, which is the same on every machine. That means every capital letter comes before every small letter, so `"Banana"` comes before `"apple"`.

{% tabs %}
{% tab title="Unity" %}
.NET's `List.Sort` isn't stable, so a sort that was right in .NET is still right here. .NET's `Sort()` of strings follows the language the machine is set to, while the simulation's is ordinal (see [Text in order](../unity/linq.md#text-in-order)). `BinarySearch` finds the same element .NET's does among equal ones.
{% endtab %}

{% tab title="Godot C#" %}
.NET's `List.Sort` isn't stable, so a sort that was right in .NET is still right here. .NET's `Sort()` of strings follows the language the machine is set to, while the simulation's is ordinal (see [Text in order](../godot-csharp/linq.md#text-in-order)). `BinarySearch` finds the same element .NET's does among equal ones.
{% endtab %}

{% tab title="Three.js" %}
`localeCompare` is refused (`PTS0002`): compare with `<` and `>`, or use `names.sort()`.

A text's `length`, `indexOf`, `slice` and `charAt` count characters, where TypeScript counts UTF-16 units. The two only differ past U+FFFF: an emoji is one character here and two units in TypeScript.
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: sorting. `TArray::Sort` and `TMap::KeySort` are refused in simulated code. Keep things in the order you add them, or pick the one you want with a loop.
{% endhint %}
{% endtab %}
{% endtabs %}

## What is refused, and what to write

{% tabs %}
{% tab title="Unity / Godot C#" %}
| You write | Why | Write instead |
|---|---|---|
| `var pick = c ? xs : ys; pick.Add(2);` | In C# `pick` is one of the two lists; in the simulation a local is a copy | `if (c) xs.Add(2); else ys.Add(2);` |
| `Restock(new List<int>())` where `Restock` changes it | The change would have nowhere to go | `var made = new List<int>(); Restock(made);` |
| `Restock(byKey[1])`, `Restock(slots[0].items)` | An element is kept as a value, and changed by taking it out and putting it back | `var list = new List<int>(byKey[1]); Restock(list); byKey[1] = list;` |
| A comparer kept in a field or a local, or a collection made with one (`new HashSet<int>(comparer)`, `PCS0143`) | A comparer is .NET's own object | Write it in the call, `list.Sort((a, b) => a.CompareTo(b));` or `list.Sort(new ByHealth())` (see the LINQ page, linked below); keys are compared by their value |
| `GetEnumerator()` | An enumerator is how `foreach` walks a collection | Write the `foreach` |
| `LinkedList`, `SortedDictionary`, `SortedSet`, `PriorityQueue` | They are .NET's own | A `List`, `Dictionary` or `HashSet`, sorted where you read it in order |
| `IList<T>`, `IEnumerable<T>`, `IDictionary<K, V>` and the like, for a local, a parameter or a field | The simulation holds a collection it knows | The concrete one: `List<T>`, `Dictionary<K, V>` (a property that hands out your field as one of them works, see above) |
| `count = list.RemoveAll(...)` behind `&&`, `\|\|` or `?:` | The loop runs before the line | `int removed = list.RemoveAll(...);` on a line of its own, then the test |
{% endtab %}

{% tab title="Godot" %}
| You write | Why | Write instead |
|---|---|---|
| `var items := []`, `var bag: Dictionary = {}` | The match holds a collection of one type | `var items: Array[int] = []`, `var bag: Dictionary[int, String] = {}` |
| `items.filter(...)`, `items.map(...)` and other methods not in the table above | They aren't the match's | A `for` loop, or the call in a view or `_process` |
| `sort()` of an `Array` that isn't of `int`, `float` or `String` | The match sorts numbers and text | Keep what you sort by in an `Array[int]`, `Array[float]` or `Array[String]` |
| A command parameter that is an `Array[String]`, a `PackedStringArray`, a `Dictionary` or a nested `Array` (`PGD0055`) | A command carries plain values, `String`, nodes and `Array`s of plain values | Send each text in a command of its own, or a number that stands for it |
{% endtab %}

{% tab title="Three.js" %}
| You write | Why | Write instead |
|---|---|---|
| `const pick = this.items; pick.push(2);` | In TypeScript `pick` is the field; in the match it would be a copy | `this.items.push(2);`, or copy it on purpose: `const pick = [...this.items];` |
| `items.push(...more)`, `const n = items.push(x)` | `push` takes values one at a time, and returns nothing | Push each in a loop, on a line of its own |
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
| `Scores.KeySort(...)`, `Books.Sort()`, `Scores.CreateIterator()`, `Seen.FindOrAdd(3)` | They aren't the match's | The methods in the table above; `for` to go through one |
| `while (Scores.FindOrAdd(Key) < 5)`, `if (... && Books.AddUnique(3) == 0)`, `while (Books.Remove(3) > 0)` | A call that changes the collection needs a line of its own | Put it in a local before the line, or, for a `while`, in the loop with a `break` |
| `for (const auto& Pair : Scores) Pair.Value = 1;` | A `const` pair can't be changed | `for (auto& Pair : Scores)` |
| `Pair.Key = ...` | A key can't be changed in place | Remove the pair and add one |
| `TPair<FString, int32> Best;`, `int32* Kept` kept in a field | The match holds collections, not their pairs or pointers into them | Keep the key and the value |
| `Books.Append(Names)` of another type | `Append` takes a `TArray` of what this one holds | |
| A `TArray<FString>` as a command's parameter | A command can't take a list of text from Unreal yet | Send one `FString`, or a command for each |

A `UPROPERTY` collection whose key or item the match can't hold, such as `TMap<FName, int32>`, isn't the match's: it stays this machine's.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
For comparers and sorting in your own order, see [A sort in an order of your own](../unity/linq.md#a-sort-in-an-order-of-your-own).
{% endtab %}

{% tab title="Godot C#" %}
For comparers and sorting in your own order, see [A sort in an order of your own](../godot-csharp/linq.md#a-sort-in-an-order-of-your-own).
{% endtab %}
{% endtabs %}

Every message names the line and says what to write.

{% tabs %}
{% tab title="Unity" %}
## Reading collections from a HUD or a view

Plain C# (`MonoBehaviour` HUDs, `[View]` methods) can read simulated lists of numbers, booleans, enums, vectors, `Entity`, simulated class references, `ScriptableObject` assets, and structs of them. A HUD can also read a `List<string>` event log, `Dictionary<int, int>` resource counts or a `HashSet<int>` of discovered IDs directly. The same collection object is refilled every frame, so a HUD that keeps a reference to it sees changes and clears.

The scoreboard's `recent` list above, for example, shows the latest match values in plain C#.

{% hint style="warning" %}
A simulated array, such as `int[] switches`, works inside the simulation, but plain C# only ever sees its starting value (`PCS0601`). That includes a PlayMode test, and every script that reads the field, even when the warning points at just one of them. Use `public List<int> switches = new List<int>();` for live reads, or expose just the count or value the HUD needs in a simulated field.
{% endhint %}

For example, if a HUD needs the current sequence of simulated lighthouses, declare `public List<Lighthouse> lights;` on the simulated script and assign the scene objects in the Inspector. The HUD then reads `line.lights.Count` and `line.lights[i]`. If the HUD only needs a count, keep the array and update an `int` field in the simulation instead.

To change the match from the HUD, send a [command](commands.md). Editing a displayed collection only changes this machine's copy.
{% endtab %}

{% tab title="Three.js" %}
## Reading collections from the page

The page reads a list as a frozen array, a map as a `Map` and a set as a `Set`, in the order the match keeps them. Simulated objects in them are the live objects, and text is a plain string.
{% endtab %}

{% tab title="Unreal" %}
## Reading collections in Tick

An Actor's `TArray`, `TMap` and `TSet` fields are shown on the Actor, as the match has them, every frame. Read them in `Tick` or a local handler as you would any field. Writing to one there is refused, as any write to the match from this machine's code is: to change the match, send a [command](commands.md).
{% endtab %}
{% endtabs %}

## Next

- [Text and numbers](text.md): text in match state and how numbers are written into it.
- [Random numbers](random.md): rolling the same numbers on every machine.
- [Commands and ownership](commands.md): changing the match from a button or a HUD.
