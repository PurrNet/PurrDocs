---
description: Host and join a match by address, on one network or one machine, with no relay in between.
---

# Your own network, no relay

Instead of a room on the relay, the host can listen on a port of its own, and other machines connect to its address.
Nothing sits between the players. This suits players on the same network (a LAN party, a test on two machines in the
office), two copies of the game on one machine, and a host on the internet that has forwarded its port.

## Host and join by address

{% tabs %}
{% tab title="Unity" %}
With no transport in the scene, call `Session.Open(9000)` on the host, and `Session.Connect("192.168.1.20", 9000)` on
the client, with the host's address. This works with Cheetah alone.

### With Lion's UDP Transport

If you have [PurrNet Lion](../../README.md#cheetah-and-lion) installed, you can also carry the match on its **UDP Transport**, without a `NetworkManager`:

1. Add the **UDP Transport** component to a GameObject in the scene.
2. Make the same calls. `Session.Open()` listens on the transport's **Server Port** (5000 as Lion ships it), and
   `Session.Open(9000)` listens on another. The room is this machine's address on its network, like
   `192.168.1.20:5000`.
3. Another machine joins with that address: `Session.Join("192.168.1.20:5000")`. It can also give a name
   (`host.example`), or an address with no port to use the transport's own.

Nothing else needs wiring. As the game starts, the runner finds the transport and carries the match on it. Until the
game opens or joins a match, nothing listens, and the game plays alone exactly as it does with no transport.

An editor script that adds the UDP Transport names its type `PurrNet.Transports.UDPTransport`.

### On one machine

A built player joins the editor, or another player, at `127.0.0.1` and the host's port. With no transport in the
scene, `Session.Open(port)` listens on that port by itself and `Session.Connect("127.0.0.1", port)` joins it. A test can
host in the editor and start a player with `-batchmode -nographics` that joins it: see
[Testing your game](../../testing/README.md).

### When something goes wrong

If the port is taken by another program, nothing answers at the address, or the host is full,
`PurrRunner.current.message` says so, in words that tell you what to do. A menu hears it as `Session.Disconnected`.
{% endtab %}

{% tab title="Godot" %}
Godot's own UDP can carry the match instead of the relay. Turn it on before the match opens:

{% code title="local_lobby.gd" %}
```gdscript
extends Control


func _ready() -> void:
	Purr.godot_network = true                       # the next match opened or joined goes on Godot's UDP
	Purr.host_found.connect(func(room: String) -> void: Session.join(room))


func _on_host_pressed() -> void:
	Session.open(7777)                              # Session.room becomes "<this machine's address>:7777"


func _on_find_pressed() -> void:
	Purr.find_hosts()                               # hosts on this network, found without typing
```
{% endcode %}

`Purr.find_hosts()` looks for hosts on this network, so players don't have to type anything, and the `host_found` handler above joins
the host it finds. `Purr.find_hosts(false)` stops looking. A machine that knows the address joins with
`Session.join("192.168.1.20:7777")`.

`Purr.bind_address` (on the runner, also in its Inspector) is the address Godot's network listens on. It is `"*"` by
default, meaning every address of the machine, or `"127.0.0.1"` for this machine alone. To run two Godots on one
machine, set `"127.0.0.1"` on both before they open and join (see [Testing your game](../../testing/README.md)).
{% endtab %}

{% tab title="Godot C#" %}
Godot's own UDP can carry the match instead of the relay. Set it on the `Purr` autoload before the match opens:

{% code title="LocalLobby.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class LocalLobby : Control
{
    Node Purr => GetNode("/root/Purr");

    public override void _Ready()
    {
        Purr.Set("godot_network", true);                        // the next match opened or joined goes on Godot's UDP
        Purr.Connect("host_found", Callable.From<string>(room => Session.Join(room)));
    }

    public void Host() => Session.Open(7777);                   // Session.Room becomes "<this machine's address>:7777"
    public void Find() => Purr.Call("find_hosts");              // hosts on this network, found without typing
}
```
{% endcode %}

`find_hosts` looks for hosts on this network, so players don't have to type anything, and the `host_found` handler above joins the
host it finds. `Purr.Call("find_hosts", false)` stops looking. A machine that knows the address joins with
`Session.Join("192.168.1.20:7777")`.

`Purr.Set("bind_address", "127.0.0.1")` makes Godot's network listen on this machine alone. The default, `"*"`, is
every address of the machine. To run two Godots on one machine, set it on both before they open and join.
{% endtab %}

{% tab title="Three.js" %}
Browsers always meet through a relay, so a page can't listen on a port. For a test with two browsers on your own
machine, run a relay locally instead:

1. Set `PURR_HIDDEN=1` and run `npx purr-relay`.
2. Give both pages the loopback address it prints.

[Testing your game](../../testing/README.md) shows how to open the room, join it and check both players. For a local
[dedicated server](dedicated-servers.md), request one match with `CODE/0` and share the resulting `sim.status.room`
with the other players.
{% endtab %}
{% endtabs %}

## Over the internet

A host behind a router has to forward the port (UDP) and give its public address to the other players by hand, because
a machine doesn't know its own public address. If that is more than your players should have to do, use
[a room on the relay](relay-rooms.md) instead.

## Good to know

* Host migration has limits here. See [When the host leaves](when-the-host-leaves.md) for which connections can hand
  the match to another player.
* To join a [dedicated server](dedicated-servers.md), connect to its address too, but with the match number after it.
