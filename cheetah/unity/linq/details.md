---
description: Look up which LINQ methods work in simulated code, what each one costs, and what to write instead when you get an error.
---

# What works in LINQ

Look up a method, its cost, or an error you got. [LINQ](../linq.md) has the first examples.

## Methods

| To | Use |
|---|---|
| Pick | `Where`, `Take`, `Skip`, `TakeWhile`, `SkipWhile`, `Distinct`, `OfType` |
| Change each one | `Select`, `SelectMany`, `Cast`, `AsEnumerable` |
| Sort | `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending`, `Reverse` |
| Combine | `Concat`, `Append`, `Prepend`, `DefaultIfEmpty`, `Zip`, `Union`, `Except`, `Intersect`, `Join` |
| Group | `GroupBy`, `Chunk` |
| Count and test | `Count`, `LongCount`, `Any`, `All`, `Contains`, `SequenceEqual` |
| Work out a value | `Sum`, `Average`, `Min`, `Max`, `MinBy`, `MaxBy`, `Aggregate` |
| Get one | `First`, `Last`, `Single`, `ElementAt`, and each with `OrDefault` |
| Keep | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet` |

* They work on a `List<T>`, an array, a `HashSet<T>`, a `Dictionary<K, V>`, a `Queue<T>`, a `Stack<T>`, text, `Enumerable.Range` and what `FindAll<T>()` finds.
* You can pass a method by its name: `text.Count(char.IsDigit)`.
* Query syntax (`from u in units where ... select ...`) works too, with `orderby`, `let`, `join`, `group by` and `into`.
* On a group, use `g.Key`, `Count`, `Sum`, `Min`, `Max`, `Average`, `Any`, `All`, `Where`, `Select`, `OrderBy`, `First`, `Last` or `foreach`.

## What each one costs

| Cost | Calls |
|---|---|
| One loop | `Count`, `Sum`, `Average`, `Aggregate`, `MinBy`, `Where`, `Take`, `Skip`, `Zip`, `SequenceEqual`, `OrderBy(...).First()`, `OrderBy(...).ThenBy(...).First()` |
| A loop for each source | `Concat`, `SelectMany`. `Append`, `Prepend` and `DefaultIfEmpty` add one more step |
| One new list | `ToList`, `ToArray`, a sorted chain you keep or loop over, `OrderBy(...).Take(3)`, `Chunk` |
| One new set or dictionary | `ToHashSet`, `ToDictionary`, `Distinct`, `Union`, `Except`, `Intersect`, `Join` |
| A list for each group | `GroupBy`. If you only read `Key`, `Count`, `Sum`, `Min` and `Max`, it keeps the numbers and no lists |

A hint shows you where a sort or a `ToList` makes a list.

## What is different

| You write | .NET | The match |
|---|---|---|
| `First()`, `Last()`, `Single()`, `ElementAt(i)`, `MinBy(f)` of nothing | Throws | Gives zero or `null` |
| `Min()`, `Max()` of no numbers | Throws | `Min` gives the type's greatest value, `Max` its least |
| `Min()`, `Max()` of no text | `null` | `""` |
| `Average()` of nothing | Throws | 0 |
| `Single(...)` where several match | Throws | The first one |
| `ToDictionary(...)` where two have the same key | Throws | The last one's value |
| `Sum()` past the largest `int` | Throws | Wraps around |
| Sorting text | The machine's language | [The same everywhere](../linq.md#sort-text) |

The order of the results is the same as in .NET. `FindAll<T>()` gives the same order on every machine, while Unity's `FindObjectsByType` promises none.

## Shuffle a list

```csharp
for (int i = cards.Count - 1; i > 0; i--)
{
    int j = Random.Range(0, i + 1);
    (cards[i], cards[j]) = (cards[j], cards[i]);
}
```

## If you get an error

### Sorting

| You wrote | Write instead |
|---|---|
| `units.OrderBy(u => u.hp).Reverse()` | `units.OrderByDescending(u => u.hp)` |
| `units.OrderBy(u => u.team).MinBy(u => u.hp)` | `units.OrderBy(u => u.hp).ThenBy(u => u.team).First()` |
| `OrderBy(...)` before `Sum`, `Count`, `ToHashSet` or `ToDictionary` | The same without `OrderBy` |
| `OrderBy(u => u.alive)`, or a struct as the key | `OrderBy(u => u.alive ? 1 : 0)`, or one of its numbers |
| `OrderBy(u => u, new ByHealth())` | `var sorted = units.ToList(); sorted.Sort(new ByHealth());` |
| `FindAll<T>().OrderBy(...).Take(3)` | `FindAll<T>().OrderBy(...).ToList()`, and read the first three |
| `scores.OrderByDescending(e => e.Value).First()` of a dictionary | `scores.Keys.OrderByDescending(id => scores[id]).First()` |
| A query that sorts after its second `from` | `(from ... select ...).ToList()`, and sort that list |

### Comparers

| You wrote | Write instead |
|---|---|
| `units.Sort(by)`, with the comparison in a variable or a field | The comparison in the call: `units.Sort((a, b) => ...)` |
| `units.Sort(Weigh)`, where `Weigh` isn't `static` | `units.Sort((a, b) => Weigh(a, b))` |
| `units.Sort(new ByHealth())`, where `ByHealth` has a field, a constructor with parameters, or methods that `Compare` calls | `units.Sort((a, b) => ...)` |
| `units.Sort(new ByHealth())`, where `Compare` has a local with the same name as one of yours | Another name for that local |
| `units.Sort(0, 5, ...)`, `Array.Sort(keys, items)` | Sort the whole list, or a copy of the part |
| `Distinct(comparer)`, `ToHashSet(comparer)` | The same without the comparer. For text, `StringComparer.Ordinal` and `OrdinalIgnoreCase` work |
| `string.Compare(a, b, ignore)` with a variable | `ignore ? string.Compare(a, b, true) : string.Compare(a, b)` |
| `string.Compare(a, b, culture, options)` | The same without the culture |
| `Array.Sort(lanes)` of a `[Length(n)]` array | The field without `[Length]` |

### Lambdas and queries

| You wrote | Write instead |
|---|---|
| A lambda that changes something, or has a block `{ ... }` | A loop, or one expression |
| A function kept in a field | The method by its name |
| `var near = from u in units where ... select u;` | `(from ... select u).ToList()`, or a `foreach` over the query |
| A query with another chain inside it | The inner chain in a method |

### Groups

| You wrote | Write instead |
|---|---|
| `items.GroupBy(...).ToList()` | `items.GroupBy(...).Select(g => (g.Key, g.Count())).ToList()` |
| `items.GroupBy(...).First()` | `items.GroupBy(...).First().Key` |
| `GroupBy(x => x.team, (team, rows) => ...)` | `GroupBy(x => x.team).Select(g => ...)` |
| `GroupBy(...).OrderBy(g => g.Sum(...))` | `GroupBy(...).Select(g => (g.Key, total: g.Sum(...))).OrderBy(t => t.total)` |

### Several sources

| You wrote | Write instead |
|---|---|
| `a.Where(...).Concat(b)`, `a.Concat(b.Where(...))` | A list for that part: `a.Where(...).ToList().Concat(b)`, `a.Concat(b.Where(...).ToList())` |
| `a.Zip(b, c)` | `a.Zip(b, (x, y) => (x, y)).Zip(c, (xy, z) => ...)` |
| `a.Zip(set)`, `a.Except(b.Where(...))` | The second one in a local list or set first |
| Two of `Append`, `Prepend`, `DefaultIfEmpty` and `Chunk` in one chain | `ToList()` between them |
| `GroupBy`, `Zip` or `Except` on what `FindAll<T>()` finds | `FindAll<T>().Select(e => e.team)` first, or a `foreach` |

### Types and other calls

| You wrote | Write instead |
|---|---|
| `Distinct()` or `ToHashSet()` of a `float`, a `bool` or a struct | `.Select(x => (int)(x * 100)).Distinct()` |
| `set.Reverse()`, `FindAll<T>().Reverse()` | `ToList()`, and a loop from its end |
| `scores.Cast<long>()` | `scores.Select(x => (long)x)` |
| `objects.OfType<Enemy>()` of GameObjects | `objects.Select(o => o.GetComponent<Enemy>()).Where(e => e != null)` |
| `ToLookup(...)` | `foreach (var g in items.GroupBy(...))` |
| `GroupJoin(...)` | Two loops |
| `TakeLast(n)`, `SkipLast(n)` | `ToList()`, and a `for` |
| `Enumerable.Repeat(...)`, `Enumerable.Empty<T>()` | `new List<T>()`, and a `for` that adds |

## Next

* [LINQ](../linq.md): the first examples, and how text sorts.
* [What works on lists, maps and sets](../../simulated-code/collections/details.md): the methods of the collections themselves.
