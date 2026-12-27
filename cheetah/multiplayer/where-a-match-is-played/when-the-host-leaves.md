---
description: Turn on host migration so another player takes the match over when the host leaves.
---

# When the host leaves

When one player's machine hosts the match and that player leaves, the match ends for everyone. Each player hears `ServerLeft`. Turn on **host migration** to let another player's machine take the match over instead.

This is part of Cheetah. The separate [Host Migration package](../../../systems-and-modules/host-migration/README.md) is for PurrNet Lion, and a Cheetah match doesn't need it.

You don't need this in a [Consensus](../consensus.md) room, which is the default kind of relay room. There, no player is the host.

## Turn it on

{% tabs %}
{% tab title="Unity" %}
Add `hostMigration = true` to your settings, once in any script:

```csharp
[assembly: Settings(hostMigration = true)]
```
{% endtab %}

{% tab title="Godot" %}
Turn on **Project Settings > Cheetah > Host Migration**.
{% endtab %}

{% tab title="Godot C#" %}
Turn on **Project Settings > Cheetah > Host Migration**. If the game has an `[assembly: Settings(...)]`, add `hostMigration = true` to it instead.
{% endtab %}

{% tab title="Three.js" %}
Add `hostMigration: true` to the plugin's options in `vite.config.ts`:

```ts
purr({ hostMigration: true })
```
{% endtab %}
{% tab title="Unreal" %}
Turn on **Project Settings > Plugins > PurrNet Cheetah > Host Migration**.
{% endtab %}
{% endtabs %}

## What happens then

Another player's machine becomes the host. It continues from the last *verified* world, which is the last tick the old host had confirmed.

* Players who stay keep their player numbers.
* The match receives `PlayerLeft` for the host that left, like for any other player.
* A guest, or the original host, can come back later. See [Recovering a player after host migration](../who-may-join.md#recovering-a-player-after-host-migration).

**How long it takes.** If the host leaves cleanly, or its transport reports the disconnect, the handover can start at once. If the host goes silent, the guests wait five seconds after its last message. Reconnecting to the new host takes some more time.

**To know when it happens,** listen for the host changing. It says whether this machine is the new host: [Show who is in the match](../where-a-match-is-played.md#show-who-is-in-the-match).

{% tabs %}
{% tab title="Unity" %}
On a Lion `NetworkManager`, your game calls nothing. The new host's manager starts as a host, and the other players' managers reconnect to it.
{% endtab %}

{% tab title="Three.js" %}
A successful handover calls `Session.onHostChanged`, not `Session.onDisconnected`. `sim.status.server` can become true a moment earlier, while the state is still `"connecting"`.

The new host starts a fresh time travel history at tick zero, so `sim.travel.first` and `sim.travel.last` refer to that new history. A season clock you store in the simulated world carries on from its previous value.
{% endtab %}
{% endtabs %}

## Where it works

{% tabs %}
{% tab title="Unity" %}
* It works in relay rooms.
* It works on a `NetworkManager` or a UDP Transport if players can reach each other: on one network, or with the port forwarded.
* It doesn't work for a machine that joined with `Session.Connect`.
{% endtab %}

{% tab title="Godot" %}
* It works in relay rooms.
* It doesn't work on Godot's UDP, or for a machine that joined with `Session.connect_to`.
{% endtab %}

{% tab title="Godot C#" %}
* It works in relay rooms.
* It doesn't work on Godot's UDP, or for a machine that joined with `Session.ConnectTo`.
{% endtab %}

{% tab title="Three.js" %}
It works in relay rooms.
{% endtab %}
{% tab title="Unreal" %}
It works in relay rooms. It doesn't work for a machine that joined with `ConnectTo`.
{% endtab %}
{% endtabs %}

**Leave it off in a game that [hides information from players](../hiding-state.md) or has an [endless world](../../world/endless-worlds.md).** The new host can only restore what its own machine held, and in those games no player holds the whole world. Consider a [dedicated server](dedicated-servers.md) for them. No player can end the match there by leaving.

## Next

* [Show why a join failed](../who-may-join.md#show-why-a-join-failed): show `ServerLeft` and the other reasons in your menu.
* [Match settings](../settings.md): everything else you set once for the game.
