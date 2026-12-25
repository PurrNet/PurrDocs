---
description: Use LINQ on lists, arrays, sets and dictionaries in simulated code, and see where it differs from .NET.
---

# LINQ

You can use LINQ in simulated code as in any C# script: `Where`, `Select`, `OrderBy`, `First`, `Count`, `Sum` and the rest.

## Count, add up and find the nearest

{% code title="Squad.cs" %}
```csharp
using System.Collections.Generic;
using System.Linq;

public struct Unit
{
    public int team, hp;
    public float distance;
}

public class Squad : SimulatedIdentity
{
    public List<Unit> units = new List<Unit>();
    public List<string> names = new List<string>();
    public int alive, health, nearestTeam;
    public string first = "";

    [Simulate]
    void Tally()
    {
        alive = units.Count(u => u.hp > 0);                                   // one loop that counts
        health = units.Where(u => u.team == 1).Sum(u => u.hp);                // one loop that adds
        nearestTeam = units.OrderBy(u => u.distance).FirstOrDefault().team;   // the nearest: no list, no sort
        first = names.OrderBy(n => n).FirstOrDefault() ?? "";                 // "Banana" before "apple", everywhere
    }
}
```
{% endcode %}

* Start the file with `using System.Linq;`.
* **Most chains cost one loop**, the loop you would write by hand. A chain makes a list only when it needs one.
* **Finding the nearest doesn't sort.** `OrderBy(...)` followed by `FirstOrDefault()` is one loop that keeps the nearest unit so far.
* **Text sorts the same on every machine.** Capitals come before small letters, so `"Banana"` comes before `"apple"` ([Sort text](#sort-text)).

## Loop over a chain or keep it

* **To loop over the results**, use a `foreach` over the chain. It is one loop, with your body inside it. A sorted chain makes a list first.
* **To keep the results**, end the chain with `ToList()`, `ToArray()`, `ToDictionary(...)` or `ToHashSet()`. That makes one collection.
* **To add the results to a list you have**, use `list.AddRange(chain)`.

A list's own `Find`, `FindLast`, `FindAll`, `FindIndex`, `Exists` and `TrueForAll` work too. Each is one loop.

## Sort in your own order

Pass a comparison to `Sort`: `units.Sort((a, b) => a.hp.CompareTo(b.hp))`. All of these work:

| You write | What happens |
|---|---|
| `units.Sort((a, b) => a.hp.CompareTo(b.hp))`, `units.Sort(delegate (Unit a, Unit b) { ... })` | Sorts by your comparison |
| `units.Sort(ByHealth)`, with a static method of yours | The sort calls your method |
| `units.Sort(new ByHealth())`, with a class of yours that is an `IComparer<Unit>` and has no fields | Sorts by its `Compare` |
| `units.Sort(Comparer<Unit>.Create((a, b) => ...))` | Sorts by the comparison inside |
| `scores.Sort(Comparer<int>.Default)`, `names.Sort(StringComparer.Ordinal)`, `StringComparer.OrdinalIgnoreCase` | The usual order of numbers, enums and text ([Sort text](#sort-text)) |
| `Array.Sort(scores)`, `Array.Sort(units, ...)` with any of the above | The same, for an array |
| `units.OrderBy(u => u.hp, Comparer<int>.Default)`, `MaxBy(..., Comparer<int>.Default)` | The same as with no comparer |

{% hint style="info" %}
**Equal elements stay in the order they came.** .NET's `List.Sort` and `Array.Sort` don't promise that, and can move equal elements around in a list of more than 16. So .NET and the match can give different orders for the same list. If the order of equal elements matters, add a second comparison: `a.hp != b.hp ? a.hp.CompareTo(b.hp) : a.id.CompareTo(b.id)`. Both then agree.
{% endhint %}

## Sort text

The match sorts text in one order on every machine, called **ordinal**: character by character, by each character's number in Unicode. This applies to:

* `OrderBy` and `ThenBy` by a name, and `Min` and `Max` of text;
* `names.Sort()`, `a.CompareTo(b)`, `string.Compare` and `string.CompareOrdinal`.

What that means for your lists:

* Words made only of small letters come out as you expect, with `"app"` before `"apple"`.
* Every capital comes before every small letter, so `"Banana"` comes before `"apple"`.
* Accented letters come after plain ones, so `"é"` comes after `"z"`.

Ordinary .NET follows the language each machine is set to. Two players could then sort the same names two different ways.

**To ignore case**, use one of these. For this, only ASCII letters count as the same letter in another case:

* `string.Compare(a, b, StringComparison.OrdinalIgnoreCase)`
* `string.Compare(a, b, true)`
* `OrderBy(n => n, StringComparer.OrdinalIgnoreCase)`

**If you name a culture**, such as `StringComparison.CurrentCulture` or `StringComparer.InvariantCulture`, you still get the ordinal order. A hint on the line tells you. Write `Ordinal` or `OrdinalIgnoreCase` instead.

The order is the same as .NET's `StringComparer.Ordinal`, with one exception. Characters past U+FFFF (emoji) come after U+E000 to U+FFFF here, and before them in .NET.

## Everything you can use

**Sources**: `List<T>`, arrays, `HashSet<T>`, `Dictionary<K, V>` (its entries, `Keys`, `Values`), `Queue<T>` (first to last), `Stack<T>` (top to bottom), text (its characters), `Enumerable.Range(start, count)`, what `FindAll<T>()` finds, and a `Query<Row>`.

| To | Use |
|---|---|
| Pick | `Where`, `Take`, `Skip`, `TakeWhile`, `SkipWhile`, `Distinct`, `OfType` |
| Change each one | `Select`, `SelectMany`, `Cast`, `AsEnumerable` |
| Order | `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending`, `Reverse` |
| Combine | `Concat`, `Append`, `Prepend`, `DefaultIfEmpty`, `Zip`, `Union`, `Except`, `Intersect`, `Join` |
| Group | `GroupBy`, `Chunk` |
| Count and test | `Count`, `LongCount`, `Any`, `All`, `Contains`, `SequenceEqual` |
| Work out a value | `Sum`, `Average`, `Min`, `Max`, `MinBy`, `MaxBy`, `Aggregate` |
| Take one | `First`, `FirstOrDefault`, `Last`, `LastOrDefault`, `Single`, `SingleOrDefault`, `ElementAt`, `ElementAtOrDefault` |
| Make a collection | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet` |

**Query syntax** works too:

* `from x in source`, and `from T x in` with the type the source holds;
* `where`, `select`, `let` and `select ... into`;
* `orderby`, with more keys and `descending`;
* a second `from`, `join ... on ... equals`, and `group ... by`, also with `into`.

**On one group** from `GroupBy`, you can use `g.Key`, `Count`, `Sum`, `Min`, `Max`, `Average`, `Any`, `All`, `Where`, `Select`, `OrderBy`, `First`, `Last` and `foreach`.

**On all the groups**, you can use `Where`, `Select`, `OrderBy(g => g.Key)`, `ToDictionary`, `Count`, `First().Key`, `MaxBy(...).Key` and `foreach`.

## What each call costs

### One loop

| You write | It becomes |
|---|---|
| `enemies.Count(e => e.hp > 0)` | One loop that counts |
| `scores.Where(s => s > 2).Sum()` | One loop that adds |
| `scores.Average()` | One loop that adds and counts |
| `scores.Aggregate(0, (total, s) => total + s)` | One loop that keeps the total |
| `units.OrderBy(u => u.distance).First()` | One loop that keeps the nearest so far: no list, no sort |
| `units.OrderBy(u => u.team).ThenBy(u => u.hp).First()` | The same, with ties broken by the second key |
| `units.OrderBy(u => u.distance).First(u => u.ready)` | The nearest of the ready ones, in the same loop |
| `units.MinBy(u => u.distance)`, `MaxBy(...)` | The same loop: the nearest (or farthest), and the first of them if two are equally near |
| `items.OrderBy(i => i.name).First()`, `names.Min()` | The same loop, by text ([Sort text](#sort-text)) |
| `from u in units where u.hp > 0 orderby u.distance select u.name` | The same as `units.Where(...).OrderBy(...).Select(...)`. A `let` is a local in the loop. |
| `scores.Take(3)`, `Skip(2)`, `TakeWhile(...)`, `SkipWhile(...)` | A count or a test in the loop, which ends it or skips to the next |
| `list.AsEnumerable().Reverse()`, `queue.Reverse()` | The loop, running from the end |
| `Enumerable.Range(0, n)` | A `for` loop |
| `a.Zip(b, (x, y) => x + y)`, `a.Zip(b)` | The loop over `a`, reading `b` by position |
| `a.SequenceEqual(b)` | One loop that compares by position, plus the counts |
| `units.OfType<Unit>()`, `Cast<Unit>()` of a `List<Unit>`, `objects.OfType<GameObject>()` | The list as it is. `OfType` skips a missing one, as in .NET. |

### More than one loop

| You write | It becomes |
|---|---|
| `a.Concat(b).Count(...)` | The loop over `a`, then the same loop over `b` |
| `bins.SelectMany(b => b.items)`, `from b in bins from i in b.items` | The loop over `bins`, with a loop over each one's items inside it. A `foreach` over it that uses `break` makes a list, with a hint. |
| `ids.Append(9)`, `Prepend(0)`, `DefaultIfEmpty(-1)` | The loop, plus the later steps once more for the added value. That is after the loop for `Append`, before it for `Prepend`, and only when nothing came for `DefaultIfEmpty`. |

### Makes a list, set or dictionary

A sorted chain that you keep or loop over makes a list. A hint on the line says what it costs.

| You write | It becomes |
|---|---|
| `ToList()`, `ToArray()`, a sorted chain you keep or loop over | One list, with a hint |
| `units.OrderBy(u => u.hp).Take(3)`, `.OrderBy(...).Where(...).Select(...).ToList()`, `.OrderBy(...).ElementAt(2)` | The sorted list, then a loop over it with the steps after the sort, with a hint |
| `ToDictionary(...)`, `ToHashSet()` | One dictionary or set, filled in the loop |
| `scores.Distinct()` | A set of what the loop has already met |
| `a.Union(b)` | The two loops of `Concat`, with a set of what has been met |
| `a.Except(b)`, `a.Intersect(b)` | A set of `b`, then the loop over `a`. Each value passes once, if it isn't in the set (or, for `Intersect`, if it is). |
| `items.Chunk(3)` | A list of three, filled in the loop and passed on when full. The last, shorter one comes after the loop. |
| `items.GroupBy(i => i.kind)` | A loop that puts each row in its key's list, then a loop over the groups. `g.Count()`, `g.Sum(...)` and chains over `g` read that group's list. |
| `orders.Join(units, o => o.unit, u => u.id, (o, u) => ...)` | A dictionary of `units` by key, then the loop over `orders`. For each order, a loop over the units with its key. |

## Where results differ from .NET

An exception never stops a tick of the match. Where .NET throws, simulated code gives a default value and goes on:

| You write | .NET | In the match |
|---|---|---|
| `First()`, `Last()`, `Single()`, `ElementAt(i)`, `Aggregate(f)`, `MinBy(f)`, `MaxBy(f)` of nothing | Throws `InvalidOperationException` (`MinBy` and `MaxBy` of a class give `null`) | The type's zero, as the `...OrDefault` forms give |
| `Min()` of nothing | Throws | The type's greatest value |
| `Max()` of nothing | Throws | The type's least value |
| `Average()` of nothing | Throws | 0 |
| `Min()`, `Max()` of no text | `null` | `""` |
| `Single(...)` where more than one matches | Throws | The first that matches |
| `ToDictionary(...)` where two have the same key | Throws `ArgumentException` | The later one's value |
| `Sum()` of ints past the int range | Throws `OverflowException` | Wraps, as int arithmetic does |
| `OrderBy(i => i.name)`, `names.Sort()`, `a.CompareTo(b)`, `string.Compare(a, b)` | The order of the language the machine is set to | Ordinal, the same on every machine ([Sort text](#sort-text)) |
| A sort key that is NaN | Sorted first | Not chosen, unless it's the first row's, which is kept. No comparison with a NaN is true. |

### Order of the results

These are the same as in .NET:

* `OrderBy` keeps equal keys in the order they came. `First` takes the first of them, and `Last` the last. `MinBy` and `MaxBy` take the first.
* `GroupBy` gives groups in the order their first rows come. Each group's rows stay in order.
* `Join` gives each row of the first source with its matches, in the second source's order.
* `SelectMany` gives each row's items in the order of the rows.
* `Distinct`, `Union`, `Except` and `Intersect` give each value once, in the first source's order. `Union` then adds the second's.
* `Zip` stops at the end of the shorter source.
* The last part from `Chunk` is the shorter one.
* `Sum` and `Average` of floats add up in a double, and give exactly .NET's result.

`FindAll<T>()` gives its results in the match's own order, the same on every machine. Unity's `FindObjectsByType` promises no order.

## If you get an error

Some chains can't run in the match. The error names the line and says what to write. Find yours here:

### Sorting

| You write | Why it's an error | Write instead |
|---|---|---|
| `units.OrderBy(u => u.hp).Reverse()` | It turns a sorted order round | Sort the other way: `OrderByDescending` |
| `units.OrderBy(u => u.team).MinBy(u => u.hp)` | It asks for two orders at once | One sort, with `MinBy`'s key first: `.OrderBy(u => u.hp).ThenBy(u => u.team).First()` |
| `OrderBy(...)` before `Sum`, `Count`, `ToHashSet`, `ToDictionary` | They don't need the order | Remove the sort |
| `OrderBy(u => u.alive)`, or another key that is a bool or a struct | Only numbers, enums, chars and text have an order | `OrderBy(u => u.alive ? 1 : 0)`, or order by one of its numbers |
| `OrderBy(u => u, new ByHealth())`, `OrderBy(u => u.hp, Comparer<int>.Create(...))` | `OrderBy` uses the key's own order | Sort a copy: `var sorted = units.ToList(); sorted.Sort(new ByHealth());` (or `sorted.Sort((a, b) => ...)`) |
| `OrderBy(u => Random.Range(0f, 1f))` | The key is worked out at each comparison, so it would roll again each time | Shuffle in a loop: `var shuffled = units.ToList(); for (int i = shuffled.Count - 1; i > 0; i--) { int j = Random.Range(0, i + 1); (shuffled[i], shuffled[j]) = (shuffled[j], shuffled[i]); }` |
| A query that sorts after its second `from` | Only a list can hold that sorted order | `var found = (from ... select ...).ToList();` and sort that list, or read the query's `.First()` |
| `FindAll<T>().OrderBy(...)` before `Take`, `Skip`, `ElementAt`, `Aggregate` | Only a list can hold that sorted order | `.OrderBy(...).ToList()`, and read it by position |

### Comparers

| You write | Why it's an error | Write instead |
|---|---|---|
| `Comparison<Unit> by = ...; units.Sort(by);`, a comparer kept in a field or a local, or .NET's own (`Comparer<Unit>.Default` of a struct) | The order must be in the `Sort` call | `units.Sort((a, b) => ...)`, or `new ByHealth()` in the call |
| `units.Sort(Weigh)`, where `Weigh` isn't a `static` method | The sort passes only the two elements | Make it `static`, or `units.Sort((a, b) => Weigh(a, b))` |
| `units.Sort(new ByHealth())`, where `ByHealth` has a field, takes arguments, comes from another class, or its `Compare` calls its own methods | `Compare` is copied into the sort, with no object | Put the order in the call: `(a, b) => ...` |
| `units.Sort(new ByHealth())`, where a local in `Compare` has the same name as one in the calling method | `Compare` is copied into the sort, so both names would be visible | Rename the local in `Compare` |
| `units.Sort(0, 5, ...)`, `Array.Sort(a, 0, 5)`, `Array.Sort(keys, items)` | A sort takes one whole list | Sort the whole list, or copy the part into its own list. For keys and items, sort a list of pairs by the key. |
| `Array.Sort(lanes)` of a `[Length(n)]` array | The array has a fixed length | Remove `[Length]`. It is then a list, set in the Inspector as before. |
| `Distinct(comparer)`, `ToHashSet(comparer)`, or a comparer in `GroupBy`, `Join`, `Except` or `SequenceEqual` | A comparer is .NET's own object | Remove it: values are compared as they are. For text, `StringComparer.Ordinal` and `StringComparer.OrdinalIgnoreCase` work. |
| `string.Compare(a, b, ignore)` | Whether to ignore case must be a constant | `ignore ? string.Compare(a, b, true) : string.Compare(a, b)` |
| `string.Compare(a, b, culture, options)` | A culture is .NET's own object | Remove the culture |
| `string.Compare(a, i, b, j, n)` | The pieces must be written out | `a.Substring(i, n).CompareTo(b.Substring(j, n))` |

### Lambdas and queries

| You write | Why it's an error | Write instead |
|---|---|---|
| A lambda that changes something | The chain runs as one loop before its line | Write the loop |
| A lambda with a block, `{ ... }` | The same | Use an expression |
| A method passed by its name | The same | `x => Method(x)` |
| `var near = from u in units where ... select u;` | A query runs again each time it is read | Finish it at once (`(from ...).ToList()`, `.Count()`), or loop over it |
| A query clause with a chain inside it, or one that changes something | The query runs as one loop before its line | Write the loops, or put the inner chain in a method |

### Groups

| You write | Why it's an error | Write instead |
|---|---|---|
| `items.GroupBy(...).ToList()`, `.First()` of the groups, `.Distinct()` of them | A group exists only inside the loop, so you can't keep it | Read what you need in a `Select` (`.Select(g => (g.Key, g.Count()))`), or `.First().Key` |
| `GroupBy(x => x.team, (team, rows) => ...)` | The result of each group goes in a `Select` | `.GroupBy(x => x.team).Select(g => (g.Key, g.Count()))` |
| `.GroupBy(...).OrderBy(g => g.Sum(...))` that you keep or loop over | It would loop over a group at each comparison | `.Select(g => (g.Key, total: g.Sum(...)))`, then `.OrderBy(t => t.total)` |

### Combining sources

| You write | Why it's an error | Write instead |
|---|---|---|
| `a.Where(...).Concat(b)`, `a.Concat(b.Where(...))` | `Concat` must come first, over two plain sources | Put that part in a local list, and concat the local |
| `a.Zip(b, c)` | `Zip` takes two sources | `a.Zip(b, (x, y) => (x, y)).Zip(c, (xy, z) => ...)` |
| `a.Zip(set)`, `a.Except(b.Where(...))` | `Zip` reads the other source by position, and the set steps read it before the loop | Put it in a local list or set first, and use the local |
| `a.Append(1).Prepend(0)`: two of `Append`, `Prepend`, `DefaultIfEmpty` and `Chunk`, or one of them with `SelectMany`, `Join`, `Concat` or `Union` | Each runs the rest of the chain once more | End the first part with `.ToList()`, and write the rest on that list |
| `FindAll<T>().GroupBy(...)`, or `Zip` or `Except` of what `FindAll` finds | Its results are read through their objects, not kept as values | `.Select(e => e.team)` first, or a `foreach` |
| `SelectMany(f, (t, x) => ...)` of what `FindAll` finds | The same | `SelectMany` with one lambda, or a `foreach` |

### Types and other calls

| You write | Why it's an error | Write instead |
|---|---|---|
| `reaches.Distinct()`, or a `ToHashSet()` or `ToDictionary(...)` keyed by a float, a bool or a struct | Sets and dictionaries take whole numbers, chars, enums, text, entities, `PlayerID`s and whole-number vectors as keys | `.Select(x => (int)(x * 100))`, or use a field as the key |
| `set.Reverse()`, `FindAll<T>().Reverse()` | They have no order to turn round | `.ToList()`, and loop from its end |
| `scores.Cast<long>()`, `OfType<T>()` of another type | A list holds one type | `.Select(x => (long)x)` |
| `objects.OfType<Enemy>()`, `Cast<Enemy>()` of GameObjects or Transforms | An object is never a component, so .NET gives none (`Cast` throws) | `objects.Select(o => o.GetComponent<Enemy>()).Where(e => e != null)` |
| `ToLookup(...)` | It isn't supported | `foreach (var g in items.GroupBy(...))`, or a `Dictionary<key, List<T>>` filled in a loop |
| `GroupJoin(...)` | It isn't supported | Write the two loops |
| `TakeLast(n)`, `SkipLast(n)` | They aren't supported | `.ToList()`, and a `for` by position |
| `Enumerable.Repeat(...)`, `Enumerable.Empty<T>()` | Each is a whole list made at once | Make the list with `new List<T>()` and a `for` that adds, or loop where you would read it |

## Next

* [Lists, maps and sets](../simulated-code/collections.md): the collections LINQ works on.
* [Random numbers](../simulated-code/random.md): roll the same numbers on every machine, also for a shuffle.
