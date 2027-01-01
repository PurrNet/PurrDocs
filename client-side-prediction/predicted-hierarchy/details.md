---
description: Every call of the predicted hierarchy, creating under a parent, pooling, parts of a prefab, and dependency injection.
---

# More about spawning

What [Spawning predicted objects](../predicted-hierarchy.md) leaves out, to look things up in.

## All the calls

You call them on `hierarchy` in a predicted identity, or on `predictionManager.hierarchy`.

| Call | What it does |
| --- | --- |
| `Create(prefab, position, rotation, owner)` | Creates an object and returns its ID. `null` if the prefab isn't in the list. |
| `TryCreate(…, out id)` | The same, with `true` or `false`. |
| `TryCreateAndGet(…, out component)` | Creates an object and gives you one of its components. |
| `Delete(…)` | Deletes an object by ID, GameObject or predicted identity. |
| `TryGetGameObject(id, out go)`, `GetGameObject(id)` | Finds the GameObject of an ID. |
| `TryGetComponent(id, out component)`, `GetComponent<T>(id)` | Finds a component on it. |
| `TryGetId(go, out id)` | Gives you the ID of a GameObject. |
| `TryGetRootId(id, out rootId)` | Gives you the ID of the prefab's root, from the ID of one of its parts. |
| `SameInstance(a, b)` | Tells you whether two parts came from the same created prefab. |

The position and the owner are optional. In place of the prefab, you can pass its number in the **Predicted Prefabs** list.

## Decide when players get their object

To start with a lobby or a team choice, turn on **Wait For Spawn Call** on the Predicted Player Spawner. Players then get nothing until you call `SpawnPlayer(player)` or `SpawnAllPlayers()` on it, on the server or in `Simulate`.

## Change the owner

Call `predictionManager.SetOwnership(id, player)` in `Simulate` or on the server, for example when a player gets into a car.

## Create an object under a parent

Pass the parent after the position and rotation. They are then relative to it:

```csharp
hierarchy.Create(shieldPrefab, Vector3.up, Quaternion.identity, transform);
```

The parent has to be a predicted object. A plain child, such as a hand bone, logs an error. To change the parent later, the object needs a [Predicted Parent](../built-in-components/predicted-parent.md).

## Create an object from a button, right away

Count the clicks, send the count as input, and create one object per click in `Simulate`:

```csharp
public class TurretPlacer : PredictedIdentity<PlaceInput, PlaceState>
{
    [SerializeField] private GameObject turretPrefab;
    private uint _clicks;

    // Call this from the button
    public void Place() => _clicks++;

    protected override void GetFinalInput(ref PlaceInput input)
    {
        input.clicks = _clicks;
    }

    protected override void Simulate(
        PlaceInput input, ref PlaceState state, float delta)
    {
        while (state.placed < input.clicks)
        {
            state.placed++;
            hierarchy.Create(
                turretPrefab, transform.position, transform.rotation, owner);
        }
    }
}

public struct PlaceInput : IPredictedData
{
    public uint clicks;
    public void Dispose() { }
}

public struct PlaceState : IPredictedData<PlaceState>
{
    public uint placed;
    public void Dispose() { }
}
```

A count is safer than a `bool`. If an input gets lost or is used twice, you still get one object per click.

## Parts of a prefab

Each GameObject in a prefab that has a predicted identity gets its own ID. `Create` returns the one of the root.

* You can delete a part and keep the rest, such as a crate's lid.
* Deleting an object also deletes its parts, except parts that were moved to another [parent](../built-in-components/predicted-parent.md). Objects of other prefabs that were attached to it stay.
* `rootObjectId` on a predicted identity gives you the ID of its prefab's root. Use it or `SameInstance` to tell whether two parts belong together.

## Pooling

In the **Predicted Prefabs** asset, turn on **Pooled** for a prefab you create often, such as bullets. **Warmup Count** creates some in advance, and **Pool By Default** turns pooling on for prefabs added later.

A client keeps a deleted object for two seconds, switched off, in case the server disagrees. `OnDisable` and `OnEnable` can therefore run without a new object being created. If that restarts your particles or animator, turn on **Unparent Graphics** on the [Predicted Transform](../built-in-components/predicted-transform.md).

## Objects that aren't created here

A predicted object is either in the scene from the start or created with `hierarchy.Create`. If you build your level with `Instantiate`, turn on [**Include Instantiated Scene Objects**](../../systems-and-modules/network-manager/network-rules.md#include-instantiated-scene-objects) in your network rules.

## Set up a soft-corrected object

With the `SoftCorrection` [policy](../prediction-policies.md), a client can run the tick that creates an object again while the object lives on. Skip your setup in that case, so it isn't applied twice:

```csharp
if (hierarchy.TryCreateAndGet(debrisPrefab, out PredictedRigidbody body) &&
    !body.shouldSkipReplaySpawnInitialization)
    body.AddForce(Vector3.up * 5f, ForceMode.Impulse);
```

{% version range=">=1.4.1" %}

## Inject dependencies

`PredictedHierarchy.onPreSpawn` runs when an object enters the prediction, before its predicted identities are set up. It runs for created objects, for pooled ones that are used again, and for objects in the scene:

```csharp
PredictedHierarchy.onPreSpawn += spawn =>
{
    container.InjectGameObject(spawn.gameObject);
};
```

`spawn` also has `predictionManager`, `isSceneObject` and `fromPool`. The event is static, so unsubscribe when you no longer need it.

{% endversion %}

## Next

* [Network identities in predicted prefabs](../built-in-components/predicted-identity-spawner.md): RPCs and `SyncVar`s on a predicted object.
* [Predicted Parent](../built-in-components/predicted-parent.md): change an object's parent during the game.
