---
description: What happens to a match when its host leaves, and how host migration lets another player take it over.
---

# When the host leaves

In a player-hosted match, the host's machine runs the match for everyone. So by default, when the host leaves, the
match ends for everyone, and each player hears `ServerLeft` (see
[Show why a join failed](../who-may-join.md#show-why-a-join-failed)).

**Host migration** changes that. With it on, another player's machine becomes the host and continues the match from
its last verified world, the last tick the old host had confirmed.

* Players who stay keep their player numbers.
* The match receives `PlayerLeft` for the host that left, like for any other player.
* A guest, or the original host, can come back later. See
  [Recovering a player after host migration](../who-may-join.md#recovering-a-player-after-host-migration).

## Turn it on

{% tabs %}
{% tab title="Unity" %}
Add `hostMigration = true` to your settings, once in any script:

```csharp
[assembly: Settings(hostMigration = true)]
```

It works in relay rooms, and on a `NetworkManager` or a UDP Transport whose players can reach each other (on one
network, or with the port forwarded). It doesn't work for a machine that joined with `Session.Connect`.

On a `NetworkManager`, your game calls nothing: the new host's manager starts as a host by itself, and the other
players' managers reconnect to it.
{% endtab %}

{% tab title="Godot" %}
Turn on **Project Settings > Cheetah > Host Migration**.

It works in relay rooms. It doesn't work on Godot's UDP, or for a machine that joined with `Session.connect_to`.
{% endtab %}

{% tab title="Godot C#" %}
Turn on **Project Settings > Cheetah > Host Migration**, or, if the game has an `[assembly: Settings(...)]`, add
`hostMigration = true` to it.

It works in relay rooms. It doesn't work on Godot's UDP, or for a machine that joined with `Session.ConnectTo`.
{% endtab %}

{% tab title="Three.js" %}
Add `hostMigration: true` to the plugin's options in `vite.config.ts`:

```ts
purr({ hostMigration: true })
```

It works in relay rooms.
{% endtab %}
{% endtabs %}

## How long the handover takes

When the host leaves cleanly, or its transport reports the disconnect, the handover can start at once. When the host
simply goes silent, the connected guests wait five seconds after its last message before they start the handover.
Reconnecting to the new host takes some more time on top of that.

{% tabs %}
{% tab title="Three.js" %}
Watch `sim.status.server` to see when this page takes over. It can become true while the state is still
`"connecting"`. A successful handover doesn't call `Session.onDisconnected`.

The new host starts a fresh time travel history at tick zero, so `sim.travel.first` and `sim.travel.last` refer to
that new history. A season clock you store in the simulated world carries on from its previous value.
{% endtab %}
{% endtabs %}

## Games that hide state

The new host can only restore what its own machine held. In a game that hides state from players, no player holds the
whole world, so host migration doesn't go with [Hiding state from players](../hiding-state.md) or with
[Endless worlds](../../world/endless-worlds.md). Leave it off in those games, and consider a
[dedicated server](dedicated-servers.md), which no player can take down by leaving.
