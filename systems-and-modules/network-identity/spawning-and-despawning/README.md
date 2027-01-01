---
description: Spawn and destroy objects for every player in PurrNet Lion with Unity's own Instantiate and Destroy, and choose who may do it.
---

# Spawning & Despawning

You spawn networked objects with Unity's own `Instantiate` and remove them with `Destroy`. Lion does the same for every other player, and for those who join later.

{% embed url="https://youtu.be/XW5T6VKkeCM" %}

## Spawn an object

1. Give the prefab a networked component: one of [your scripts](../networkbehaviour.md), a [Network Transform](../../../plug-n-play-components/network-transform.md), or a plain **Network Identity**.
2. Check that the prefab is in your [Network Prefabs](../../network-manager/network-prefabs.md) list.
3. Instantiate it:

```csharp
using PurrNet;
using UnityEngine;

public class CrateSpawner : NetworkBehaviour
{
    [SerializeField] private GameObject _cratePrefab;

    private GameObject _crate;

    public void SpawnCrate()
    {
        _crate = Instantiate(_cratePrefab, transform.position,
            Quaternion.identity);
    }

    public void RemoveCrate()
    {
        if (_crate)
            Destroy(_crate);
    }
}
```

`Destroy` the GameObject, not only its script. While testing, you can also drag a prefab into the scene during Play Mode, and it spawns for everyone.

## Who may spawn

Your [Network Rules](../../network-manager/network-rules.md) decide it:

| Rules | Who spawns | Who destroys |
| --- | --- | --- |
| `Unsafe` | Everyone | Everyone |
| `ServerOwner` | The server | The server, and the object's owner |
| `ServerStrict` | The server | The server |

A client that isn't allowed to gets an error, and its copy is removed. Let it ask the server instead, with a [ServerRpc](../../remote-procedure-call-rpc/README.md):

```csharp
[ServerRpc]
private void RequestCrate()
{
    SpawnCrate();
}
```

This works with all rules, and the server can check first whether the player may have a crate.

## Give each player a character

Add a **Player Spawner** component to the scene (**Add Component > PurrNet > Player Spawner**) and set its **Player Prefab**. It spawns one for each player who joins and makes them its owner. [Setting up a player](../../../guides/setting-up-a-player.md) shows the whole setup.

## Choose the owner

With the `Unsafe` rules, a player owns what they spawn. With the other two, nobody does until the server gives it to someone. Do that in the next line:

```csharp
[ServerRpc]
private void RequestPet(RPCInfo info = default)
{
    var pet = Instantiate(_petPrefab);
    pet.GiveOwnership(info.sender);
}
```

See [Ownership](../ownership.md).

## Good to know

* **Set an object's data with the spawn.** Fields you set after `Instantiate` don't reach the other players. Use a [SyncVar](../../network-modules/sync-types/syncvar.md), or [send data with the spawn](spawn-data.md).
* **A client has to be ready.** It can spawn once it is connected and has loaded the scene. In `OnSpawned` of any object, it always is.
* **When a player leaves, the objects they own are destroyed.** You can [change that](../../network-manager/network-rules/all-rules.md#spawn).
* **To spawn later than `Instantiate`**, turn off **Auto Spawn On Instantiate** in the Network Rules and call `NetworkManager.main.Spawn(gameObject)` yourself.

## Next

* [Send data with the spawn](spawn-data.md): a bullet that arrives with its damage
* [Client Spawning Validation](client-spawning-validation.md): let clients spawn, and check each one on the server
* [Pooling](../pooling.md): reuse objects you spawn often
