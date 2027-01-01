---
description: Sync values of any component with PurrNet Lion, and call its methods on other machines, without changing its script.
icon: file-code
---

# Network Reflection

Network Reflection syncs values of another component, chosen in the Inspector. Use it for components you can't change, such as Unity's own, or to try something out without writing a networked script.

{% embed url="https://youtu.be/MV2oIx77K6o" %}

## Sync a value

1. Add a **Network Reflection** to the object (**Add Component > PurrNet > Network Reflection**).
2. Drag the component into **Tracked Behaviour**.
3. Under **Synced Fields**, press **Add** and pick a field or property. Private ones are in the list too.

Change the value on the machine that controls the object, and it changes for everyone. With **Owner Auth** on, that is the owner. When it's off, or when nobody owns the object, it's the server.

<figure><img src="../.gitbook/assets/image (3) (1) (1).png" alt="Network Reflection with the emitting property of a Trail Renderer"><figcaption><p>Everyone sees the trail start and stop</p></figcaption></figure>

## Call a method on other machines

For your own scripts, a method can run on other machines too. Under **RPC Methods**, press **Add**, pick a method, and choose where it runs:

* **ServerRpc**: on the server.
* **ObserversRpc**: on every machine that sees the object.

Then call the method as always. The script can stay a normal `MonoBehaviour`:

```csharp
using UnityEngine;

public class Door : MonoBehaviour
{
    [SerializeField] private GameObject _panel;

    public void Open() => _panel.SetActive(false);
}
```

With `Open` set to **ObserversRpc**, `door.Open()` opens the door for everyone.

## Good to know

* **Any client can call these methods**, also one that doesn't own the object. For anything a cheater could use, write a [ServerRpc](../systems-and-modules/remote-procedure-call-rpc/README.md) and check who sent it.
* **Which methods.** Only ones that return `void`, aren't generic and are declared in the script itself. Methods of Unity's own components can't be used.
* **When a method doesn't reach the others.** The script has to be compiled again after you pick its first method. **Tools > PurrNet > Misc > Rebuild Network Reflection Cache** updates the list of scripts this is done for.
* **Values are checked every tick.** A [SyncVar](../systems-and-modules/network-modules/sync-types/syncvar.md) in your own script costs less, so use one for values you sync a lot.

## Next

* [SyncVar](../systems-and-modules/network-modules/sync-types/syncvar.md): sync a value of your own script.
* [Remote procedure calls](../systems-and-modules/remote-procedure-call-rpc/README.md): call methods on other machines from code.
