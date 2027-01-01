---
description: The Distance Rule in PurrNet Lion sends players only the objects near something they own. Set its range and its dead zone.
---

# Distance condition

The Distance Rule is a built-in [visibility rule](visibility-rules.md). A player sees an object while something they own, usually their character, is within range of it.

## Set it up

1. Create the rule with **Create > PurrNet > NetworkVisibility > DistanceRule**.
2. Add it to a rule set, and give that to the [Network Manager](../README.md) or to the prefabs that should use it. See [Visibility rules](visibility-rules.md).
3. Add the `VisibilityRefresher` script from [Evaluating visibility](using-the-visibility.md#when-things-move) to your player's prefab, and to anything else that moves.

{% hint style="warning" %}
Don't skip step 3. Lion doesn't check distances by itself when something moves, so players would keep the objects they saw when they joined.
{% endhint %}

## Settings

| Setting | What it does |
| --- | --- |
| **Layer Mask** | Which of the player's objects to measure from. |
| **Distance** | The range, in units. Default: 30. |
| **Dead Zone** | How much farther a visible object has to be before it's hidden. Default: 5, so an object appears within 30 units and disappears beyond 35. This stops flickering at the edge. |

A player who owns nothing on those layers sees none of the objects that use this rule. Owned objects that are inactive don't count.

## Write a variation

To measure differently, for example only on the ground plane, start from this shorter version of the rule:

```csharp
using PurrNet;
using UnityEngine;

[CreateAssetMenu(menuName = "PurrNet/NetworkVisibility/Ground Distance")]
public class GroundDistanceRule : NetworkVisibilityRule
{
    [SerializeField, Min(0)] private float _distance = 30f;
    [SerializeField, Min(0)] private float _deadZone = 5f;

    public override int complexity => 100;

    public override bool CanSee(PlayerID player, NetworkIdentity target)
    {
        var range = target.IsObserver(player)
            ? _distance + _deadZone
            : _distance;

        var here = target.transform.position;

        foreach (var id in manager.EnumerateAllPlayerOwnedIds(player, true))
        {
            var offset = id.transform.position - here;
            offset.y = 0f;

            if (offset.magnitude <= range)
                return true;
        }

        return false;
    }
}
```

## Next

* [Evaluating visibility](using-the-visibility.md): ask for a new check when things move
* [Whitelist and blacklist](whitelist-and-blacklist.md#visible-while-in-range): the same with trigger colliders, which costs less
