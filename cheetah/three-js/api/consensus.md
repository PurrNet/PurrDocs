---
description: "API reference of Cheetah for the web. Make ranked matches from your own server, and read who won."
version: ">=0.51.0"
---

# Consensus from your server

To learn how to use this, read [Ranked matches: choose who plays](../../multiplayer/ranked-matches.md) or [Check every match automatically](../../multiplayer/check-every-match.md).

## @purrnet/consensus

### Check

`interface Check`

What a match came to when it was run again.

| Property | What it is |
|---|---|
| `status: "finished" \| "unfinished" \| "changed" \| "unknown-build" \| "failed"` | - `finished`: the game finished the match, so its result is final. - `unfinished`: its inputs end before the game finished it. The result is how it stood. - `changed`: the players changed the game's code on the way, and another build has the rest. - `unknown-build`: there is no replay file of its build. With `checkHere` that is a build you didn't release. - `failed`: it isn't a match of its build, or it took too long or too much memory. `reason` says which. |
| `result: unknown` | The game's result, each player in it by the ID you made the match with, or by the number of their [`PlayerID`](match.md#playerid) in a room anyone could join. Null for a game that marks none. |
| `ticks: number` | How many ticks ran. |
| `reason: string \| null` | Why, for `failed`. |

### CheckUsage

`interface CheckUsage`

What purrnet.dev's checks of the project took this month (UTC).

| Property | What it is |
|---|---|
| `month: string` | Like `2026-12`. |
| `checks: number` | How many matches were checked. |
| `seconds: number` | How many seconds they kept a processor busy. |
| `limit: number \| null` | The most seconds the project has a month, or null for no limit. |
| `waiting: number` | How many of its matches wait for their check. |

### ConsensusError

`class ConsensusError extends Error`

purrnet.dev refused or couldn't be reached. `again` says whether the same request may work later.

| Property | What it is |
|---|---|
| `status: number` | The answer's status, or 0 for none. |
| `again: boolean` | Whether the same request may work later. |

### ConsensusMatch

`interface ConsensusMatch`

A match as purrnet.dev keeps it. The fields from `endedAt` on are null while it's being played, and all it has of being played is null before that.

| Property | What it is |
|---|---|
| `id: string` | purrnet.dev's ID of the match. |
| `name: string \| null` | Your name for a match you made. Null for a room anyone could join. |
| `players: string[] \| null` | The players you made it for, the first being player 1. Null for a room anyone could join. |
| `room: string` | The room's name or code, as [`Session.join`](session.md#session) takes it. |
| `status: "waiting" \| "playing" \| "ended" \| "expired" \| "lost"` | One you made is `waiting` until somebody comes, `expired` when nobody did, and `lost` when it was played and its inputs couldn't be kept. |
| `ending: "farewell" \| "lost" \| "limit" \| "stopped" \| null` | Why there are no more ticks: `stopped` is a relay that shut down or crashed. It's about the room: a match can be finished and `lost`. |
| `build: string \| null` | The simulation's ID. Null before a match you made for any build is played. |
| `seats: number \| null` | How many players it has room for. |
| `seed: number \| null` | The number its randomness starts from. |
| `startedAt: string \| null` | When its first tick ran, like `2026-12-31T20:15:00.000Z`. |
| `endedAt: string \| null` | When its last tick ran. |
| `ticks: number \| null` | How many ticks were played. |
| `tickRate: number \| null` | Ticks a second. |
| `inputs: { format: number; parts: number; bytes: number; sha256: string } \| null` | What purrnet.dev keeps of the players' inputs: how many parts, how big, and their hash. |
| `replayFile: boolean` | Whether purrnet.dev has the replay file its build sent. |
| `check: HostedCheck \| null` | What purrnet.dev's check came to, or null when nobody asked for one. |

### ConsensusServer

`class ConsensusServer`

Consensus from your own servers: makes matches for your players, reads the project's matches, and finds out what each one came to.

| Method | What it does |
|---|---|
| `create(match: NewMatch): Promise<MadeMatch>` | Makes a match for the players you name, with a pass for each. The same name and players again give the same match and passes, so after a [`ConsensusError`](#consensuserror) whose `again` is true just make it again. |
| `named(name: string): Promise<ConsensusMatch \| null>` | The match you made with that name, or null. |
| `list({ after, limit }: { after?: string \| null; limit?: number } = {}): Promise<{ matches: ConsensusMatch[]; next: string \| null; more: boolean }>` | The finished matches after [`after`](attributes.md#after), oldest first. Store `next` and ask with it the next time: it's the same while nothing is new. `more` says another page is ready now. |
| `ofRoom(room: string): Promise<ConsensusMatch[]>` | Every match a room's name has had, the newest first. One being played is with them. |
| `match(id: string): Promise<ConsensusMatch \| null>` | One match, or null when the project has none of that ID. |
| `setWebhook(url: string): Promise<Webhook>` | Has purrnet.dev tell your server at `url` of each match once it's over, so it needn't keep asking for the list, and again once a check you asked for is done. A project has one address. [`readWebhook`](#readwebhook) reads what comes to it. |
| `webhook(): Promise<Webhook \| null>` | The address and its secret, or null when none is set. |
| `removeWebhook(): Promise<void>` | Stops telling your address of matches. |
| `askCheck(match: ConsensusMatch \| string): Promise<ConsensusMatch>` | Asks purrnet.dev to run a match that ended again, and doesn't wait for it. The match's `check` says what it came to once it's done, and your webhook is told. Asking twice is one check, and one that `failed` is tried again. |
| `check(match: ConsensusMatch \| string, seconds = 600): Promise<Check>` | Has purrnet.dev run a match that ended again, and waits for what it came to, for `seconds` at most. Mostly that's a few seconds. It throws a [`ConsensusError`](#consensuserror) when purrnet.dev refuses, doesn't answer or takes longer. |
| `usage(): Promise<CheckUsage>` | What the project's checks took this month. |
| `inputs(match: ConsensusMatch): Promise<Uint8Array>` | The inputs the relay signed for a match that ended. |
| `replayFile(match: ConsensusMatch): Promise<Uint8Array \| null>` | The replay file the match's build sent to purrnet.dev, or null when it has none. |
| `checkHere(match: ConsensusMatch): Promise<Check>` | Runs a match that ended again on this machine, with the replay file you have of its build in `replays`, and says what it came to. Whatever a match holds is a `status`, so a bad one never stops a server that goes through them. It throws when purrnet.dev doesn't answer ([`ConsensusError`](#consensuserror)), or when a replay file of yours can't be read. |

### ConsensusServerOptions

`interface ConsensusServerOptions`

What `new ConsensusServer()` takes.

| Property | What it is |
|---|---|
| `secretKey: string` | The project's secret key (`sk_`), from its API keys page. On your own servers only. |
| `replays?: string \| ((build: string) => Uint8Array \| null \| Promise<Uint8Array \| null>)` | For `checkHere` alone: the replay files of the builds you released. A folder with each as `<simulation ID>.prw`, or a function that gives one's bytes and null for a build that isn't yours. |
| `seconds?: number` | For `checkHere` alone: the most seconds one match may run. 300 when left out. |
| `site?: string` | purrnet.dev, unless a test has its own. |

{% version range=">=0.54.0" %}
### Control

`interface Control`

A field a player can send.

| Property | What it is |
|---|---|
| `name: string` | What you call it by: the field's name, or in Unity and Godot what your code reads there, like `jump.performed`. |
| `type: string` | `bool`, `int`, `float`, `float2`, `quaternion`, `string`, `enum`, `flags`, `player`, `entity`, `struct`, `list`, `array`, `camera`... |
| `values?: string[]` | The members of an `enum` or of `flags`. |
| `of?: Omit<Control, "name">` | What a `list` or an `array` holds. |
| `length?: number` | How many an `array` holds. |
| `fields?: Control[]` | The fields of a `struct`. |
| `optional?: boolean` | Whether it may be left out. |
{% endversion %}

{% version range=">=0.54.0" %}
### Controls

`interface Controls`

What a player of the game can do.

| Property | What it is |
|---|---|
| `players: number` | The seats a match has. |
| `tickRate: number` | The game's own ticks a second. |
| `input: Control[]` | The input's fields, and the keys, buttons and sticks the match's code reads, like `keyboard.space`. Empty for a game played with commands alone. |
| `commands: { name: string; fields: Control[] }[]` | The commands a player can send, and what each one takes. |
{% endversion %}

{% version range=">=0.54.0" %}
### Fields

`type Fields`

Values by the names of their fields.
{% endversion %}

### HostedCheck

`interface HostedCheck extends Omit<Check, "status" | "ticks">`

A check of purrnet.dev's. It's `waiting` until a machine there ran it, and has no `ticks`, `checkedAt` or `seconds` before.

| Property | What it is |
|---|---|
| `status: "waiting" \| Check["status"]` | What the match came to, or `waiting`. |
| `ticks: number \| null` | How many ticks ran. |
| `askedAt: string` | When the check was asked for. |
| `checkedAt: string \| null` | When it was done. |
| `seconds: number \| null` | How long it kept a processor busy. |

### MadeMatch

`interface MadeMatch extends ConsensusMatch`

A match you made, with the passes its players join with.

It has everything [`ConsensusMatch`](#consensusmatch) has, and:

| Property | What it is |
|---|---|
| `passes: Record<string, string>` | Each player's pass by their ID. It's the code their game joins with, and whoever has it is that player: send it to them alone, over your own login. |

### NewMatch

`interface NewMatch`

A match to make for players your matchmaker put together.

| Property | What it is |
|---|---|
| `name: string` | Your own name for it, 1 to 128 characters. Each match needs another. |
| `players: string[]` | 1 to 64 of your player IDs, in the order of their [`PlayerID`](match.md#playerid). IDs that say nothing on their own, never an email. |
| `region?: string` | Where its room opens, like `france`. The region nearest the player who comes first when left out. |
| `build?: string` | The only simulation ID it can be played with. |
| `expiresIn?: number` | How many seconds the passes can open its room for, 60 to 604800. An hour when left out. |

{% version range=">=0.54.0" %}
### NewPlay

`interface NewPlay`

How a new match starts.

| Property | What it is |
|---|---|
| `players?: number \| number[]` | Who is in the match from its first tick: that many, from player 1 on, or their numbers. 1 when left out. |
| `seed?: number` | From 1 to 2147483647. 1 when left out. |
| `tickRate?: number \| null` | The game's own when left out. |
{% endversion %}

{% version range=">=0.54.0" %}
### PlayableBuild

`class PlayableBuild`

A build of the game that matches can be played in: its replay file (`.prw`), made by `purr replay`.

| Property | What it is |
|---|---|
| `controls: Controls` | What a player can do in it, by the names the game's code has. |

| Method | What it does |
|---|---|
| `static load(file: Uint8Array): Promise<PlayableBuild>` | Reads a replay file. Throws when it isn't one, or is of a version of Cheetah whose matches can only be watched. |
| `start({ players = 1, seed = 1, tickRate }: NewPlay = {}, options?: PlayOptions): PlayedMatch` | A new match, before its first tick. Whoever is in it is controlled from the start, and holds nothing. |
| `resume(match: Recorded, inputs: Uint8Array, options?: PlayOptions): PlayedMatch` | A recorded match, before its first tick. Its players do what they did, until you `control` one. `match` and its `inputs` are what [`ConsensusServer`](#consensusserver) gives, or a [`PlayedMatch`](#playedmatch)'s `recording()`. |
{% endversion %}

{% version range=">=0.54.0" %}
### PlayedMatch

`class PlayedMatch`

A match between two ticks. A player is their [`PlayerID`](match.md#playerid)'s number, from 1. Each call that can't be done throws why.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `new PlayedMatch(guest: Guest, controls: Controls, of: Omit<ReplayMatch, "ticks" \| "inputs">, options: PlayOptions = {})` | @internal |

| Property | What it is |
|---|---|
| `controls: Controls` | What a player can do in it. |
| `tick: number` | How many ticks have run. |
| `hash: bigint` | The match's hash after the last tick: the same for the same match on every machine. 0 before the first. |
| `finished: boolean` | Whether the game finished the match. It has no more ticks then. |
| `recordingOver: boolean` | Whether the recording has no more ticks, or there is none. Whoever followed it let go of everything, and is still there. |
| `players: number[]` | Who is in the match. |
| `controlled: number[]` | Who you control. |

| Method | What it does |
|---|---|
| `control(player: number): this` | Takes a player over from the next tick on. They let go of whatever they held, and what they did in the recording from here no longer counts. One who isn't in the match joins it. |
| `follow(player: number): this` | Gives a player back to the recording, which goes on as if they had never been taken. Where they are in the match stays. |
| `leave(player: number): this` | Has a player you control leave the match, as one who quits. `control` brings them back. |
| `input(player: number, fields: Fields): this` | What a player you control holds from the next tick on, until you say otherwise: `{ move: [1, 0], jump: true }`. Fields you leave out stay as they are. |
| `command(player: number, name: string, values: Fields = {}, target: string \| null = null): this` | Sends a command as a player you control, for the next tick: `Rename`, or `Names.Rename` where another class has one too. `target` is the entity it's sent to, for one that has one. |
| `run(ticks = 1): number` | Runs up to `ticks` ticks, and says how many it ran: fewer once the match has finished. |
| `rewind(tick: number): this` | Goes back to how the match was once `tick` ticks had run. What was done after is undone. |
| `fork(options: PlayOptions = { checkpoints: this.checkpoints }): PlayedMatch` | Another match from here on, as this one is. What's done in either stays in it. |
| `singleton(name: string): Fields \| undefined` | A singleton of the match's by its name in the game's code. Undefined before the first tick. |
| `inputOf(player: number): Fields \| undefined` | The input a player had in the last tick, undefined for one who isn't in the match, or a game whose code declares none. |
| `entities(component: string): ReadonlyMap<string, Fields>` | Every entity with a component, by its name in the game's code: the entity, like `"12/3"`, to the component's fields. |
| `result(name: (player: number) => string \| number = player => player): unknown` | What the match has come to: the game's `[MatchResult]`, final once it's `finished`. Null for a game that marks none. |
| `recording(): PlayedRecording` | The match so far as a recording, which every tool that takes one takes. It's no proof of anything: no relay signed it. |
{% endversion %}

{% version range=">=0.54.0" %}
### PlayedRecording

`interface PlayedRecording`

A played match as [`Replay.run`](#replay), [`PlayableBuild.resume`](#playablebuild) and the replay viewer take one.

| Property | What it is |
|---|---|
| `match: ReplayMatch` | What the recording says of the match. |
| `inputs: Uint8Array` | Every player's inputs, tick by tick. |
{% endversion %}

{% version range=">=0.54.0" %}
### PlayOptions

`interface PlayOptions`

How a match is played.

| Property | What it is |
|---|---|
| `checkpoints?: number` | Copies of the match kept to `rewind` from. Each takes the memory the match does. 4 when left out. |
{% endversion %}

### readResult

`readResult(json: string, name: (player: number) => string | number): unknown`

The result with each player named by `name`, which is given the player's number: 1 for the first seat, as [`PlayerID`](match.md#playerid) says it in the game. No player stays null.

### readWebhook

```ts
readWebhook(secret: string, headers: Headers | Record<string, string | string[] | undefined>, body: string | Uint8Array): ConsensusMatch | null
```

The match a message to your webhook is about, or null for a test. Its `check` says what it came to when you asked for that, and is null before. It throws when purrnet.dev didn't sign it: answer 400 then.

`body` is the request's own bytes or text, not what a framework made of its JSON. `headers` are the request's, of Node's `http` or a `Headers`. [`secret`](attributes.md#secret) is the one `setWebhook` gave.

{% version range=">=0.54.0" %}
### Recorded

`type Recorded = { [K in keyof ReplayMatch]: ReplayMatch[K] | null }`

What a recorded match says of itself. One still being played has nulls in it, and can't be resumed.
{% endversion %}

### Replay

`class Replay`

One build's replay file (`.prw`), compiled once and then run for as many of its matches as you like.

| Method | What it does |
|---|---|
| `static load(file: Uint8Array): Promise<Replay>` | Reads a replay file. Throws when it isn't one. |
| `run(match: ReplayMatch, inputs: Uint8Array, seconds = 300): Promise<Replayed>` | Runs a match again from its inputs, in a thread of its own, for `seconds` at most. It never throws for what a match holds: `outcome` says what came of it. |

### ReplayMatch

`interface ReplayMatch`

What a replay needs to know of a match besides its inputs.

| Property | What it is |
|---|---|
| `build: string` | The simulation's ID, 64 hex digits. |
| `tickRate: number \| null` | The room's ticks a second; the game's own when null. |

{% version range=">=0.54.0" %}
### Value

`type Value = null | boolean | number | bigint | string | Value[] | { [field: string]: Value }`

A value as the game's code has it: a vector as `{ x, y }` (or `[x, y]`, to send one), an enum by its member's name, an entity as `"12/3"`.
{% endversion %}

### Webhook

`interface Webhook`

The address of yours that purrnet.dev tells of each match once it's over, and once it's checked.

| Property | What it is |
|---|---|
| `url: string` | The address purrnet.dev sends to. |
| `secret: string` | For [`readWebhook`](#readwebhook). It starts with `whsec_`, and stays the same when the address changes. |
| `waiting: number` | How many messages the address hasn't taken yet. |
| `lastDeliveredAt: string \| null` | When the address last took a message, or null for never. |
| `lastFailure: { at: string; reason: string } \| null` | The last message it didn't take: when, and why. Null for none. |
