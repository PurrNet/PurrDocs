---
description: Deal cards, roll and use secret values so that nobody can work them out, and test that nothing leaks.
---

# Keep a secret safe

[Hiding](../hiding-state.md) keeps a value off a player's machine. It can't stop them from working the value out. A guest's machine runs the match's code too, before the server answers, so it can compute anything that follows from what it already has.

## Deal in a secret command

Don't deal hands in a "player joined" or "spawned" event. Each guest can run that code too, and gets every hand on their own machine, even though the server only sends them one. Checking who sees what in the HUD doesn't help.

Deal in a [command](../../simulated-code/commands.md) marked as secret. Only the server runs it:

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
[Command, WithOwnership, Secret]
public void DrawHand()
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
#@command @with_ownership @secret
func draw_hand() -> void:
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@command @withOwnership @secret drawHand() { }
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
COMMAND(WithOwnership, Secret) void DrawHand();
```
{% endtab %}
{% endtabs %}

Some commands are safe without the mark. One that uses a hidden part only runs where that part can be seen, and one that changes who sees what only runs on the server. See [Who runs a command](../../simulated-code/commands/details.md#who-runs-a-command).

## Or use a hidden dealer

To deal without a command, for example each round:

1. When the match starts, **before** guests join, create a dealer object that nobody may see.
2. Deal only where the dealer exists. That's the server.

{% tabs %}
{% tab title="Godot C#" %}
The dealer can also be a component on the board. Hide it with `visibility.Set<Dealer>(Audience.None)`, and check for it with `HasComponent<Dealer>()`.
{% endtab %}
{% endtabs %}

## Roll where players can't see it

The match's [random numbers](../../simulated-code/random.md) are the same on every machine, so a guest can repeat a roll they know about. Roll in a secret command or a hidden dealer.

If players must never guess the outcome, don't take it from the match's random numbers. Keep the source of the secret off their machines too.

{% tabs %}
{% tab title="Godot" %}
## Fill in secrets after the spawn

A guest can also run the `spawned` function of another player's object. A `randi_range` there tells them what the owner got, even after `Visibility.set_component(member, Recipe, Audience.only(member.owner_id))`. So:

1. In `spawned`, set who sees the recipe, and leave it empty.
2. When the owner sees their object, let them send a command that fills it.
3. In the command, check and set a `drawn` flag, so it only works once.
{% endtab %}
{% endtabs %}

## Check what public values give away

* **A public score can reveal a card.** If only one card gives 10 points, a score of 10 names it.
* **A constant isn't secret.** Anyone with the game can read it, such as a vault code written in your script.
* **Revealing a part reveals every field in it.** Keep the score and the card that earned it in separate parts.

## Check for the secret before you use it

A hidden part doesn't exist on a machine that may not see it. A missing price doesn't mean the price is zero.

* **Decide where the secret exists, and publish only the result.** In an auction, run the clock everywhere, work out the sale where the reserve price exists, and announce it with a [confirmed event](../../simulated-code/events.md).
* **Keep the check close to the code that needs it.** Suppose only the hacker sees a laser grid. If you skip the whole tick when the grid is missing, you also skip the thief's movement.

## Test that nothing leaks

Test with a second machine, because the host sees everything.

1. Play the same match twice, and change only the secret. For example, two players vote 2 and 5, then 5 and 2.
2. On another player's machine, record each frame which hidden parts exist, their values and the HUD, from the moment they join until the reveal.
3. Compare the two recordings at the same ticks. Any difference before the reveal is a leak.
4. Show the secret on purpose once. The comparison has to fail, or your test doesn't look in the right place.

An object with its first values can appear for a moment before the server's answer removes it. That is only a leak if its values depend on the secret.

{% tabs %}
{% tab title="Godot / Godot C#" %}
In a GDScript test, check `row.components` of each entry in `Purr.frame_shown`, from the first frame. A node can keep an old value after the part is hidden. This tests what the game shows, not what is on the network.
{% endtab %}
{% endtabs %}

## Next

* [More about hiding](details.md): card tables, line of sight and HUDs.
* [Cheating: what works and what doesn't](../cheating.md): see what a host could change.
