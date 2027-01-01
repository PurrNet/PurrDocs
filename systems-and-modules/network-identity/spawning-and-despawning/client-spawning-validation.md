---
description: Let clients spawn objects themselves in PurrNet Lion, and check each spawn on the server before other players see it.
---

# Client Spawning Validation

When clients may spawn objects, a player sees what they place right away, without waiting for the server. A validator runs on the server for each of those spawns and can refuse it. A refused object is removed from the player who spawned it, and nobody else sees it.

## Check each spawn

Your [Network Rules](../../network-manager/network-rules.md) have to let everyone spawn. Then add this to an object in your first scene:

```csharp
using PurrNet;
using PurrNet.Modules;
using UnityEngine;

public class SpawnValidator : MonoBehaviour
{
    [SerializeField] private NetworkManager _manager;
    [SerializeField] private GameObject _wallPrefab;

    private void Awake()
    {
        _manager.onClientSpawnValidate += Validate;
    }

    private void OnDestroy()
    {
        if (_manager)
            _manager.onClientSpawnValidate -= Validate;
    }

    // Runs on the server. Return false to refuse the spawn.
    private bool Validate(PlayerID player, SpawnPacket packet)
    {
        // Refuses anything that isn't one whole prefab
        if (!packet.TryGetRawPrefab(_manager, out var prefab))
            return false;

        return prefab == _wallPrefab;
    }
}
```

This lets clients spawn walls and nothing else. You can also check your own game data here, such as whether `player` has enough wood.

## Good to know

* **The validator checks every spawn by a client**, so remember to allow all the prefabs they may spawn.
* **`TryGetRawPrefab` fails for part of a prefab**, for example when a player spawns a prefab they took a child from. Refuse those unless your game needs them.

## Next

* [Network Rules](../../network-manager/network-rules.md): who may spawn at all
* [Spawning & Despawning](README.md): let the server spawn instead
