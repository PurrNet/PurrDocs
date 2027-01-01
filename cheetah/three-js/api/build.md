---
description: "API reference of Cheetah for the web. Build the game with Vite, and run its dedicated server."
---

# Vite plugin and server

To learn how to use this, read [Dedicated servers](../../multiplayer/where-a-match-is-played/dedicated-servers.md).

## @purrnet/vite

### buildDedicatedServer

`buildDedicatedServer(options: BuildServerOptions): Promise<BuiltServer>`

Builds a project's simulated TypeScript into a native dedicated server.

### BuildServerOptions

`interface BuildServerOptions`

Simulation settings override the production build's purr(...) options in vite.config.

| Property | What it is |
|---|---|
| `root: string` | Project folder with `tsconfig.json`. |
| `outDir?: string` | Folder for the server executable and generated source. Default: `<root>/dist/server`. |
| `title?: string` | The game's name. Default: the name in `package.json`, or `"game"`. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `pixels?: boolean` | The match counts in the page's pixels, y down. Default: false, which is in meters, y up. |
{% endversion %}

| Property | What it is |
|---|---|
| `tickRate?: number` | Match ticks per second. Default: 60. |
| `maxPlayers?: number` | Most players in a match. Default: 16. |
| `timeout?: number` | Seconds a silent player stays in the match before the server drops them. Default: 5. |
| `maxRewind?: number` | Seconds of collider history for lag compensation. `0` turns it off. |

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `prediction?: "rollback" \| "delay" \| "owned"` | How clients keep up: `"rollback"`, `"delay"` or `"owned"`. Default: `"rollback"`. |
| `predictionRange?: number` | With `"rollback"`, how far from their own entities clients predict, in world units. Default: everything. |
{% endversion %}

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `earlyInputs?: boolean` | With `"rollback"`, players hear each other's inputs a little before the tick they're for. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `hostMigration?: boolean` | Move the match to another player when the host leaves. |

{% version range=">=0.52.0" %}
| Property | What it is |
|---|---|
| `propagateOwnership?: boolean` | Give an entity's owner to its children too. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `authenticator?: string \| false` | The module that checks who joins, like "./src/auth.ts". It runs in its own program beside the server. Default: the `authenticator` in vite.config. `false` builds a server with no check. |
| `purr?: string` | Path to `purr`. Default: `PURR_COMMAND`, the version this package downloads, or `PATH`. |
| `mode?: "debug" \| "release" \| "distribution"` | Build mode: `"debug"` (default), `"release"` (optimized, keeps symbols) or `"distribution"` (optimized and stripped). |
| `system?: "windows" \| "linux" \| "macos"` | The system the server runs on (default: this machine's). `"linux"` builds on any system, for x86-64 with glibc 2.31 or newer (Ubuntu 20.04, Debian 11). `"windows"` and `"macos"` build only on that system. |
| `dryRun?: boolean` | Only write `<outDir>/source/game.purr`, without building the server. |

### BuiltServer

`interface BuiltServer`

What [`buildDedicatedServer`](#builddedicatedserver) made.

| Property | What it is |
|---|---|
| `executable: string` | Path to the server program. Give it to [`spawnDedicatedServer`](#spawndedicatedserver). |
| `purrFile: string` | Path to the generated `game.purr`. |
| `outDir: string` | The folder it was built in. |
| `authenticator: string` | The module the server checks who joins with, "" for none. |

### default

`default(options: PurrOptions = {}): Plugin`

The Vite plugin: builds the project's simulated classes into the game as you save, and for `vite build`.

### PurrOptions

`interface PurrOptions`

What the `purr(...)` plugin takes in vite.config.

| Property | What it is |
|---|---|
| `out?: string` | Folder for the generated module the page imports, relative to the project root. Default: "src/game". |
| `mode?: "debug" \| "release" \| "distribution"` | Build mode: "debug" (the dev server's default), "release" (optimized, keeps names) or "distribution" (`vite build`'s default, optimized and smallest). |
| `purr?: string` | Path to purr, to use one other than the version this package downloads. |
| `title?: string` | The game's name. Default: the name in package.json. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `pixels?: boolean` | The match counts in the page's pixels, y down, as Phaser and PixiJS do: a sprite's place on the page is its place in the match, and a meter is 100 pixels to [`Physics2D`](physics-2d.md#physics2d). For 2D games. Default: false, which is in meters, y up. |
{% endversion %}

| Property | What it is |
|---|---|
| `tickRate?: number` | Match ticks per second. Default: 60. |
| `maxPlayers?: number` | Most players in a match. Default: 16. |
| `timeout?: number` | Seconds a silent player stays in the match before they're dropped, and that players wait for a silent host. Default: 5. |

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `lateJoiners?: "checked" \| "always-checked" \| "never-checked"` | How a player who joins a Consensus match under way gets its state. `"checked"`: their page plays every tick since the start itself, so a cheater can't give them a false one, and takes a player's copy only if that would take longer than `lateJoinLimit`. `"always-checked"` never takes a copy, however long the join takes. `"never-checked"` takes one right away, for the fastest joins. `Simulation.load({ lateJoiners })` overrides it. Default: `"checked"`. |
| `lateJoinLimit?: number` | With `lateJoiners: "checked"`, how many seconds playing the match from its start may take, from 1 to 3600. Default: 20. |
{% endversion %}

| Property | What it is |
|---|---|
| `maxRewind?: number` | Seconds of collider history for lag compensation. `0` turns it off. |

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `prediction?: "rollback" \| "delay" \| "owned"` | How clients keep up. `"rollback"` guesses other players' inputs and runs ticks again when a guess was wrong, `"delay"` never guesses and delays input until it reaches the host in time, and `"owned"` predicts what this player owns (and its children) and shows everything else from the host's confirmed ticks. Default: `"rollback"`. |
| `predictionRange?: number` | With `prediction: "rollback"`, how far from this player's entities a client predicts, in world units. Entities farther away show their last confirmed state. Default: everything is predicted. |
{% endversion %}

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `earlyInputs?: boolean` | With `prediction: "rollback"`, players hear each other's inputs a little before the tick they're for, as they reach the host or the relay. Clients then guess less and other players look more up to date. `false` turns it off, for a game where a changed client that sees an input a moment early would be unfair. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `hostMigration?: boolean` | Move the match to another player when the host leaves. Needs PurrLay or a relay, and can't be used with hidden state. |

{% version range=">=0.52.0" %}
| Property | What it is |
|---|---|
| `propagateOwnership?: boolean` | Give an entity's owner to its children too, and take it from them with it. `false` leaves each child's its own. Default: true. |
{% endversion %}

| Property | What it is |
|---|---|
| `authenticator?: string` | The module that checks who joins, like "./src/auth.ts". It exports a class that extends [`MatchAuthenticator`](session.md#matchauthenticator). Without it, anyone can join. Dedicated servers built with purr-server use the same one. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `telemetry?: boolean` | Sends PurrNet anonymous usage data, such as Cheetah's version and how many players a match has. Never names, room codes or anything a player types. The built game sends it too. Default: true. |
{% endversion %}

### RunServerOptions

`interface RunServerOptions`

How a built server runs.

| Property | What it is |
|---|---|
| `executable: string` | Path to the server built by [`buildDedicatedServer`](#builddedicatedserver). |
| `port?: number` | UDP port to listen on, from 1 to 65535. Default: 7777. |
| `room?: string` | Room label. The server gets its room code from PurrLay or `relay` and prints `purr: server room <CODE>; join <CODE>/0 to request a match` on stderr. |
| `relay?: string` | PurrLay balancer (`https://...`) or relay (`ws://` or `wss://`), passed as `PURR_RELAY`. |
| `projectKey?: string` | PurrLay project key, passed as `PURR_PROJECT_KEY`. |
| `maxPlayers?: number` | Most players connected at once (`--max-connections`), from 1 to 65536. |
| `maxMatches?: number` | Most matches running at once (`--max-matches`), from 1 to 4096. |
| `anonymous?: boolean` | Let players create and join matches without signing in (`--anonymous`). Default: true, unless the server was built with an authenticator. |
| `udpOnly?: boolean` | Listen on UDP only, without opening a relay room (`--udp-only`). |
| `frames?: number` | Stop after `n` server updates (`--frames`). Needed with `PURR_HIDDEN=1`. |
| `recordMatches?: string` | Folder to record each match in, as `<run>-<match>.recording` (`--record-matches`). |
| `env?: Record<string, string>` | Extra environment variables for the server. |

### serverArgs

`serverArgs(options: RunServerOptions): string[]`

Command line arguments for a dedicated server. [`serverEnv`](#serverenv) gives the relay and project key settings.

### serverEnv

`serverEnv(options: RunServerOptions): NodeJS.ProcessEnv`

Environment for a dedicated server: `process.env`, `relay` (`PURR_RELAY`), `projectKey` (`PURR_PROJECT_KEY`) and `env`.

### spawnDedicatedServer

`spawnDedicatedServer(options: RunServerOptions): ChildProcess`

Starts a built dedicated server with `stdio: "pipe"`.
