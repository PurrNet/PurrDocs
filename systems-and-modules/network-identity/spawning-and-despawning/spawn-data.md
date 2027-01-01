---
description: Send values together with a spawned object in PurrNet Lion, so a bullet or pickup arrives already set up.
---

# Send data with the spawn

Some objects need a value right from the start: a bullet its damage, a pickup its loot, a character its random seed. Send it together with the spawn, so nobody ever has the object without it.

If the value changes later, use a [SyncVar](../../network-modules/sync-types/syncvar.md) instead.

## Write it and read it

`OnSerialize` writes the values where the object is spawned. `OnDeserialize` reads them for everyone who receives it, before `OnEarlySpawn` and `OnSpawned`:

```csharp
using PurrNet;
using PurrNet.Packing;

public class Bullet : NetworkBehaviour
{
    public int damage;
    public float speed;

    protected override void OnSerialize(BitPacker packer)
    {
        Packer<int>.Write(packer, damage);
        Packer<float>.Write(packer, speed);
    }

    protected override void OnDeserialize(BitPacker packer)
    {
        damage = Packer<int>.Read(packer);
        speed = Packer<float>.Read(packer);
    }
}
```

Read the values in the order you wrote them.

## Set the values in time

`Instantiate` sends the object right away, so a value you set in the next line comes too late for the players who are connected. Set it in the bullet's `Awake`, or spawn the bullet yourself when it's ready:

1. In your [Network Rules](../../network-manager/network-rules.md), turn off **Auto Spawn On Instantiate**. To do this for one prefab only, set **Permissions Override** on it.
2. Set the values, then call `Spawn`:

```csharp
var bullet = Instantiate(_bulletPrefab);
bullet.damage = 50;
bullet.speed = 20f;
NetworkManager.main.Spawn(bullet.gameObject);
```

## Good to know

* **Late joiners get the current values.** `OnSerialize` runs again for each player who starts to see the object.
* **`OnDeserialize` doesn't run where you spawned the object**, as the values are already there. As a host with no other player, neither method runs.
* **[Network modules](../../network-modules/README.md) can do the same**, to send their own data with the object they are on.

## Next

* [BitPacker](../../bitpacker-serialization/README.md): write and read other types
* [Spawning & Despawning](README.md): who may spawn, and who owns the object
