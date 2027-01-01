---
description: Put ordinary network identities in a predicted prefab, to use RPCs, SyncVars and other PurrNet features on it.
---

# Network identities in predicted prefabs

A predicted object can also have ordinary `NetworkIdentity` components. Use them for what isn't gameplay: a `SyncVar` with a display name, a chat RPC, or voice.

{% version range=">=1.4.0" %}

## Add one

Put the component on the prefab, or on a child. There is nothing to set up. Create the prefab [as usual](../predicted-hierarchy.md), and its network identities are spawned with it:

```csharp
public class PlayerName : NetworkBehaviour
{
    [SerializeField] private SyncVar<string> displayName = new("");

    [ServerRpc]
    public void Rename(string newName)
    {
        displayName.value = newName;
    }
}
```

They follow the predicted object:

| | Comes from |
| --- | --- |
| Spawning and despawning | The predicted object is created and deleted. |
| Owner | The owner of the predicted object. |
| Who sees it | The players who can see the predicted object. See [Predicted visibility](../predicted-visibility.md). |

RPCs, sync types, `OnSpawned` and `OnObserverAdded` work as on any other network identity.

## Good to know

* **Don't spawn or despawn them yourself.** PurrNet's own spawn, visibility and disconnect rules don't apply to them either.
* **Change the owner on the predicted object.** An owner you set on the network identity is replaced the next time the predicted owner changes.
* **They spawn a moment later on a client.** The client waits until the server has confirmed the predicted object.
* **Leave them off bullets and debris.** Each one costs the server and the network a little, which adds up on objects you create all the time.
* **Don't add or remove them at runtime.** An object with a different number of network identities than its prefab logs an error, and they aren't spawned.
* **Coming from `PredictedIdentitySpawner`?** Remove that component from your prefabs. Since 1.4.0 it does nothing.

{% endversion %}

{% version range="<1.4.0" %}

## Add one

1. Put the network identities on the predicted prefab.
2. Add `PredictedIdentitySpawner` to the prefab, and list them in **Identities To Spawn**.

They are spawned, given the predicted object's owner and despawned together with it. Don't spawn them yourself.

Leave them off bullets and debris. Each one costs the server and the network a little.

{% endversion %}

## Next

* [Spawning predicted objects](../predicted-hierarchy.md): create the prefab, give it an owner, and delete it.
* [Best practices](../best-practices.md): what belongs in predicted state, and what in ordinary networking.
