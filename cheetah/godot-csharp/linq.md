---
description: Search, count and sort lists with LINQ in simulated code in Godot C#, in the same order on every machine.
---

# LINQ

Use LINQ in simulated code as in any C# script. Most chains cost one loop, the same one you would write by hand.

## Search, count and add up

{% code title="Squad.cs" %}
```csharp
using System.Collections.Generic;
using System.Linq;

public struct Unit
{
    public int Team, Hp;
    public float Distance;
}

public partial class Squad : SimulatedIdentity
{
    public List<Unit> Units = new List<Unit>();
    public int Living, Health, NearestTeam;

    [Simulate]
    void Tally()
    {
        Living = Units.Count(u => u.Hp > 0);
        Health = Units.Where(u => u.Team == 1).Sum(u => u.Hp);

        var nearest = Units.OrderBy(u => u.Distance).FirstOrDefault();
        NearestTeam = nearest.Team;
    }
}
```
{% endcode %}

Finding the nearest with `OrderBy(...).FirstOrDefault()` is also one loop. It doesn't sort the list.

## Use the result

* **Loop over it** with `foreach`.
* **Keep it** with `ToList()`, `ToArray()`, `ToDictionary(...)` or `ToHashSet()`. This makes a new collection each time.
* **Add it to a list you have** with `list.AddRange(chain)`.

You can't keep a chain itself in a variable and read it later.

## Sort in your own order

Pass a comparison to `Sort`:

```csharp
Units.Sort((a, b) => a.Hp.CompareTo(b.Hp));
```

A static method (`Units.Sort(ByHealth)`) and your own `IComparer<Unit>` (`Units.Sort(new ByHealth())`) work too. Create the comparer in the call, and not in a field.

Items that compare as equal keep their order.

## Sort text

Text sorts the same on every machine, whatever its language. Capital letters come first, so "Banana" comes before "apple", and "é" comes after "z".

To ignore capitals, pass a comparer:

```csharp
var sorted = names.OrderBy(n => n, StringComparer.OrdinalIgnoreCase).ToList();
```

## Good to know

* **Nothing throws.** `First()` of an empty list gives zero or `null`, like `FirstOrDefault()`. See [all differences](linq/details.md#what-is-different).
* **A lambda is one expression.** For a block `{ ... }` or a lambda that changes something, write a loop.
* **For a dictionary, go through its keys:** `scores.Keys.OrderByDescending(id => scores[id]).First()` is the player with the highest score.
* **To shuffle, don't use `OrderBy` with a random number.** [Swap the items in a loop](linq/details.md#shuffle-a-list).

## Next

* [What works in LINQ](linq/details.md): every method, what each costs, and what to write when you get an error.
* [Lists, maps and sets](../simulated-code/collections.md): keep them in the match, and show them on a HUD.
