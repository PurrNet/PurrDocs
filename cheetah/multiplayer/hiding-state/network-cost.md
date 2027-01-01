---
description: What a guest receives when your game hides something, how to keep that small, and what the counters mean.
---

# What hiding costs on the network

Every machine runs the match, so what all players see costs almost nothing to keep in sync. When something is hidden, a guest can't work out what depends on it, so the server has to send that.

| What | What a guest receives |
|---|---|
| An object that everyone sees moves, fights or dies | Nothing for the object |
| An object comes into view | The object, once |
| Something hidden changes something the guest sees | The changed object |
| A command the guest [runs too](../../simulated-code/commands/details.md#who-runs-a-command) | The command, as it was called |
| A command the guest doesn't run | What it changed, on the objects the guest sees |
| A player's input | The input, unless it works on something hidden |
| Code that waits, on an object the guest sees | Nothing if the guest saw it start. Otherwise what it needs to go on, once |
| An event sent to the whole match by an object the guest can't see | That tick's events |

## Keep it small

* **Read input on objects that everyone sees.** Use a [command](../../simulated-code/commands.md) for what a player does to something hidden.
* **Send an event to the object it's about,** not to the whole match. Then only the players who see that object receive it. See [Events](../../simulated-code/events.md).

Input is the expensive case. A guest doesn't receive a player's input while that player owns something hidden from the guest, and the code that reads the input runs on it, changes it, uses a hidden part of it, or changes who sees what. What the input moved is then corrected on the guest's machine many times a second. Anything else a player owns can be hidden without this cost.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
## Read the counters

These are in the [connection status](../where-a-match-is-played/session.md):

| Counter | What it counts |
|---|---|
| `repairs` | Corrections of what this player sees. One can cover several ticks |
| `againTicks` or `again_ticks` | Ticks simulated again after a correction or a wrong guess |
| `worldResends` or `world_resends` | Times the server sent the whole match again |
| `resyncs` | Always zero in a game that hides something |

* **A few repairs a second are usually small.** When a lot comes into view, a guest can count about 30 in one second at 30 ticks a second, even while standing still. The host never counts any.
* **If one role repeats far more ticks than another,** look for public code behind a check for something that role can't see.
* **If a player's machine seems stuck,** check whether the verified tick still rises, and `worldResends`.
{% endtab %}
{% tab title="Three.js" %}
## Check it in the browser

`sim.status` shows the connection, the room and the ping. It has no counters for corrections. Check what each guest sees from their first frame, after a role change and after they reconnect.
{% endtab %}
{% endtabs %}

## Compare two machines

Each guest holds only its own view of the match. So the host and a guest can have different hashes in [time travel](../../testing/time-travel.md), even when everyone sees every object. The network checks each guest against the server's view for that player.

* Compare public values that the server has confirmed, at the same tick.
* To compare the whole match, build both machines without any use of `Visibility`. Turning hiding off while the game runs isn't enough.

## Next

* [Hide information from players](../hiding-state.md): keep one player's cards off the other machines.
* [Commands](../../simulated-code/commands.md): send a single request to the match.
