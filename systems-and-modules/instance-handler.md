---
icon: diamonds-4
description: Find the NetworkManager, your GameManager or any other single object from any script with the Instance Handler.
---

# Instance Handler

The Instance Handler finds objects that exist once, such as your GameManager, from any script. You don't need a reference in the Inspector, and you don't have to write a singleton.

## Find the NetworkManager

It's always there, also in scripts that aren't networked:

```csharp
var manager = InstanceHandler.NetworkManager;
```

## Register your own

Register the object when it's created, and remove it when it's destroyed:

```csharp
public class GameManager : NetworkBehaviour
{
    private void Awake()
    {
        InstanceHandler.RegisterInstance(this);
    }

    protected override void OnDestroy()
    {
        base.OnDestroy();
        InstanceHandler.UnregisterInstance<GameManager>();
    }

    public void EndRound() { }
}
```

Then get it anywhere:

```csharp
private void OnTimeUp()
{
    if (InstanceHandler.TryGetInstance(out GameManager game))
        game.EndRound();
}
```

`GetInstance<GameManager>()` returns it directly, and throws an exception if nothing is registered.

## Good to know

* **One object per type.** It isn't meant for things that exist several times, such as players.
* **It works on this machine only.** Nothing is sent, so register the object on every machine that needs it.

## Next

* [Network Manager](network-manager/README.md): what you can do with it.
* [NetworkBehaviour](network-identity/networkbehaviour.md): the base class of networked scripts.
