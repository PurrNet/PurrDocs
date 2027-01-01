---
description: Network Visibility decides which objects each player receives in PurrNet Lion, so you don't send a player what they can't see.
---

# Network Visibility

By default, every player receives every object. In a large world that wastes bandwidth, and a modified game can show players it shouldn't. Network Visibility lets the server decide, for each player, which objects they receive.

A player who receives an object is one of its **observers**. Everyone else doesn't have the object at all.

## Two ways to control it

* [**Visibility rules**](visibility-rules.md) answer "can this player see this object?". Use the built-in [distance rule](distance-condition.md), or write your own.
* [**Whitelists and blacklists**](whitelist-and-blacklist.md) let your code decide: "show this to that player". They cost less, because nothing has to be checked for each player. Use them when your game already knows who should see what, such as teams or rooms.

You can use both. The lists win over the rules.

{% hint style="warning" %}
Lion doesn't check the rules all the time. It checks them when an object spawns and at a few other moments, and you ask for a new check when something changed. See [Evaluating visibility](using-the-visibility.md).
{% endhint %}

## What a player gains and loses

| | For that player | On the server |
| --- | --- | --- |
| **Starts seeing it** | The object spawns with its current state. | `OnObserverAdded(player)` |
| **Stops seeing it** | The object is destroyed, or [pooled](../../network-identity/pooling.md). | `OnObserverRemoved(player)` |

The server and the other observers keep the object. A player who isn't an observer gets no `ObserversRpc` from it and can't send it a `ServerRpc`. Sending them a `TargetRpc` logs an error.

## Read who can see an object

On the server:

```csharp
IReadOnlyList<PlayerID> players = identity.observers;
bool canSee = identity.IsObserver(player);
```

To react to a change, override these on your `NetworkBehaviour`:

```csharp
protected override void OnObserverAdded(PlayerID player)
{
    Debug.Log($"{player} can now see {name}");
}

protected override void OnObserverRemoved(PlayerID player)
{
    Debug.Log($"{player} can no longer see {name}");
}
```

From another script, use the `onObserverAdded` and `onObserverRemoved` events. While you play as the server, an object's inspector also lists its observers.

## How the server decides

The first line that applies wins:

1. The object's parent is hidden from the player: **hidden**.
2. The player is on its whitelist: **visible**.
3. The player is on its blacklist: **hidden**.
4. No rules are set, neither on it nor on the Network Manager: **visible**.
5. The player owns it: **visible**.
6. At least one rule says yes: **visible**. Otherwise: **hidden**.

## Good to know

* **Each network component has its own observers.** This only matters if you treat two components of one object differently. See [Observers of one component](component-observers.md).
* **A host always has every object.** If you hide one from the host's player, they are no longer an observer. The object still stays in their scene, because the server needs it.

## Next

* [Visibility rules](visibility-rules.md): set the default for your game, or for one prefab
* [Whitelist and blacklist](whitelist-and-blacklist.md): show or hide an object from code
* [Evaluating visibility](using-the-visibility.md): when Lion checks, and how to ask for it
