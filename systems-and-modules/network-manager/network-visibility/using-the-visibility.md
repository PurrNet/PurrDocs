---
description: When PurrNet Lion checks who can see an object, and how to ask for a new check when players or objects move.
---

# Evaluating visibility

Lion doesn't check visibility on every tick, because most of the time nothing changed. It checks when it knows something did, and leaves the rest to you.

## When Lion checks by itself

* An object spawns or changes parent.
* A player loads a scene, which includes joining the game. All objects in that scene are checked for them.
* A player is added to or removed from a [whitelist or blacklist](whitelist-and-blacklist.md).

It doesn't check when objects or players move, when an object gets a new owner, when you change the rules, or when something your own rule reads changes.

## Ask for a check

Call `EvaluateVisibility` on the server:

```csharp
// This object and its children, for every player in the scene
identity.EvaluateVisibility();

// The same, for one player
identity.EvaluateVisibility(player);
```

To check every spawned object for one player:

```csharp
using PurrNet.Modules;

networkManager.GetModule<HierarchyFactory>(true)
    .EvaluateVisibilityForPlayer(player);
```

While testing, you can also right-click a Network Identity in the inspector and choose **PurrNet > Evaluate Visibility**.

## When things move

With the [Distance condition](distance-condition.md), two things can change. When an object moves, other players may start or stop seeing **it**. When a player moves, what **they** see changes too, including objects that never move.

This script covers both. Put it on the player's character and on anything else that moves:

```csharp
using PurrNet;
using PurrNet.Modules;
using UnityEngine;

public class VisibilityRefresher : NetworkBehaviour
{
    [SerializeField] private float _moveThreshold = 2f;

    private Vector3 _lastPosition;

    private void FixedUpdate()
    {
        if (!isServer)
            return;

        var position = transform.position;
        var moved = (position - _lastPosition).magnitude;

        if (moved < _moveThreshold)
            return;

        _lastPosition = position;

        // Who can see me?
        EvaluateVisibility();

        // What can I see?
        if (owner.HasValue)
        {
            networkManager.GetModule<HierarchyFactory>(true)
                .EvaluateVisibilityForPlayer(owner.Value);
        }
    }
}
```

Nothing is checked while the object stands still. Keep the threshold well below the range of your rule, or objects appear late.

## Good to know

* **Checks cost time in a large game.** `EvaluateVisibility()` asks the rules once for each player in the scene, `EvaluateVisibilityForPlayer` once for each spawned object. If they show up in the profiler, raise the threshold, or use [whitelists and blacklists](whitelist-and-blacklist.md).
* **Clients can't ask.** On a client, `EvaluateVisibility` does nothing.

## Next

* [Distance condition](distance-condition.md): show only what is near a player
* [Whitelist and blacklist](whitelist-and-blacklist.md): decide from code, without rules
