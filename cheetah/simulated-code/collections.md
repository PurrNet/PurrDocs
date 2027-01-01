---
description: Keep lists, maps and sets in the match, put your own items in them, and show them on a HUD.
---

# Lists, maps and sets

Keep lists, maps and sets in the fields of a simulated script, and use them as you always do. They hold the same values on every machine.

## Keep a scoreboard

This scoreboard keeps each player's points in a map, and the last five players who scored in a list:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;
using PurrNet;

public class Scoreboard : SimulatedIdentity
{
    public Dictionary<PlayerID, int> points = new Dictionary<PlayerID, int>();
    public List<PlayerID> recent = new List<PlayerID>();

    public void AddPoint(PlayerID player)
    {
        points[player] = points.GetValueOrDefault(player) + 1;
        recent.Add(player);
        if (recent.Count > 5) recent.RemoveAt(0);
    }

    public int Total()
    {
        int total = 0;
        foreach (var pair in points) total += pair.Value;
        return total;
    }
}
```

`HashSet<T>`, `Queue<T>`, `Stack<T>` and arrays work too, and so does [LINQ](../unity/linq.md).
{% endtab %}
{% tab title="Godot" %}
{% code title="scoreboard.gd" %}
```gdscript
class_name Scoreboard
extends SimulatedIdentity

var points: Dictionary[int, int] = {}
var recent: Array[int] = []


func add_point(player: int) -> void:
	points[player] = points.get(player, 0) + 1
	recent.append(player)
	if recent.size() > 5:
		recent.pop_front()


func total() -> int:
	var sum := 0
	for player in points:
		sum += points[player]
	return sum
```
{% endcode %}

Always write the type of what is inside: `Array[int]`, not `Array` (PGD0005). For a set, use a `Dictionary[int, bool]` and its keys.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Scoreboard.cs" %}
```csharp
using System.Collections.Generic;

public partial class Scoreboard : SimulatedIdentity
{
    public Dictionary<PlayerID, int> Points = new Dictionary<PlayerID, int>();
    public List<PlayerID> Recent = new List<PlayerID>();

    public void AddPoint(PlayerID player)
    {
        Points[player] = Points.GetValueOrDefault(player) + 1;
        Recent.Add(player);
        if (Recent.Count > 5) Recent.RemoveAt(0);
    }

    public int Total()
    {
        int total = 0;
        foreach (var pair in Points) total += pair.Value;
        return total;
    }
}
```
{% endcode %}

`HashSet<T>`, `Queue<T>`, `Stack<T>` and arrays work too, and so does [LINQ](../godot-csharp/linq.md).
{% endtab %}
{% tab title="Three.js" %}
{% code title="scoreboard.ts" %}
```ts
import { Simulated, type i32, type PlayerID } from "@purrnet/cheetah";

export class Scoreboard extends Simulated {
    points = new Map<PlayerID, i32>();
    recent: PlayerID[] = [];

    addPoint(player: PlayerID) {
        this.points.set(player, (this.points.get(player) ?? 0) + 1);
        this.recent.push(player);
        if (this.recent.length > 5) this.recent.shift();
    }

    total(): i32 {
        let sum: i32 = 0;
        for (const [, points] of this.points) sum += points;
        return sum;
    }
}
```
{% endcode %}

`Set<T>` works too. Always write the type of what is inside: `new Set<i32>()`, not `new Set()` (PTS0001).
{% endtab %}
{% tab title="Unreal" %}
{% code title="Scoreboard.h" %}
```cpp
UCLASS()
class AScoreboard : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TMap<FPlayerID, int32> Points;
	UPROPERTY() TArray<FPlayerID> Recent;

	void AddPoint(FPlayerID Player)
	{
		Points.FindOrAdd(Player)++;
		Recent.Add(Player);
		if (Recent.Num() > 5) Recent.RemoveAt(0);
	}

	int32 Total() const
	{
		int32 Sum = 0;
		for (const auto& Pair : Points) Sum += Pair.Value;
		return Sum;
	}
};
```
{% endcode %}

`TSet` works too, and so do the functions of `Algo::`. Make each one a `UPROPERTY`, or it isn't part of the match.

In a simulated Blueprint, use Unreal's own array, map and set nodes.
{% endtab %}
{% endtabs %}

## Keep your own items in a list

This backpack counts how many it has of each item:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System;
using System.Collections.Generic;

[Serializable]
public struct Slot
{
    public int item;
    public int count;
}

public class Backpack : SimulatedIdentity
{
    public List<Slot> slots = new List<Slot>();

    public void Add(int item)
    {
        int at = slots.FindIndex(s => s.item == item);
        if (at < 0)
        {
            slots.Add(new Slot { item = item, count = 1 });
            return;
        }
        var slot = slots[at];
        slot.count++;
        slots[at] = slot;
    }
}
```

A class works too, and you can change its fields right in the list: `slot.count++`. But a HUD can't read a list of classes. An object of a class can be in one list at a time, so remove it from the first one before you add it to another.
{% endtab %}
{% tab title="Godot" %}
{% code title="backpack.gd" %}
```gdscript
class_name Backpack
extends SimulatedIdentity

class Slot:
	var item := 0
	var count := 1

	func _init(id: int) -> void:
		item = id

var slots: Array[Slot] = []


func add(item: int) -> void:
	for slot in slots:
		if slot.item == item:
			slot.count += 1
			return
	slots.append(Slot.new(item))
```
{% endcode %}

An object can be in one array at a time. To move it, take it out of the first one: `chest.append(slots.pop_back())`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Backpack.cs" %}
```csharp
using System.Collections.Generic;

public struct Slot
{
    public int Item;
    public int Count;
}

public partial class Backpack : SimulatedIdentity
{
    public List<Slot> Slots = new List<Slot>();

    public void Add(int item)
    {
        int at = Slots.FindIndex(s => s.Item == item);
        if (at < 0)
        {
            Slots.Add(new Slot { Item = item, Count = 1 });
            return;
        }
        var slot = Slots[at];
        slot.Count++;
        Slots[at] = slot;
    }
}
```
{% endcode %}

A class works too, and you can change its fields right in the list: `slot.Count++`. Use a struct for what you show on screen. An object of a class can be in one list at a time, so remove it from the first one before you add it to another.
{% endtab %}
{% tab title="Three.js" %}
{% code title="backpack.ts" %}
```ts
import { Simulated, type i32 } from "@purrnet/cheetah";

export class Slot {
    item: i32 = 0;
    count: i32 = 1;
}

export class Backpack extends Simulated {
    slots: Slot[] = [];

    add(item: i32) {
        for (const slot of this.slots) {
            if (slot.item !== item) continue;
            slot.count += 1;
            return;
        }
        const slot = new Slot();
        slot.item = item;
        this.slots.push(slot);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Backpack.h" %}
```cpp
USTRUCT()
struct FSlot
{
	GENERATED_BODY()
	UPROPERTY() int32 Item = 0;
	UPROPERTY() int32 Count = 0;
};

UCLASS()
class ABackpack : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TArray<FSlot> Slots;

	void Add(int32 Item)
	{
		for (FSlot& Slot : Slots)
		{
			if (Slot.Item != Item) continue;
			Slot.Count++;
			return;
		}
		Slots.Add(FSlot{.Item = Item, .Count = 1});
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Show it on a HUD

{% tabs %}
{% tab title="Unity" %}
A HUD or a `[View]` method reads a `List`, a `Dictionary` or a `HashSet` like any other field:

```csharp
void Update() => label.text = $"{backpack.slots.Count} items";
```

It can't read an array, a `Queue`, a `Stack` or a list of classes (PCS0601). Use a `List` of structs for what you show, or keep the one number you need in a field.
{% endtab %}
{% tab title="Godot" %}
In `_process`, read the node's arrays and dictionaries like any other field: `text = str(backpack.slots.size())`.
{% endtab %}
{% tab title="Godot C#" %}
In a `[View]` method, read the node's collections like any other field: `Label.Text = $"{Slots.Count} items";`.
{% endtab %}
{% tab title="Three.js" %}
The page reads them like any other field: `label.textContent = String(backpack.slots.length)`. A list is a frozen array there.
{% endtab %}
{% tab title="Unreal" %}
In `Tick` or a widget, read the Actor's arrays, maps and sets like any other field.
{% endtab %}
{% endtabs %}

To change the match from your UI, send a [command](commands.md).

## Good to know

* **Maps and sets keep their order.** You always get the entries in the order you added them.
* **Nothing throws.** If you read past the end of a list, or a key that isn't there, you get zero or an empty value.
* **Don't keep moving things in a list.** Their positions would move in steps on screen, because what is in a list isn't smoothed. [Spawn an object](spawning.md) for each one instead.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* **Text sorts the same on every machine.** Capital letters come before small ones, so "Banana" comes before "apple".
{% endtab %}
{% tab title="Unreal" %}
* **Text sorts as in Unreal,** without looking at capitals. But a `TMap`'s `FString` keys `"Ann"` and `"ann"` are two keys.
{% endtab %}
{% endtabs %}

## Next

* [What works on lists, maps and sets](collections/details.md): every method, and what to write when you get an error.
* [Text and numbers](text.md): keep text in the match, and show numbers in it.
