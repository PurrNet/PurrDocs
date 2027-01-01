---
description: Show or hide an object for chosen players from code in PurrNet Lion, for teams, rooms or trigger areas.
---

# Whitelist and blacklist

Every network component has two lists of players, and they win over the [visibility rules](visibility-rules.md):

* **Whitelist**: these players always see it.
* **Blacklist**: these players don't, unless they are on the whitelist too.

Use them when your game already knows who should see what: teams, rooms, or an ability that reveals an enemy for a few seconds. They cost less than rules, because nothing is checked for each player.

## Show or hide an object

Call these on the server, on a spawned object:

```csharp
identity.WhitelistPlayer(player);
identity.RemoveWhitelistPlayer(player);

identity.BlacklistPlayer(player);
identity.RemoveBlacklistPlayer(player);
```

On the next tick, the object spawns or disappears for that player. Each call returns `true` when the list changed. To read the lists, use `identity.whitelist` and `identity.blacklist`.

{% hint style="warning" %}
Each network component has its own lists. To show or hide a whole object, change them on all of its network components, children included, as the example below does. See [Observers of one component](component-observers.md).
{% endhint %}

If a player should never receive the object, not even for a moment, fill the list in `OnEarlySpawn`. It runs before the object is sent to anyone:

```csharp
protected override void OnEarlySpawn(bool asServer)
{
    if (asServer)
        BlacklistPlayer(somePlayer);
}
```

## Show an object only to some players

A whitelist doesn't hide the object from everyone else. Hide it with a rule first:

1. Create a rule set with the **No Visibility** rule. See [Visibility rules](visibility-rules.md).
2. Set it as **Visibility Override** on the first network component of the prefab's root. Now only the owner sees the object.
3. Whitelist the players who should see it.

## Visible while in range

This example shows an object to players who stand in its trigger collider. The physics engine checks the distance, and nothing runs while nobody crosses the edge. Set up the prefab as above, and put this script on its root next to the trigger:

```csharp
using PurrNet;
using UnityEngine;

public class ProximityVisibility : NetworkBehaviour
{
    private NetworkIdentity[] _identities;

    protected override void OnSpawned(bool asServer)
    {
        if (asServer)
            _identities = GetComponentsInChildren<NetworkIdentity>(true);
    }

    private void OnTriggerEnter(Collider other) => SetVisible(other, true);

    private void OnTriggerExit(Collider other) => SetVisible(other, false);

    private void SetVisible(Collider other, bool visible)
    {
        if (!isServer)
            return;

        var character = other.GetComponentInParent<NetworkIdentity>();
        if (!character || !character.owner.HasValue)
            return;

        var player = character.owner.Value;

        foreach (var identity in _identities)
        {
            if (visible)
                identity.WhitelistPlayer(player);
            else
                identity.RemoveWhitelistPlayer(player);
        }

        // Update the whole object now instead of on the next tick
        EvaluateVisibility(player);
    }
}
```

If a player can have several colliders in the trigger, count them, and remove the player when the last one leaves.

## Good to know

* **Blacklisting wins over ownership.** A blacklisted player doesn't see the object, even if they own it.
* **Removing a player from a list hands them back to the rules.** They aren't forced to see or not see it.
* **The lists are cleared when the object despawns**, so a pooled object starts clean.
* **Children follow their parent.** A whitelisted child only appears once the player sees its parent.

## Next

* [Visibility rules](visibility-rules.md): decide by rule instead of by player
* [Observers of one component](component-observers.md): treat the components of one object differently
