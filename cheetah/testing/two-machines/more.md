---
description: Test your game on a slow network, without the internet, when the host leaves, and when two players grab the same thing.
---

# More tests with two players

Start from [the first test with two players](../two-machines.md), and add what your game needs.

## Test a slow network

{% tabs %}
{% tab title="Unity" %}
`purr run` plays several players over a network as bad as you like, without Unity:

```bash
purr run Assets --assets Assets --script two.txt --players 2 --latency 80 --jitter 20 --loss 2
```

See [Run your game without Unity](../../unity/run-without-unity.md#play-with-several-players).
{% endtab %}
{% tab title="Godot / Godot C#" %}
Cheetah has no setting for this in Godot. Use a tool that slows down your computer's network, such as [clumsy](https://jagt.github.io/clumsy/) on Windows, with the UDP port of your test (`47123`).

These numbers in `purr.status` tell you how the connection is doing:

| Key | What it is |
|---|---|
| `ping_ms`, `delay_ticks` | The ping, and how many ticks this player's input waits |
| `verified_tick`, `predicted_tick` | The last tick that the server confirmed, and the last one this player predicted |
| `again_ticks`, `again_rate` | Ticks simulated again after a wrong guess, in all and each second. Normal with other players around |
| `resyncs` | How often this player disagreed with the server. Not 0? [Find the desync](../desync-check.md) |
| `sent_rate`, `received_rate` | Bytes each second |

The editor's **Debugger > Monitors** shows the most important ones under **Purr**.
{% endtab %}
{% tab title="Three.js" %}
Add the delay to the guest's address:

```js
const guest = await open(browsers[1], "?join=" + code + "&latency=80&jitter=10&loss=2");
```

Each way then takes 80 ms and up to 10 ms more, and 2 packets in 100 get lost. `window.sim.status.ping` shows 160 or more after a moment.
{% endtab %}
{% tab title="Unreal" %}
Cheetah has no setting for this in Unreal. Use a tool that slows down your computer's network, such as [clumsy](https://jagt.github.io/clumsy/) on Windows, with the UDP port of your test (`7777`).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
## Test without the internet

Two pages meet on PurrNet's relay. To stay on your computer, start a relay for the test:

{% code title="tests/relay.mjs" %}
```js
import { spawn } from "node:child_process";
import { once } from "node:events";
import { createInterface } from "node:readline";

// Starts a relay on this computer, and gives its address
export async function startRelay() {
    const relay = spawn(process.execPath, ["node_modules/@purrnet/vite/bin/purr-relay.mjs"], {
        env: { ...process.env, PURR_HIDDEN: "1", PORT: "0" },
        stdio: ["ignore", "pipe", "inherit"],
    });
    const [address] = await once(createInterface({ input: relay.stdout }), "line");
    return { address, stop: () => relay.kill() };
}
```
{% endcode %}

Let your page use the relay in its address. Change this in `src/main.ts`:

```ts
const relay = new URLSearchParams(location.search).get("relay");
const sim = await Simulation.load(game, {
    scene, canvas, start: true,
    ...(relay ? { relay, hosting: "player-hosted" } : {}),
});
```

Then start it in your test, and add it to the address of **both** pages. Call `relay.stop()` in `finally`:

```js
const relay = await startRelay();
const suffix = "&relay=" + encodeURIComponent(relay.address);
const host = await open(browsers[0], "?host" + suffix);
```

## Test that the host leaves

With [host migration](../../multiplayer/where-a-match-is-played/when-the-host-leaves.md) on, another player becomes the host. Open three pages, a host and two `guests`, and close the host's browser:

```js
await browsers[0].close();

// One of the others becomes the host
const newHost = await Promise.any(guests.map(async (page) => {
    await page.waitForFunction(() => window.sim.status.server);
    return page;
}));
const other = guests.find((page) => page !== newHost);

// The match goes on: the new host sees the other player move
const from = await newHost.evaluate(() => Math.max(...window.check().filter((m) => !m.mine).map((m) => m.x)));
await other.keyboard.down("ArrowRight");
await newHost.waitForFunction((x) => window.check().some((m) => !m.mine && m.x > x + 1), from);
```

This needs your own relay, as above, or a page with its hosting set to `"player-hosted"`. A Consensus room has no host to lose.

It can take a few seconds until the others notice a closed browser. To test a player who leaves properly, call `Session.leave()` on the page instead.

## Test your dedicated server

1. Build both from the same project: the page with `npm run build`, and the server with `npx purr-server build --release --out server-build`.
2. Start a relay as above. Start the program in `server-build` with `--port 7777 --anonymous`, and with `PURR_HIDDEN=1` and `PURR_RELAY=<the relay's address>` in its environment.
3. Read its error output until a line starts with `purr: server room`. The code is the part before the semicolon.
4. Join with the first page, with `?join=<code>/0`. That asks for a match.
5. When the page is connected, its `status.room` is the code with the match's number. Join with the second page and that room.

`--anonymous` lets players in without an [authenticator](../../multiplayer/who-may-join.md). Leave it out if your game has one.
{% endtab %}
{% tab title="Unity" %}
## Test that the host leaves

With [host migration](../../multiplayer/where-a-match-is-played/when-the-host-leaves.md) on, another player becomes the host. Let a build host, and let the test join it. Then `Kill()` the build, and wait until `PurrRunner.current.status.server` isn't 0. Check that your game still runs.

## Use Lion's UDP Transport

If your scene has one, let both players use it:

* The host calls `Session.Open()`, which listens on the transport's **Server Port**.
* The guest calls `Session.JoinAsync("127.0.0.1:5000")`, with that port.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Test that the host leaves

With [host migration](../../multiplayer/where-a-match-is-played/when-the-host-leaves.md) on, another player becomes the host. Start two guests, let the host quit, and wait in each guest until one has `purr.status.server`. Check that your game still runs.

## Test on two computers, or over the relay

* **Two computers**: leave `bind_address` as it is, and let the guest join the host's address, such as `192.168.1.20:47123`.
* **PurrNet's relay**: leave out `godot_network` and `bind_address`. The host calls `Session.open()`, and passes `Session.room` to the guest's command line. The guest calls `Session.join(room)`.

## Look for a stutter when a player joins

Measure the longest frame while a guest joins. Connect this before you open the match, and print `longest_us` after the join:

```gdscript
var previous_us := -1
var longest_us := 0


func _measure() -> void:    # process_frame.connect(_measure)
	var now := Time.get_ticks_usec()
	if previous_us >= 0:
		longest_us = maxi(longest_us, now - previous_us)
	previous_us = now
```
{% endtab %}
{% endtabs %}

## Test two players who grab the same thing

Test the rule and the network apart. Two keys pressed together can still arrive in different ticks, so a race between two windows shows nothing about your rule.

1. **The rule, with one player.** Let one simulated method try both grabs in the same tick, in both orders. Check that only the first one gets the item.
2. **The network, with two.** Hold the grab key on both. Let the match say who won in an [event](../../simulated-code/events.md), and check that both players see the same verified winner.

## Next

* [Check that both players have the same world](same-world.md): compare every value in one line.
* [Find a desync](../desync-check.md): when a character snaps back or a shot vanishes.
