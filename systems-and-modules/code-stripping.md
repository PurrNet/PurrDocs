---
icon: qq
description: Keep your server code out of the builds that players download, so nobody can read your damage rules or cheat checks in it.
---

# Code stripping

Anyone can open your build and read its code, including the parts that only the server runs. Code stripping leaves those parts out of the builds for players. Use it if you run dedicated servers.

{% hint style="warning" %}
Don't use it if players can host. A host is also the server and needs that code.
{% endhint %}

## Turn it on

Go to **Project Settings > Multiplayer > PurrNet** and choose a **Strip Code Mode**. It's off by default:

<figure><img src="../.gitbook/assets/image (34) (1).png" alt="Strip Code Mode in the project settings of PurrNet"><figcaption></figcaption></figure>

| Mode | What happens if a player's build calls the method |
|---|---|
| `Do Not Strip` | Nothing is left out |
| `Strip All` | The method is removed, so nothing in the build may call it. An RPC stays as an empty method |
| `Replace With Empty Method` | Nothing |
| `Replace With Log Warning` | It logs a warning |
| `Replace With Log Error` | It logs an error |
| `Throw Not Supported Exception` | It throws an exception |

From then on, every build that isn't a server build has no code in:

* the body of every [ServerRpc](remote-procedure-call-rpc/README.md), except those with `runLocally: true`
* methods with `[ServerOnly]`

## Mark your own methods

Add `[ServerOnly]` to methods that only the server should have. It also makes sure that only the server can run them:

```csharp
public class Loot : NetworkBehaviour
{
    [ServerOnly]
    private int RollDamage()
    {
        return Random.Range(10, 20);
    }

    [ServerOnly(StripCodeModeOverride.ReplaceWithLogError)]
    private void DropLoot()
    {
        Debug.Log("Dropped something rare");
    }
}
```

With a value, a method uses its own mode. RPCs can do that too: `[ServerRpc(stripCode: StripCodeModeOverride.DoNotStrip)]`.

## Leave the whole server out

Turn on **Client Only Builds** in the same settings to leave Lion's own server code out as well. Those builds can't start a server or host. Dedicated Server builds keep everything. To leave out one of your methods only in these builds, add `[StripInClientOnlyBuild]`.

## Good to know

* **The Editor always has all the code**, so test a real build before you ship.
* **It hides code, not data.** Settings and assets in the build can still be read.

## Next

* [More about RPCs](remote-procedure-call-rpc/details.md): methods that only run on the server, without leaving out their code.
* [Network Rules](network-manager/network-rules.md): what players are allowed to do.
