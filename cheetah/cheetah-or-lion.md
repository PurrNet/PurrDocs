---
description: PurrNet's two networking libraries side by side - what each is best at, what each asks of you, and how to use both in Unity.
---

# Cheetah or Lion?

PurrNet makes two networking libraries. Neither is the better one: they are good at different games.

* **Cheetah** is for action. Players act on the same things at the same moment, and it has to feel instant: shooters, fighting, sports and physics games, or many units.
* **Lion** is for scope, in Unity. Each player needs only their part of the game: big worlds, survival, RPGs, co-op and social games.

**Not sure?** If lag would ruin your game, pick Cheetah. If the size of your game is the harder part, pick Lion.

## Side by side

| | Cheetah | Lion |
|---|---|---|
| **How it works** | Your gameplay runs as one shared match, and each player's machine predicts it | The server sends each player the changes you choose |
| **Best at** | Fast play with no wait, physics everyone agrees on, and many units with little traffic | Large worlds: a player's machine only gets [what matters to it](../systems-and-modules/network-manager/network-visibility/README.md) |
| **You write** | Game code in simulated classes, and no networking code | Normal Unity code, with RPCs and SyncVars for what is shared |
| **What it asks of you** | Simulated code has rules, and uses [Cheetah's own physics](world/physics/differences.md). Every player's machine has to keep up with the match | You choose what to sync, and check what players ask for |
| **Prediction and rollback** | Built in, for the whole match | An add-on, for the objects you choose: [PurrDiction](../client-side-prediction/README.md) |
| **Hiding things from a player** | [Yes](multiplayer/hiding-state.md), with a host or a dedicated server | [Yes](../systems-and-modules/network-manager/network-visibility/README.md), by distance or your own rules |
| **When the host leaves** | [Built in](multiplayer/where-a-match-is-played/when-the-host-leaves.md), off until you turn it on | A package: [Host Migration](../systems-and-modules/host-migration/README.md) |
| **Voice and lobby** | Use your own, or Lion's in Unity | [PurrVoice](../tools/purrvoice-voice-chat/README.md) and [PurrLobby](../tools/purrlobby/README.md) |
| **Engines** | Unity, Godot, Unreal and the web | Unity |

## The names

Lion was simply called PurrNet for a long time. Its package, menus and code still say `PurrNet`.

In these docs, **Lion** is that library, and **PurrNet** is the whole family, with the relay both use.

## Use both, in Unity

Lion can connect the players, and Cheetah's match runs over that connection. Your Lion transport, lobby, voice chat, RPCs and SyncVars keep working beside the match. Your simulated code is the same either way.

Do this when your project already uses Lion, or when you want its voice chat, lobby or RPCs beside the match.

{% tabs %}
{% tab title="Unity" %}
To set it up, see [Use it with Lion](unity/install-options.md#use-it-with-lion).
{% endtab %}
{% endtabs %}
