---
description: Create and delete predicted objects while the game runs, and give each player a character.
---

# Spawning predicted objects

You create and delete predicted objects with the `hierarchy`, inside `Simulate`. They appear right away on your own machine, and on everyone else's when the server has done the same.

The prefab must be in the **Predicted Prefabs** list of your [Prediction Manager](installation.md#set-up-a-scene).

## Give each player an object

Add a **Predicted Player Spawner** to the scene and set its **Player Prefab**. Each player who joins gets the prefab and owns it. You can add **Spawn Points**, which players use one after another. Turn on **Destroy On Disconnect** to remove a player's object when they leave.

## Create an object

```csharp
public class Gun : PredictedIdentity<GunInput, GunState>
{
    [SerializeField] private GameObject bulletPrefab;

    protected override void GetFinalInput(ref GunInput input)
    {
        input.fire = Input.GetButton("Fire1");
    }

    protected override void Simulate(
        GunInput input, ref GunState state, float delta)
    {
        state.cooldown -= delta;
        if (!input.fire || state.cooldown > 0)
            return;

        state.cooldown = 0.2f;
        hierarchy.Create(
            bulletPrefab, transform.position, transform.rotation, owner);
    }
}

public struct GunInput : IPredictedData
{
    public bool fire;
    public void Dispose() { }
}

public struct GunState : IPredictedData<GunState>
{
    public float cooldown;
    public void Dispose() { }
}
```

The last argument is the new object's owner. Leave it out for an object nobody owns.

`Create` returns the object's `PredictedObjectID`, or `null` if the prefab isn't in the list. Keep the ID in your [state](predicted-object-references.md) if you need the object later. To use one of its components right away, call `TryCreateAndGet`:

```csharp
if (hierarchy.TryCreateAndGet(
        bulletPrefab, transform.position, transform.rotation,
        out Bullet bullet, owner))
    bullet.currentState.damage = 25;
```

## Delete an object

Pass the ID, the GameObject or one of its predicted identities:

```csharp
state.lifetime -= delta;
if (state.lifetime <= 0)
    hierarchy.Delete(gameObject);
```

## Create an object from a button

A button's click runs outside `Simulate`, where a client can't create anything. An object it creates there disappears again a moment later. Ask the server instead:

```csharp
public class SpawnMenu : NetworkBehaviour
{
    [SerializeField] private PredictionManager prediction;
    [SerializeField] private GameObject turretPrefab;

    // Call this from the button
    [ServerRpc(requireOwnership: false)]
    public void SpawnTurret(RPCInfo info = default)
    {
        prediction.hierarchy.Create(
            turretPrefab, Vector3.zero, Quaternion.identity, info.sender);
    }
}
```

The object appears after a round trip to the server. To see it right away, [send the click as input](predicted-hierarchy/details.md#create-an-object-from-a-button-right-away).

## Good to know

* **Never call `Instantiate` or `Destroy` on a predicted object.** An object you instantiate isn't simulated, and one you destroy comes back or breaks.
* **Test with a client that isn't the host.** The host is the server, so creating an object outside `Simulate` works there.
* **To hide an object for a while,** add a **Predicted Game Object** component and call its `SetActive`. That is cheaper than deleting and creating.

## Next

* [More about spawning](predicted-hierarchy/details.md): every call, parents, pooling and dependency injection.
* [Predicted object references](predicted-object-references.md): keep an ID in your state and find the object again.
* [Predicted visibility](predicted-visibility.md): choose which players receive an object.
