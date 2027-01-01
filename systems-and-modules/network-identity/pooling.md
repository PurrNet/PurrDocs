---
description: Reuse networked objects in PurrNet Lion instead of creating and destroying them. Turn on Pool for a prefab, and reset it in OnPoolReset.
---

# Pooling

Creating and destroying many objects, such as bullets, costs time and can make the game stutter. With pooling, Lion keeps a destroyed object and uses it again for the next spawn.

## Turn it on

In your [Network Prefabs](../network-manager/network-prefabs.md) list, tick **Pool** next to the prefab. The number beside it is how many to create ahead.

<figure><img src="../../.gitbook/assets/image (1) (2) (1).png" alt="A Network Prefabs list with the Pool checkbox next to each prefab"><figcaption></figcaption></figure>

Your code stays the same: `Instantiate` takes an object from the pool, and `Destroy` returns it. It also returns when a player [stops seeing it](../network-manager/network-visibility/README.md).

## Reset an object

A pooled object comes back with the values it had. Reset them in `OnPoolReset`:

```csharp
protected override void OnPoolReset()
{
    _hits = 0;
    _target = null;
    _trail.Clear();
}
```

You don't have to reset `SyncVar`, `SyncList` and `SyncDictionary` fields. They return to the values saved in the prefab.

## Good to know

* **`Awake` and `Start` run only the first time.** Put what every spawn needs in `OnSpawned`.
* **References to child objects can break** if you move networked children to another parent, because Lion pools each part on its own. Wrap such a field in `Reference` and Lion repairs it:

```csharp
[SerializeField] private Reference<MeshRenderer> _renderer;
```

* **For a local copy that isn't networked**, for example a preview, take one from the pool without spawning it for others:

```csharp
var preview = UnityProxy.InstantiateDirectlyFromPool(
    _prefab, transform.position, transform.rotation);
```

If the prefab isn't pooled, this is an ordinary `Instantiate`.

## Next

* [Network Prefabs](../network-manager/network-prefabs.md): all settings of the list
* [Spawning & Despawning](spawning-and-despawning/README.md): create and destroy objects for everyone
