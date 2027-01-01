---
description: Turn on host migration, so that the match goes on with another player as the host.
---

# When the host leaves

When a player hosts the match and leaves, the match ends for everyone. Turn on **host migration**, and another player's machine takes over instead.

A [Consensus](../consensus.md) room, which you get by default, has no host. The match there goes on by itself, and you don't need this page.

## Turn on host migration

{% tabs %}
{% tab title="Unity" %}
Tick **Host migration** in **Project Settings > PurrNet Cheetah**, under **Match**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Turn on **Project Settings > Cheetah > Host Migration**.
{% endtab %}
{% tab title="Three.js" %}
Add it to the plugin's options in `vite.config.ts`:

```ts
purr({ hostMigration: true })
```
{% endtab %}
{% tab title="Unreal" %}
Turn on **Project Settings > Plugins > PurrNet Cheetah > Host Migration**.
{% endtab %}
{% endtabs %}

To try it, play with two players and close the host. After a moment, the other player goes on playing, as the new host.

## Tell your players

{% tabs %}
{% tab title="Unity" %}
{% code title="HostNotice.cs" %}
```csharp
public class HostNotice : MonoBehaviour
{
    public Text line;

    void OnEnable() => Session.HostChanged += Show;
    void OnDisable() => Session.HostChanged -= Show;

    void Show(bool isMe) =>
        line.text = isMe ? "You're the host now" : "A new host took over";
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="host_notice.gd" %}
```gdscript
extends Label


func _ready() -> void:
	Session.host_changed.connect(_on_host_changed)


func _on_host_changed(is_me: bool) -> void:
	text = "You're the host now" if is_me else "A new host took over"
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="HostNotice.cs" %}
```csharp
public partial class HostNotice : Label
{
    public override void _EnterTree() => Session.HostChanged += Show;
    public override void _ExitTree() => Session.HostChanged -= Show;

    void Show(bool isMe) =>
        Text = isMe ? "You're the host now" : "A new host took over";
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="host_notice.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const line = document.querySelector("#line")!;
Session.onHostChanged((isMe) => {
    line.textContent = isMe ? "You're the host now" : "A new host took over";
});
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Bind to **On Host Changed** of the **Purr Match** subsystem. Its value is true if this player is the new host.
{% endtab %}
{% endtabs %}

## Good to know

* **How long does it take?** If the host leaves from your menu, the new host takes over right away. If the host's game crashes or loses its connection, the others wait 5 seconds first. Change that with the timeout in the [match settings](../settings.md).
* **The old host counts as a player who left.** The match gets `PlayerLeft` for them, and they can join again.
* **It works in rooms with a code,** but not for players who joined by address.

{% tabs %}
{% tab title="Unity" %}
* **It also works with [Lion's `NetworkManager`](../../unity/with-networkmanager.md) or UDP Transport,** if the players can reach each other, such as on one network.
{% endtab %}
{% tab title="Three.js" %}
* **[Time travel](../../testing/time-travel.md) starts again.** The new host's history begins when it takes over.
{% endtab %}
{% endtabs %}

* **Leave it off if your game [hides information](../hiding-state.md) or has an [endless world](../../world/endless-worlds.md).** No player has the whole match there, so nobody can take over. Use a [dedicated server](dedicated-servers.md).

## Next

* [Dedicated servers](dedicated-servers.md): run the match on a machine that no player can close.
* [Session: all calls and events](session.md): show why a player is no longer in the match.
