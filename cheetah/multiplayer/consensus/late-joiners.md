---
description: Choose how a player who joins a Consensus match late gets its state, and show a progress bar while they join.
---

# When someone joins late

A player who joins in the middle of a match needs everything that happened so far. If another player just sent it, a cheater could send a changed match.

So in a [Consensus room](../consensus.md), the new player's machine replays the match from its start. This happens in the background, much faster than it was played.

{% version range=">=0.58.0" %}
## Choose between fast and safe

A long match takes a while to replay. With **Late Joiners**, you choose what matters more:

| Late Joiners | What the new player's machine does | Good for |
|---|---|---|
| **Checked**, the default | Replays the match. If that would take longer than 20 seconds, it copies the match from another player. If two or more players have the same match, it copies that right away | Most games |
| **Always Checked** | Replays the match, however long it takes | Competitive games |
| **Never Checked** | Copies the match from another player right away | Games among friends |

Each player's own game decides this. A cheater who opens the room can't change it for the others.

{% tabs %}
{% tab title="Unity" %}
Set it in **Project Settings > PurrNet Cheetah**, under **Match**. The 20 seconds are the **Late Join Limit** there.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set it in **Project Settings > Cheetah**. The 20 seconds are the **Late Join Limit** there.
{% endtab %}
{% tab title="Three.js" %}
Set it in `vite.config.ts`. The 20 seconds are `lateJoinLimit`:

```ts
purr({ lateJoiners: "always-checked" })
```
{% endtab %}
{% tab title="Unreal" %}
Set it in **Project Settings > Plugins > PurrNet Cheetah**. The 20 seconds are the **Late Join Limit** there.
{% endtab %}
{% endtabs %}

## Show the progress of a join

This menu shows a progress bar while a player joins. It also always replays the match, as a ranked game should:

{% tabs %}
{% tab title="Unity" %}
{% code title="RankedMenu.cs" %}
```csharp
public class RankedMenu : MonoBehaviour
{
    public Slider bar;

    public void Join(string code)
    {
        PurrRunner.current.lateJoiners = PurrLateJoiners.AlwaysChecked;
        Session.Join(code);
    }

    // From 0 to 1. It's 1 when the player is in the match
    void Update() => bar.value = PurrRunner.current.joinProgress;
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="ranked_menu.gd" %}
```gdscript
extends ProgressBar   # with a Max Value of 1


func join(code: String) -> void:
	Purr.late_joiners = PurrRunner.LateJoiners.ALWAYS_CHECKED
	Session.join(code)


# From 0 to 1. It's 1 when the player is in the match
func _process(_delta: float) -> void:
	value = Session.join_progress
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="RankedMenu.cs" %}
```csharp
public partial class RankedMenu : ProgressBar   // with a Max Value of 1
{
    public void Join(string code)
    {
        Session.LateJoiners = LateJoiners.AlwaysChecked;
        Session.Join(code);
    }

    // From 0 to 1. It's 1 when the player is in the match
    public override void _Process(double delta) => Value = Session.JoinProgress;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
sim.lateJoiners = "always-checked";
Session.join(code);

// Each frame, from 0 to 1. It's 1 when the player is in the match
bar.value = sim.status.joinProgress;
```
{% endtab %}
{% tab title="Unreal" %}
There are Blueprint nodes for these too:

```cpp
Match()->SetLateJoiners(EPurrLateJoiners::AlwaysChecked);
Match()->Join(Code);

// Each frame, from 0 to 1. It's 1 when the player is in the match
Bar->SetPercent(Match()->GetJoinProgress());
```
{% endtab %}
{% endtabs %}

## Good to know

With **Always Checked**, a join fails in two cases. The message tells the player why:

* **The match has gone on for too long.** The relay keeps the input of a match for a few hours. With 16 players who aim with the mouse all the time, that's about two and a half hours. With fewer players, it's much longer.
* **Their machine is too slow** to ever catch up with the match.
{% endversion %}

{% version range="<0.58.0" %}
If the match has gone on for more than about ten minutes, the new player's machine copies it from another player instead. You can't change this in this version.
{% endversion %}

## Next

* [Cheating](../cheating.md): what a cheater can and can't do.
* [Ranked matches](../ranked-matches.md): choose who plays.
