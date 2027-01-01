---
description: Visibility rules are assets that decide which players see an object in PurrNet Lion. Set a default, override it on a prefab, or write your own rule.
---

# Visibility rules

A visibility rule is an asset that answers one question: can this player see this object? You put rules in a **rule set**, and give the rule set to the [Network Manager](../README.md) or to one prefab.

## Set the default rules

1. Create the rules you need with **Create > PurrNet > NetworkVisibility**.
2. Create a **Rule Set** in the same menu and add your rules to it.
3. Drag the rule set to **Visibility Rules** on the Network Manager.

It now applies to every object. A player sees an object when **one** of the rules says yes, so a rule set without rules hides everything. Players always see what they own, whatever the rules say.

| Built-in rule | What it does |
| --- | --- |
| **Always Visible** | Everyone sees the object. Use it on a prefab that should ignore stricter default rules. |
| **No Visibility** | Only the owner and whitelisted players see it. |
| **Distance Rule** | Players see it while something they own is close enough. See [Distance condition](distance-condition.md). |

## Use other rules for one prefab

Open **Override Defaults** on the prefab's Network Identity and set **Visibility Override** to another rule set. From code, call `SetVisibilityRules(ruleSet)`.

Set it on the **first** network component of the prefab's root, the top one in the inspector. It then also applies to the components below it and to the children, until one of them has another override. Components above it keep the default rules, and one visible component is enough to keep the object visible.

To apply it to that one component only, turn off **Children Inherit** on the rule set.

## Write your own rule

Inherit from `NetworkVisibilityRule`, with a menu entry to create the asset:

```csharp
using PurrNet;
using UnityEngine;

[CreateAssetMenu(menuName = "PurrNet/NetworkVisibility/Same Team")]
public class SameTeamRule : NetworkVisibilityRule
{
    public override int complexity => 10;

    public override bool CanSee(PlayerID player, NetworkIdentity target)
    {
        // TeamMember and Teams are your own game code
        return target.TryGetComponent(out TeamMember member) &&
               Teams.GetTeam(player) == member.team;
    }
}
```

Create the asset and add it to a rule set like any other rule.

* `CanSee` runs only on the server, and only when visibility is [evaluated](using-the-visibility.md). If a player changes team, ask for a new evaluation.
* Rules with a low `complexity` are asked first, and the first yes ends the check. Give cheap rules a low number.
* All objects share the one asset, so don't store anything about a single object in it.
* `manager` gives you the Network Manager.

## Change the default rules while playing

```csharp
networkManager.AddVisibilityRule(networkManager, rule);
networkManager.RemoveVisibilityRule(rule);
```

The Network Manager needs a rule set for this, or adding a rule logs an error. A rule can be any class with `INetworkVisibilityRule`, not only an asset. Players see the change once the objects are evaluated again.

## Good to know

* **Evaluate from the root.** `EvaluateVisibility` on a child uses the Network Manager's rules, not the ones the child inherits, unless the child has its own override.
* **A list stops the inheritance for that player.** Say a player is on the whitelist or blacklist of the component with the override. For that player, the components below it and the children use the default rules.

## Next

* [Evaluating visibility](using-the-visibility.md): when the rules are checked
* [Whitelist and blacklist](whitelist-and-blacklist.md): show or hide an object from code
