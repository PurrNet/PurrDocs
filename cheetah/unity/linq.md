---
description: Use LINQ in simulated code, where each chain becomes one loop, and see where it behaves differently from .NET.
---

# LINQ

Your simulated code can use LINQ on its collections the way you write it in any C# script: `Where`, `Select`, `OrderBy`, `First`, `Count`, `Sum` and the rest.

Under the hood, each chain becomes one loop: the loop you would have written by hand. No list is made unless your code asks for one. For example, `enemies.OrderBy(e => e.distance).First()` doesn't sort anything. It is a single loop that searches for the nearest enemy.

This page covers what you can use, how each call turns into a loop, where the results differ from .NET, and what is refused. The collections themselves are covered in [Lists, maps and sets](../simulated-code/collections.md).

## A squad's tally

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

The last line sorts text ordinally, which is why `"Banana"` comes before `"apple"`. See [Text in order](#text-in-order).

## What you can use

| | |
|---|---|
| Sources | `List<T>`, arrays, `HashSet<T>`, `Dictionary<K, V>` (its entries, `Keys`, `Values`), `Queue<T>` (first to last), `Stack<T>` (top to bottom), text (its chars), `Enumerable.Range(start, count)`, what `FindAll<T>()` finds, and a `Query<Row>` |
| Steps | `Where`, `Select`, `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending`, `Take`, `Skip`, `TakeWhile`, `SkipWhile`, `Distinct`, `Reverse`, `Concat`, `AsEnumerable`, `SelectMany`, `Zip`, `Chunk`, `Append`, `Prepend`, `DefaultIfEmpty`, `Union`, `Except`, `Intersect`, `Cast`, `OfType`, `GroupBy`, `Join` |
| Ends | `Count`, `LongCount`, `Any`, `All`, `Contains`, `Sum`, `Average`, `Min`, `Max`, `MinBy`, `MaxBy`, `First`, `FirstOrDefault`, `Last`, `LastOrDefault`, `Single`, `SingleOrDefault`, `ElementAt`, `ElementAtOrDefault`, `Aggregate`, `SequenceEqual`, `ToList`, `ToArray`, `ToDictionary`, `ToHashSet` |
| Queries | `from x in source`, `where`, `orderby` (with more keys, `descending`), `select`, `let`, `select ... into`, a second `from`, `join ... on ... equals`, `group ... by` (and `into`), `from T x in` of the type the source holds |
| Groups | `g.Key`, and over a group's rows `Count`, `Sum`, `Min`, `Max`, `Average`, `Any`, `All`, `Where`, `Select`, `OrderBy`, `First`, `Last` and a `foreach`; over the groups `Where`, `Select`, `OrderBy(g => g.Key)`, `ToDictionary`, `Count`, `First().Key`, `MaxBy(...).Key` and a `foreach` |

A `foreach` over a chain is that chain's loop, with your body inside it, and `list.AddRange(chain)` adds what the loop finds. A list's own `Find`, `FindLast`, `FindAll`, `FindIndex`, `Exists` and `TrueForAll` are the same kind of loop.

## What each one becomes

Knowing the loop behind a call tells you what it costs:

| You write | It becomes |
|---|---|
| `enemies.Count(e => e.hp > 0)` | One loop that counts |
| `scores.Where(s => s > 2).Sum()` | One loop that adds |
| `units.OrderBy(u => u.distance).First()` | One loop that keeps the nearest so far: no list, no sort |
| `units.OrderBy(u => u.team).ThenBy(u => u.hp).First()` | The same, with ties broken by the second key |
| `items.OrderBy(i => i.name).First()`, `names.Min()` | The same by text, in text's order (see [Text in order](#text-in-order)) |
| `units.OrderBy(u => u.distance).First(u => u.ready)` | The nearest of the ready ones, in the same loop |
| `units.MinBy(u => u.distance)`, `MaxBy(...)` | The same loop: the nearest (or farthest), and the first of them when two are equally near |
| `from u in units where u.hp > 0 orderby u.distance select u.name` | The calls it stands for, `units.Where(...).OrderBy(...).Select(...)`, and the same loop. A `let` is a local in the loop. |
| `scores.Take(3)`, `Skip(2)`, `TakeWhile(...)`, `SkipWhile(...)` | A count or a test in the loop, which ends it or skips to the next |
| `scores.Distinct()` | A set of what the loop has already met |
| `list.AsEnumerable().Reverse()`, `queue.Reverse()` | The loop running from the end |
| `a.Concat(b).Count(...)` | The loop over `a`, then the same loop over `b` |
| `Enumerable.Range(0, n)` | A `for` loop |
| `scores.Average()` | One loop that adds and counts |
| `scores.Aggregate(0, (total, s) => total + s)` | One loop that keeps the total |
| `ToList()`, `ToArray()`, a sorted chain you keep or loop over | One list made, with a hint on the line that says what it costs |
| `units.OrderBy(u => u.hp).Take(3)`, `.OrderBy(...).Where(...).Select(...).ToList()`, `.OrderBy(...).ElementAt(2)` | The sorted list, then a loop over it with the steps that come after the sort (with a hint on the line) |
| `ToDictionary(...)`, `ToHashSet()` | One dictionary (or set) made, filled in the chain's loop |
| `bins.SelectMany(b => b.items)`, `from b in bins from i in b.items` | The loop over `bins`, with a loop over each one's items inside it. A `foreach` over it whose body breaks goes through a list, with a hint. |
| `a.Zip(b, (x, y) => x + y)`, `a.Zip(b)` | The loop over `a`, reading `b` by position. It ends where the shorter one does. |
| `items.Chunk(3)` | A list of three, filled in the loop and handed on when it's full. The last, shorter one comes after the loop. |
| `ids.Append(9)`, `Prepend(0)`, `DefaultIfEmpty(-1)` | The loop, with the steps after it run once more for that one value: after the loop (before it, for `Prepend`; only when nothing came, for `DefaultIfEmpty`) |
| `a.Union(b)`, `a.Except(b)`, `a.Intersect(b)` | `Union` is `Concat`'s two loops with a set of what has been met. `Except` and `Intersect` make a set of `b` before the loop, and pass each of `a` once where it isn't in it (or where it is). |
| `units.OfType<Unit>()`, `Cast<Unit>()` of a `List<Unit>` | The list as it is. `OfType` skips a missing one, as .NET's does. |
| `a.SequenceEqual(b)` | One loop that compares by position, plus the counts |
| `items.GroupBy(i => i.kind)` | The loop puts each row in its key's list, with keys in the order they first come. Then a loop over the groups, where `g.Key`, `g.Count()` and `g.Sum(...)` read that group's list, and a chain over `g` is a loop over it. |
| `orders.Join(units, o => o.unit, u => u.id, (o, u) => ...)` | A dictionary of `units`' rows by key, made before the loop over `orders`; then, for each order, a loop over the units with its key |

`objects.OfType<GameObject>()` is also the list as it is.

## Where it differs from .NET

Nothing a simulated game does can stop a tick with an exception. Where .NET throws, the simulation carries on by one rule, and gives a sensible default:

| You write | .NET | The simulation |
|---|---|---|
| `First()`, `Last()`, `Single()`, `ElementAt(i)`, `Aggregate(f)`, `MinBy(f)`, `MaxBy(f)` of nothing | Throws `InvalidOperationException` (`MinBy` and `MaxBy` of a class give `null`) | The type's zero, as the `...OrDefault` forms give |
| `Min()`, `Max()`, `Average()` of nothing | Throws | The type's greatest value, its least value, and 0 |
| `Min()`, `Max()` of no text | `null` | `""` |
| `OrderBy(i => i.name)`, `names.Sort()`, `a.CompareTo(b)`, `string.Compare(a, b)` | The order of the language the machine is set to | Ordinal, the same on every machine (see [Text in order](#text-in-order)) |
| `Single(...)` where more than one matches | Throws | The first that matches |
| `ToDictionary(...)` where two have the same key | Throws `ArgumentException` | The later one's value |
| `Sum()` of ints past the int range | Throws `OverflowException` | Wraps, as int arithmetic does |
| A sort key that is NaN | Sorted first | Not chosen, unless it's the first row's, which is kept: no comparison with a NaN holds |

### Order of results

A float `Sum` and `Average` are added up in a double, as .NET does, and come out the same to the bit.

`OrderBy` is stable, as .NET's is. Of equal keys, `First` takes the one that came first and `Last` the one that came last. `MinBy` and `MaxBy` take the one that came first.

Steps with more than one source keep .NET's order too:

- `GroupBy` gives its groups in the order their first rows come, each with its rows in the order they came.
- `Join` gives each row of the first source with its matches in the second's order.
- `SelectMany` gives each row's items after the row.
- `Union`, `Except`, `Intersect` and `Distinct` give each value once, the first occurrence, in the first source's order (then the second's, for `Union`).
- `Zip` stops at the shorter source.
- `Chunk`'s last part is the shorter one.

What `FindAll<T>()` finds comes in the simulation's order, the same on every machine. Unity's `FindObjectsByType` promises no order either.

## Text in order

`OrderBy` and `ThenBy` by a name, `Min` and `Max` of text, `names.Sort()`, `a.CompareTo(b)`, `string.Compare` and `string.CompareOrdinal` all put text in one order, the same on every machine. That order is **ordinal**: character by character, by each character's number in Unicode, with a word that starts another coming before it (`"app"` before `"apple"`).

This matters because .NET's `CompareTo`, `string.Compare`, `List.Sort` and `OrderBy` of text follow the language the machine is set to, so two players could sort the same names two different ways. The simulation can't allow that.

The two orders agree on words made only of small letters. They differ where capitals, accents or symbols appear: here every capital comes before every small letter, so `"Banana"` comes before `"apple"`, and `"é"` comes after `"z"`. The order is .NET's `StringComparer.Ordinal`, except for one thing: characters past U+FFFF (emoji) come after U+E000 to U+FFFF here, and before them in .NET.

To ignore case, say so as you would in .NET: `string.Compare(a, b, StringComparison.OrdinalIgnoreCase)`, `string.Compare(a, b, true)`, or `OrderBy(n => n, StringComparer.OrdinalIgnoreCase)`. The texts are compared in capitals, as .NET's `OrdinalIgnoreCase` does, for ASCII letters only.

A sort that names a culture (`StringComparison.CurrentCulture`, `StringComparer.InvariantCulture`) gets the same ordinal order, and a hint on its line says so. Write `Ordinal` (or `OrdinalIgnoreCase`) instead, which says what it does.

## A sort in an order of your own

A list or an array sorts in the order you give it, in each of the ways C# lets you give one:

| You write | The simulation |
|---|---|
| `units.Sort((a, b) => a.hp.CompareTo(b.hp))`, `units.Sort(delegate (Unit a, Unit b) { ... })` | The comparison, written into the sort |
| `units.Sort(ByHealth)`, a static method of yours by its name | The sort calls it |
| `units.Sort(new ByHealth())`, a class of yours that is an `IComparer<Unit>` and keeps nothing | Its `Compare`, written into the sort |
| `units.Sort(Comparer<Unit>.Create((a, b) => ...))` | The comparison it is made of |
| `scores.Sort(Comparer<int>.Default)`, `names.Sort(StringComparer.Ordinal)`, `StringComparer.OrdinalIgnoreCase` | The natural order of numbers, enums and text (text ordinally, see above) |
| `Array.Sort(scores)`, `Array.Sort(units, ...)` with any of the above | The same: an array is a list in the simulation |
| `units.OrderBy(u => u.hp, Comparer<int>.Default)`, `MaxBy(..., Comparer<int>.Default)` | The key's own order, as with no comparer |

{% hint style="info" %}
**Equal elements stay in the order they came.** The simulation's sort is stable: of two elements that compare equal, the first stays first, as `OrderBy` keeps them in .NET. .NET's `List.Sort` and `Array.Sort` promise no order for equal elements. Past 16 elements they can move them around (an introsort), so the same list can come out of .NET in a different order than out of the simulation, which gives the same order on every machine. If your comparison leaves ties and their order matters, break the tie (`a.hp != b.hp ? a.hp.CompareTo(b.hp) : a.id.CompareTo(b.id)`), and the two agree.
{% endhint %}

## What is refused, and what to write

| You write | Why | Write instead |
|---|---|---|
| `units.OrderBy(u => u.hp).Reverse()` | The sorted order turned round | Sort the other way: `OrderByDescending` |
| `units.OrderBy(u => u.team).MinBy(u => u.hp)` | The first of the least in the sort's order | One sort read for its first, with `MinBy`'s key first: `.OrderBy(u => u.hp).ThenBy(u => u.team).First()` |
| `OrderBy(...)` before `Sum`, `Count`, `ToHashSet`, `ToDictionary` | They don't need the order | Take the sort off |
| `FindAll<T>().OrderBy(...)` before `Take`, `Skip`, `ElementAt`, `Aggregate` | The sorted order of what `FindAll` finds only exists in a list | `.OrderBy(...).ToList()`, and read it by position |
| `reaches.Distinct()`, a `ToHashSet()` or `ToDictionary(...)` keyed by a float, a bool or a struct | Sets and dictionaries are keyed by whole numbers, chars, enums, text, entities, `PlayerID`s and whole-number vectors | `.Select(x => (int)(x * 100))`, or key by a field |
| `set.Reverse()`, `FindAll<T>().Reverse()` | They come in no order to turn round | `.ToList()`, and loop from its end |
| `a.Where(...).Concat(b)`, `a.Concat(b.Where(...))` | `Concat` has to be written first, over two plain sources | Make that part a list in a local, and concat the local |
| A lambda that changes something, a block `{ ... }` lambda, a method passed by its name | The chain is one loop written before its line | Write the loop; use an expression; `x => Method(x)` |
| A comparer (`Distinct(comparer)`, `ToHashSet(comparer)`, `GroupBy`, `Join`, `Except`, `SequenceEqual`) | A comparer is .NET's own object | Take it off: values are compared as they are. For text, `StringComparer.Ordinal` and `StringComparer.OrdinalIgnoreCase` are accepted. |
| `OrderBy(u => u, new ByHealth())`, `OrderBy(u => u.hp, Comparer<int>.Create(...))` | A sort step orders its keys by their own order | Sort a copy in that order: `var sorted = units.ToList(); sorted.Sort(new ByHealth());` (or `sorted.Sort((a, b) => ...)`) |
| `OrderBy(u => Random.Range(0f, 1f))` | A shuffle. The simulation's sort works a key out at each comparison, so it would roll again each time. | Shuffle in a loop: `var shuffled = units.ToList(); for (int i = shuffled.Count - 1; i > 0; i--) { int j = Random.Range(0, i + 1); (shuffled[i], shuffled[j]) = (shuffled[j], shuffled[i]); }` |
| `Comparison<Unit> by = ...; units.Sort(by);`, a comparer kept in a field or a local, .NET's own (`Comparer<Unit>.Default` of a struct) | The order is written into the sort where the sort is | The comparison in the call, `units.Sort((a, b) => ...)`, or `new ByHealth()` there |
| `units.Sort(Weigh)`, where `Weigh` isn't a `static` method | The sort is handed an order of two elements alone | Make it `static`, or `units.Sort((a, b) => Weigh(a, b))` |
| `units.Sort(new ByHealth())`, where `ByHealth` keeps a field, is made from arguments, comes from another class, or its `Compare` calls its own methods | Its `Compare` is written into the sort with no object | The order in the call, `(a, b) => ...`, with what `Compare` works out |
| `units.Sort(new ByHealth())`, where a local in `Compare` has the same name as one in the calling method | Its `Compare` is written into the sort, where both names would be visible | Rename the local in `Compare` |
| `units.Sort(0, 5, ...)`, `Array.Sort(a, 0, 5)`, `Array.Sort(keys, items)` | The simulation sorts a whole list, one list at a time | Sort the whole list, or copy the part into a list of its own; for keys and items, a list of pairs sorted by the key |
| `OrderBy(u => u.alive)`, a key that is a bool or a struct | The simulation orders numbers, enums, chars and text | `OrderBy(u => u.alive ? 1 : 0)`, or order by one of its numbers |
| `string.Compare(a, b, ignore)`, `string.Compare(a, b, culture, options)`, `string.Compare(a, i, b, j, n)` | How to compare must be a constant; a culture is .NET's own; pieces must be written out | `ignore ? string.Compare(a, b, true) : string.Compare(a, b)`; take the culture off; `a.Substring(i, n).CompareTo(b.Substring(j, n))` |
| A query that sorts after its second `from` | The sorted order of what a query gives only exists in a list | `var found = (from ... select ...).ToList();` and sort that list, or read the query's `.First()` |
| `var near = from u in units where ... select u;` | A query is worked out where it's read, each time | Take it at once (`(from ...).ToList()`, `.Count()`), or loop over it |
| A query clause with a chain inside it, or one that changes something | The query is one loop written before its line | Write the loops, or put the inner chain in a method |
| `items.GroupBy(...).ToList()`, `.First()` of the groups, `.Distinct()` of them | A group is its key and its list of rows within the loop over the groups, not a value you can keep | Read what you need of each in a `Select` (`.Select(g => (g.Key, g.Count()))`), or `.First().Key` |
| `GroupBy(x => x.team, (team, rows) => ...)` | What each group gives is a `Select` after it | `.GroupBy(x => x.team).Select(g => (g.Key, g.Count()))` |
| `.GroupBy(...).OrderBy(g => g.Sum(...))` kept or looped over | The loop over a group would run at each comparison | `.Select(g => (g.Key, total: g.Sum(...)))`, then `.OrderBy(t => t.total)` |
| `FindAll<T>().GroupBy(...)`, `Zip` or `Except` of what `FindAll` finds, `SelectMany(f, (t, x) => ...)` of it | Its rows are read through their entities, not kept as values | `.Select(e => e.team)` first; `SelectMany` with one lambda; or a `foreach` |
| `a.Zip(b, c)` | Three sources are two `Zip`s | `a.Zip(b, (x, y) => (x, y)).Zip(c, (xy, z) => ...)` |
| `a.Zip(set)`, `a.Except(b.Where(...))` | `Zip` reads the other source by position, and the set steps take the other source before the loop | Make it a list or a set in a local first, and use the local |
| `a.Append(1).Prepend(0)`, two of `Append`, `Prepend`, `DefaultIfEmpty` and `Chunk`, or one of them with `SelectMany`, `Join`, `Concat` or `Union` | Each runs the rest of the chain once more | Make the part up to one of them a list (`.ToList()`), and write the rest on it |
| `scores.Cast<long>()`, `OfType<T>()` of another type | A list holds one type | `.Select(x => (long)x)` |
| `ToLookup(...)`, `GroupJoin(...)`, `TakeLast(n)`, `SkipLast(n)` | No loop is written for them | `foreach (var g in items.GroupBy(...))`, or a `Dictionary<key, List<T>>` filled in a loop; the two loops; `.ToList()` and a `for` by position |
| `Enumerable.Repeat(...)`, `Enumerable.Empty<T>()` | Each is a whole list made at once, where a chain is a loop | Make the list (`new List<T>()`, with a `for` that adds), or loop where it would be gone through |
| `Array.Sort(lanes)` of a `[Length(n)]` array | It is kept at its length | Take `[Length]` off: it is then a list, set in the Inspector as before |
| `objects.OfType<Enemy>()`, `Cast<Enemy>()` of GameObjects or Transforms | An object is never a component, so .NET gives none (`Cast` throws) | `objects.Select(o => o.GetComponent<Enemy>()).Where(e => e != null)` |

Every message names the line and says what to write.

## Next

- [Lists, maps and sets](../simulated-code/collections.md): the collections LINQ runs over.
- [Random numbers](../simulated-code/random.md): rolling the same numbers on every machine, including for a shuffle.
