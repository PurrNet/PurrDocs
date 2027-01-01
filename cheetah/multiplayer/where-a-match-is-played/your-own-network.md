---
description: Let players on the same network join by the host's address, with no relay in between.
---

# Play on a local network (LAN)

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
Players on the same network can join the host's machine directly, by its address. The match then doesn't go through PurrNet's relay.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Host and join by address

{% code title="LanMenu.cs" %}
```csharp
public class LanMenu : MonoBehaviour
{
    public InputField address;
    public Text line;

    public async void Host()
    {
        var result = await Session.OpenAsync(7777);
        line.text = result.ok ? "Hosting" : result.message;
    }

    public async void Join()
    {
        line.text = "Joining...";
        var result = await Session.ConnectAsync(address.text);
        line.text = result.ok ? "Joined" : result.message;
    }
}
```
{% endcode %}

`7777` is the port that the host listens on. If you use another one, give it to both: `Session.ConnectAsync(address.text, 9000)`.
{% endtab %}
{% tab title="Godot" %}
## Host and join by address

{% code title="lan_menu.gd" %}
```gdscript
extends Control

@onready var address := $Address as LineEdit
@onready var line := $Line as Label


func _on_host_pressed() -> void:
	var result := await Session.open_async(7777)
	line.text = "Hosting" if result.ok else result.message


func _on_join_pressed() -> void:
	line.text = "Joining..."
	var result := await Session.connect_to_async(address.text)
	line.text = "Joined" if result.ok else result.message
```
{% endcode %}

`7777` is the port that the host listens on. If you use another one, give it to both: `Session.connect_to_async(address.text, 9000)`.
{% endtab %}
{% tab title="Godot C#" %}
## Host and join by address

{% code title="LanMenu.cs" %}
```csharp
public partial class LanMenu : Control
{
    LineEdit Address => GetNode<LineEdit>("Address");
    Label Line => GetNode<Label>("Line");

    public async void Host()
    {
        var result = await Session.OpenAsync(7777);
        Line.Text = result.Ok ? "Hosting" : result.Message;
    }

    public async void Join()
    {
        Line.Text = "Joining...";
        var result = await Session.ConnectToAsync(Address.Text);
        Line.Text = result.Ok ? "Joined" : result.Message;
    }
}
```
{% endcode %}

`7777` is the port that the host listens on. If you use another one, give it to both: `Session.ConnectToAsync(Address.Text, 9000)`.
{% endtab %}
{% tab title="Three.js" %}
Browsers can't join each other by address: they always meet on a relay. To play on a network without internet, run a relay of your own:

1. On one computer, run `npx purr-relay`. It prints its address, such as `ws://192.168.1.20:5280`.
2. Give that address to `Simulation.load`:

```ts
await Simulation.load(game, {
    hosting: "player-hosted",
    relay: "ws://192.168.1.20:5280",
});
```

3. Run `npx vite --host`, and open the address that it prints on both computers.

Now [host and join with a room code](../where-a-match-is-played.md) as usual. Take both options out before you release: with them, players on other networks can't join.
{% endtab %}
{% tab title="Unreal" %}
## Host and join by address

In a Blueprint, use **Open Match** with **Port** `7777` on the host, and **Connect To Match** with the host's **Address** on the others.

In C++, with the [menu's](../where-a-match-is-played.md#write-your-own-menu) `Match()`:

```cpp
Match()->Open(7777);                      // on the host
Match()->ConnectTo(TEXT("192.168.1.20")); // on the others
```

`7777` is the port that the host listens on. If you use another one, give it to both: `ConnectTo(Address, 9000)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
**What is the host's address?** On Windows, run `ipconfig` in a terminal on the host and look for **IPv4 Address**. It looks like `192.168.1.20`. On the same computer, use `127.0.0.1`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Find a game without typing an address

Godot's own networking can find hosts on the network. Turn on `godot_network` before you host or join:

{% code title="lan_finder.gd" %}
```gdscript
extends Control


func _ready() -> void:
	Purr.godot_network = true
	Purr.host_found.connect(_on_host_found)


func _on_host_pressed() -> void:
	Session.open(7777)


func _on_find_pressed() -> void:
	Purr.find_hosts()


func _on_host_found(room: String) -> void:
	Purr.find_hosts(false)   # stop looking
	Session.join(room)
```
{% endcode %}

This joins the first game it finds. With `godot_network` on, players can't join with a room code.
{% endtab %}
{% tab title="Godot C#" %}
## Find a game without typing an address

Godot's own networking can find hosts on the network. Turn on `godot_network` before you host or join:

{% code title="LanFinder.cs" %}
```csharp
public partial class LanFinder : Control
{
    Node Purr => GetNode("/root/Purr");

    public override void _Ready()
    {
        Purr.Set("godot_network", true);
        Purr.Connect("host_found", Callable.From<string>(Found));
    }

    public void Host() => Session.Open(7777);
    public void Find() => Purr.Call("find_hosts");

    void Found(string room)
    {
        Purr.Call("find_hosts", false);   // stop looking
        Session.Join(room);
    }
}
```
{% endcode %}

This joins the first game it finds. With `godot_network` on, players can't join with a room code.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
## Good to know

* **Nobody can reach the host?** Allow your game through the firewall on the host's computer.
* **The match ends when the host leaves.** Even with a [Hosting Mode](../README.md#hosting-mode) of Consensus, opening on a port makes your machine the host.
* **Players elsewhere can join too.** The host still gets a room code.
* **It also works over the internet,** if the host forwards the UDP port in their router and sends everyone their public address. A [room code](../where-a-match-is-played.md) is easier.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **Do you have PurrNet Lion?** Its **UDP Transport** can carry the match. Add the component to a GameObject. `Session.Open()` then listens on its **Server Port**, and others join with `Session.Join("192.168.1.20:5000")`. You don't need a `NetworkManager`.
{% endtab %}
{% endtabs %}

## Next

* [Dedicated servers](dedicated-servers.md): run the match on a machine without a player.
* [Host, join and leave](../where-a-match-is-played.md): play over the internet with a room code.
