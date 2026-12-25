---
description: Host and join a match by address, on one network or one machine, with no relay in between.
---

# Your own network

Players can connect straight to the host's address, with no relay in between. This suits a LAN party, a test on two machines in the office, or two copies of the game on one machine.

The host listens on a *port*, a number that others give together with the host's address.

## Host and join by address

{% tabs %}
{% tab title="Unity" %}
With no transport in the scene:

1. On the host, call `Session.Open(9000)`.
2. On the other machine, call `Session.Connect("192.168.1.20", 9000)` with the host's address.

### On one machine

Use the address `127.0.0.1`. The host calls `Session.Open(port)`, and the second game calls `Session.Connect("127.0.0.1", port)`. A built player can join the editor or another player this way.

A test can host in the editor and start a player with `-batchmode -nographics` that joins it. See [Testing your game](../../testing/README.md).

### With Lion's UDP Transport

If you have [PurrNet Lion](../../README.md#cheetah-and-lion) installed, its **UDP Transport** can carry the match, without a `NetworkManager`:

1. Add the **UDP Transport** component to a GameObject in the scene. The runner finds it as the game starts.
2. On the host, call `Session.Open()`. It listens on the transport's **Server Port** (5000 as Lion ships it). `Session.Open(9000)` listens on another port. The room is this machine's address on its network, like `192.168.1.20:5000`.
3. On another machine, call `Session.Join("192.168.1.20:5000")`. You can also give a name (`host.example`), or an address with no port to use the transport's own.

Until the game opens or joins a match, nothing listens and the game plays alone.

An editor script that adds the UDP Transport names its type `PurrNet.Transports.UDPTransport`.

### When something goes wrong

`PurrRunner.current.message` tells you what happened and what to do when:

* another program has the port
* nothing answers at the address
* the host is full

A menu hears it as `Session.Disconnected`.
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

`Purr.find_hosts()` looks for hosts on this network, so players don't have to type anything. The `host_found` handler joins the host it finds. `Purr.find_hosts(false)` stops looking.

If you know the address, join with `Session.join("192.168.1.20:7777")`.

### On one machine

To run two Godots on one machine, set `Purr.bind_address` to `"127.0.0.1"` on both, before they open and join. See [Testing your game](../../testing/README.md).

`Purr.bind_address` is the address Godot's network listens on. It is also in the runner's Inspector. The default, `"*"`, means every address of the machine. `"127.0.0.1"` means this machine alone.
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

`find_hosts` looks for hosts on this network, so players don't have to type anything. The `host_found` handler joins the host it finds. `Purr.Call("find_hosts", false)` stops looking.

If you know the address, join with `Session.Join("192.168.1.20:7777")`.

### On one machine

To run two Godots on one machine, call `Purr.Set("bind_address", "127.0.0.1")` on both, before they open and join. Godot's network then listens on this machine alone. The default, `"*"`, means every address of the machine.
{% endtab %}

{% tab title="Three.js" %}
Browsers always meet through a relay, so a page can't listen on a port. To test with two browsers on your own machine, run a relay locally:

1. Set `PURR_HIDDEN=1` and run `npx purr-relay`.
2. Give both pages the loopback address it prints.

[Testing your game](../../testing/README.md) shows how to open the room, join it and check both players. For a local [dedicated server](dedicated-servers.md), request one match with `CODE/0` and share the resulting `sim.status.room` with the other players.
{% endtab %}
{% tab title="Unreal" %}
Get `UPurrMatch` from the Game Instance: `GetGameInstance()->GetSubsystem<UPurrMatch>()`.

* **On the host**, call `Match->Open(9000)`. It listens on that port.
* **On the other machine**, call `Match->ConnectTo(TEXT("192.168.1.20"), 9000)`, with the host's address.

The port is 7777 if you leave it out. On one machine, use the address `127.0.0.1`.

`Open` also opens a room on the relay, so others can still join with its code. If a join fails, `OnDisconnected` says why.
{% endtab %}
{% endtabs %}

## Over the internet

A host behind a router has to do two things:

1. Forward the port (UDP) in the router.
2. Give its public address to the other players by hand. A machine doesn't know its own public address.

If that is too much to ask of your players, use [a relay room](relay-rooms.md) instead.

## Next

* [When the host leaves](when-the-host-leaves.md): which connections can hand the match to another player.
* [Dedicated servers](dedicated-servers.md): you join these by address too, with the match number after it.
