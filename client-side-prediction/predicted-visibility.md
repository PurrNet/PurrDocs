---
version: ">=1.3.0"
description: Choose which players receive a predicted object, for stealth, fog of war and team-only objects.
---

# Predicted visibility

Every player receives every predicted object, until you hide it from them. The object then disappears from that player's world, and they get no more data about it. Use it for stealth, fog of war and rooms a player can't see into, so a cheater can't look up what is there.

## Hide an object from a player

Call these on the server, with the player and the object's ID:

```csharp
predictionManager.HideFrom(player, objectId);
predictionManager.ShowTo(player, objectId);
```

This script on the player's object sends them only the enemies nearby:

```csharp
public class EnemySight : PredictedIdentity<SightState>
{
    [SerializeField] private List<PredictedIdentity> enemies;
    [SerializeField] private float range = 40f;

    protected override void Simulate(ref SightState state, float delta)
    {
        if (!isServer || !owner.HasValue)
            return;

        foreach (var enemy in enemies)
        {
            var distance = Vector3.Distance(
                transform.position, enemy.transform.position);

            if (distance < range)
                predictionManager.ShowTo(owner.Value, enemy.rootObjectId);
            else
                predictionManager.HideFrom(owner.Value, enemy.rootObjectId);
        }
    }
}

public struct SightState : IPredictedData<SightState>
{
    public void Dispose() { }
}
```

You can call them every tick, because only a real change is sent. For stealth or fog of war, put your own check in place of the distance.

## Get the object's ID

| You have | Use |
| --- | --- |
| A predicted identity | `identity.rootObjectId` |
| What `hierarchy.Create` returned | That is the ID |
| A GameObject | `hierarchy.TryGetId(gameObject, out var objectId)` |

You always hide a whole prefab. The ID of a part hides everything it belongs to.

## Reveal an object for a while

`AcquireVisibility` shows an object until you dispose what it returns, whether it was hidden or not:

```csharp
var reveal = predictionManager.AcquireVisibility(caster, targetId);

// Later, when the ability ends
reveal.Dispose();
```

After that, the object is hidden again if it was hidden before.

## Good to know

* **Players always see what they own.** Hiding it from them only takes effect when they lose it.
* **An object in the scene is still in the build.** Hiding it hides its position and state, but a cheater can find out that it exists. Create it with `hierarchy.Create` if that must stay secret.
* **Showing an object again costs about as much as creating it.** Don't switch it on and off all the time.
* **The simulation doesn't change.** The object keeps running on the server and for everyone who can see it.
* **Network Visibility is something else.** Those [rules](../systems-and-modules/network-manager/network-visibility/) are for ordinary network identities. The ones inside a predicted prefab follow the predicted object.

## Next

* [More about predicted visibility](predicted-visibility/details.md): what happens on the hidden player's machine, attached objects, and joining and leaving.
* [Spawning predicted objects](predicted-hierarchy.md): create and delete objects for everyone.
* [Security](security.md): what the server checks and what a client can know.
