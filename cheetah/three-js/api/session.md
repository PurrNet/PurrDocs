---
description: "API reference of Cheetah for the web. Host, join and leave a match, choose who may join, and send packets."
---

# Session, joining and network

To learn how to use this, read [Host, join and leave](../../multiplayer/where-a-match-is-played.md), [Choose who can join](../../multiplayer/who-may-join.md) or [Send packets: voice chat and cursors](../../multiplayer/packets.md).

## Session

`constant Session`

Opens, joins, leaves and manages the page's match. Call `await Simulation.load(game)` first.

| Property | What it is |
|---|---|
| `room: string` | The code others join this match with, or "" when it isn't open. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `region: string` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `players: readonly PlayerID[]` | Every player in the match, this machine's included. Empty when this machine is in no match. |
{% endversion %}

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `open(options?: { code?: string }): Promise<SessionResult>` | Lets others join this machine's match. In no match, it starts one that others can join. The code appears in `Session.room`. To know how it went, await it: the result comes once others can join, with the code in `room`, or `ok` false and why in `message`.<br>`const result = await Session.open();`<br>`label.textContent = result.ok ? result.room : result.message;`<br>`code` is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1. If another room has it, `message` says so.<br>`const result = await Session.open({ code: "K7QF2M" });` |
{% endversion %}

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `join(code: string): Promise<SessionResult>` | Joins a match by `code`: its `Session.room`, or the pass your own server made for this player. To know how it went, await it. A join that fails gives a result with `ok` false and why in `message`, and `onDisconnected` hears it too.<br>`const result = await Session.join(code);`<br>`if (!result.ok) label.textContent = result.message;` |
{% endversion %}

| Method | What it does |
|---|---|
| `leave(): void` | Leaves the current match. |
| `kick(player: PlayerID, message?: string): void` | Kicks `player`. Only works on the machine that runs the match. |
| `kickAll(message?: string): void` | Kicks every other player. Only works on the machine that runs the match. |
| `ban(player: PlayerID, message?: string): void` | Kicks `player` and keeps them out until the match ends. |
| `unban(player: PlayerID): void` | Lets a banned `player` join again. |
| `close(): void` | Stops new players from joining. Current players stay. |
| `end(): void` | Ends this machine's match for everyone. |
| `start(): void` | Starts a new match on this machine, which it plays alone until `open()`. |

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `onConnected(listener: () => void): () => void` | Calls `listener` once this machine is in a match, one it starts alone included. `Session.players` already has everyone in it. You can call this before the game loads. Returns a function that removes the listener. |
| `onRoomChanged(listener: (room: string) => void): () => void` | Calls `listener` when `Session.room` changes: with the code once others can join, and with "" once they can't. Returns a function that removes the listener.<br>`Session.onRoomChanged(room => { label.textContent = room; });` |
| `onPlayerJoined(listener: (player: PlayerID) => void): () => void` | Calls `listener` when another player joins the match this machine is in. Those who were there before this machine are in `Session.players` once `onConnected` is heard. Returns a function that removes the listener. |
| `onPlayerLeft(listener: (player: PlayerID) => void): () => void` | Calls `listener` when another player leaves the match this machine is in. Returns a function that removes the listener. |
| `onHostChanged(listener: (here: boolean) => void): () => void` | Calls `listener` when another machine takes over the match, as its host left: with true if it's this one. A Consensus room has no host, so it's never heard in one. Returns a function that removes the listener. |
{% endversion %}

| Method | What it does |
|---|---|
| `onDisconnected(listener: (gone: Disconnected) => void): () => void` | Calls `listener` when this machine leaves a match, is removed from it, or can't join it. You can call this before the game loads. Returns a function that removes the listener.<br>`Session.onDisconnected(({ reason, message }) => { if (reason === "denied") login.showError(message); });` |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `sendPacket(packet: MatchPacket): boolean`<br>`sendPacket(packet: MatchPacket, to: PlayerID \| Iterable<PlayerID>): boolean` | Sends `packet` to other players' pages at once, outside the match: voice, a cursor, a ping on a map. It may not arrive, or arrive after a later one. Give a player or a list of them, or leave it out for everyone else. An empty list is nobody. A page only gets the classes it hears with `onPacket`.<br>`Session.sendPacket(frame);`<br>`Session.sendPacket(frame, teammates);`<br>False when it can't go, with a warning in the console: this page is in no match, the packet is larger than 512 bytes, or more than 60 of its class went out in a second. |
| `onPacket<T extends MatchPacket>(type: PacketClass<T>, listener: (sender: PlayerID, packet: T) => void): () => void` | Calls `listener` for each packet of the class `type` that another player's page sends this one. Don't trust what's in it: a player can send anything. You can call this before the game loads. Returns a function that removes the listener.<br>`const stop = Session.onPacket(VoiceFrame, (sender, frame) => { play(sender, frame.data); });` |
{% endversion %}

{% version range="[0.53.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `open(): Promise<SessionResult>` | Lets others join this machine's match. In no match, it starts one that others can join. The code appears in `Session.room`. To know how it went, await it: the result comes once others can join, with the code in `room`, or `ok` false and why in `message`.<br>`const result = await Session.open();`<br>`label.textContent = result.ok ? result.room : result.message;` |
{% endversion %}

{% version range="<0.53.0" %}
| Method | What it does |
|---|---|
| `open(): void` | Lets others join this machine's match. The code appears in `Session.room`. |
| `join(code: string): void` | Joins a match by `code`: its `Session.room`, or the pass your own server made for this player. |
{% endversion %}

{% version range=">=0.53.0" %}
## SessionResult

`interface SessionResult`

How a call of [`Session.join`](#session) or [`Session.open`](#session) went.

| Property | What it is |
|---|---|
| `ok: boolean` | Whether this machine is in the match, or others can join the one it opened. |
| `reason: DisconnectReason` | Why it failed. "left" if another [`Session`](#session) call took its place. |
| `message: string` | Why it failed, in words to show the player. "" if there is nothing to add. |
| `room: string` | The code others join the match with. "" for a match without one. |
{% endversion %}

## Simulation

`class Simulation`

A running game: reads what the match shows this frame, hears its events and sends it commands. `Simulation.load` starts one.

| Property | What it is |
|---|---|
| `game: Game` | The game it runs. |

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `correctionSmoothing: number` | How softly objects move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this page shows. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `lateJoiners: LateJoiners \| undefined` | How this page joins a Consensus match that's under way, over the game's own setting, or undefined for that. It applies to the next join, so a game can always check its ranked matches and never those among friends. |
| `lateJoinLimit: number` | With `lateJoiners` at "checked", how many seconds this page may take to play the match from its start before it takes a player's copy instead: 1 to 3600. Set `lateJoiners` to "checked" first: the others have no limit. |
{% endversion %}

| Property | What it is |
|---|---|
| `travel: TravelInfo` | State of time travel and replay. |
| `status: Status` | The session as of the last frame. |

| Method | What it does |
|---|---|
| `static hotReload(nextGame: Game, nextPage?: PurrPage): Promise<boolean>` | Swaps a new build into the page's running simulation, keeping its state. Returns false if none is running, or if the build needs the page loaded again. |
| `static load<T extends Simulation = Simulation, O extends LoadOptions = LoadOptions>(game: Game, options?: O): Promise<T>` | Loads the game. Resolves when it's ready for the first `frame()`. It's in no match until the page starts, opens or joins one with [`Session`](#session), unless the `start` option starts one. |
| `setDesyncCheck(on: boolean): void` | Turns the desync check on or off. It runs each tick twice and reports fields that differ. |
| `setTimeTravel(keepSeconds: number): void` | Keeps the last `keepSeconds` of ticks for time travel and recording. 0 turns it off. |
| `pause(): boolean` | Pauses the match or replay. |
| `resume(): boolean` | Resumes the match from its latest tick, or the replay. |
| `step(): boolean` | While paused, runs one tick. |
| `showTick(tick: number): boolean` | While paused or replaying, selects the world after `tick` ticks. On success, `travel.shown` and `travel.hash` update immediately. The next `frame()` refreshes the fields read through `entities()`. |
| `continueFromHere(): boolean` | While paused on an earlier tick, continues the match from there. |
| `recording(): Uint8Array \| null` | The match's recording (`.purrrec`), or null if there's none. |
| `replay(bytes: Uint8Array): boolean` | Opens a `.purrrec` recording, paused on its first tick. |
| `endReplay(): void` | Ends replay mode and returns to the match. |
| `inspect(): Uint8Array \| null` | The world at the tick on screen, without blending, or null. |
| `saveCheckpoint(): Uint8Array \| null` | Saves the match as a checkpoint. Returns null if it can't. |
| `loadCheckpoint(bytes: Uint8Array): boolean` | Restores a checkpoint, converting it if the game's data layout changed. Returns false if it can't be restored. Call `frame(0)`, or wait for the next `frame()`, before reading fields. |
| `reload(nextGame: Game, nextPage?: PurrPage): Promise<boolean>` | Swaps in a new build of the game without reloading the page, keeping the match's state. Returns true if the state carried over. Everyone in a Consensus room runs the same build, so there it waits until this page left the room. |
| `frame(): void` | Runs a frame: reads the page's devices, runs the ticks that are due and updates what's shown. Call it once per frame from the page's loop (`renderer.setAnimationLoop`), before drawing. |
| `camera(camera: { readonly matrixWorld: { readonly elements: ArrayLike<number> }; readonly projectionMatrixInverse: { readonly elements: ArrayLike<number> } }): void` | Names the camera the page draws the game with, like the `THREE.PerspectiveCamera` it gives `renderer.render(scene, camera)`: what `devices.camera` asks in an input's `sample` from the next frame on. Call it again to switch cameras. With `@purrnet/three` the camera the scene is drawn with is heard by itself; one named here is asked instead. |
| `setInput(input: Input): void` | Sets this player's input: `input` is an object of the game's [`Input`](input.md#input) class, which simulated code reads as `controls: Controls`. Each call copies the fields. The next local sample takes the latest values and keeps any boolean set true since the previous sample. For a tap that may end before the next frame, call setInput on press and release. An [`@accumulate`](attributes.md#accumulate) field is added to what was set since the previous tick, and is zero (or false) in `input` afterwards. Changing the object alone sends nothing. In a game with several input classes, set each on its own: the others stay as they are. Throws if `input` isn't an input of this game. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `on<E extends MatchEvent>(event: abstract new () => E, hear: (event: E, target: Entity \| null) => void, options?: ListenOptions): () => void`<br>`on<V>(event: GameEvent<V>, hear: (event: V, target: Entity \| null) => void, options?: ListenOptions): () => void` | Calls `hear` with each `event` of the match, and the entity it was sent to, or null for one sent to the match. This machine's prediction sends them; `{ verified: true }` waits until the server confirmed their tick. Returns a function that stops it. |
{% endversion %}

| Method | What it does |
|---|---|
| `entities<D extends EntityDefinition>(def: DefinedEntity<D>): EntityInstance<D>[]`<br>`entities<V>(component: Component<V>): Entity[]` | Entities with `component` in the last frame, as a new array. For a simulated class (`sim.entities(Runner)`), a .purr component (`sim.entities(Duel.Player)`) or a defined entity (`sim.entities(Crate)`), gives its live objects, the same one per entity each frame. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `entities<T extends Simulated \| SharedComponent>(type: abstract new (...args: never[]) => T): T[]` | Entities with `component` in the last frame, as a new array. For a simulated class (`sim.entities(Runner)`), a .purr component (`sim.entities(Duel.Player)`) or a defined entity (`sim.entities(Crate)`), gives its live objects, the same one per entity each frame. |
{% endversion %}

| Method | What it does |
|---|---|
| `findAll<V>(component: ComponentOf<V>): ComponentRows<V>` | This frame's component rows, including entities without a model. |
| `get<V>(entity: Entity, component: ComponentOf<V>): V \| undefined` | `entity`'s `component` as of the last frame, blended between ticks, or undefined if it has none. Each call makes a new object of all its fields. To read one of them, every frame or of many entities, name it: `sim.get(entity, Runner, "speed")` reads that field alone, and a number or a boolean makes no object. |

{% version range=">=0.38.0" %}
| Method | What it does |
|---|---|
| `get<V, K extends FieldOf<V> & keyof V>(entity: Entity, component: ComponentOf<V>, field: K): V[K] \| undefined` | `entity`'s `component` as of the last frame, blended between ticks, or undefined if it has none. Each call makes a new object of all its fields. To read one of them, every frame or of many entities, name it: `sim.get(entity, Runner, "speed")` reads that field alone, and a number or a boolean makes no object. |
{% endversion %}

| Method | What it does |
|---|---|
| `single<V>(singleton: Singleton<V>): V \| undefined` | The match's `singleton` as of the last frame, or undefined before the first frame. |
| `send<V>(command: Command<V>, ...[values, target]: SendArguments<V>): void` | Sends [`command`](attributes.md#command) as this machine's player. Values left out get their defaults. Pass `target` if the command runs on an entity. Throws if the values or target are wrong, or if the page isn't in a match. |
| `close(): void` | Stops the game. The page can then load another. |

{% version range="<=0.58.0" %}
| Method | What it does |
|---|---|
| `entities<T extends Simulated>(type: abstract new () => T): T[]` | Entities with `component` in the last frame, as a new array. For a simulated class (`sim.entities(Runner)`) or defined entity (`sim.entities(Crate)`), gives its live objects, the same one per entity each frame. |
{% endversion %}

{% version range=">0.58.0" %}
## ListenOptions

`interface ListenOptions`

How `sim.on` hears an event.

| Property | What it is |
|---|---|
| `verified?: boolean` | Hears each event once the server confirmed its tick, and not as this machine predicts it. Default: false. |
{% endversion %}

## LoadOptions

`interface LoadOptions`

Options for [`Simulation.load`](#simulation). Use [`Session`](#session) to start, open, join or leave a match.

{% version range=">=0.56.0" %}
| Property | What it is |
|---|---|
| `start?: boolean` | Starts a match as the game loads, with this page's player alone in it until [`Session.open()`](#session) lets others in. A page opened with a room's link (`?join=`) joins that room instead. Default: false. The game then loads in no match, until the page calls [`Session.start()`](#session), [`Session.open()`](#session) or `Session.join(code)`. |
{% endversion %}

| Property | What it is |
|---|---|
| `relay?: string` | Address of another relay to use instead of PurrLay. |
| `projectKey?: string` | The PurrNet project's public key, for rooms on PurrLay. A released page needs one: without it, rooms work only on the dev server and on a temporary purrgames.dev link. |

{% version range=">=0.56.0" %}
| Property | What it is |
|---|---|
| `hosting?: HostingMode` | Who runs the match. "single-player": this page alone, with no network. "consensus": no player hosts, so the match goes on when any of them leaves. A released page needs a `projectKey` for it. "player-hosted": the player who opens the match runs it for everyone. "dedicated-server": a server you deploy, which players join. Default: "consensus". |
{% endversion %}

| Property | What it is |
|---|---|
| `region?: string` | Where a Consensus room opens, like "france". Default: the region that answers first. |

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `lateJoiners?: LateJoiners` | How this page joins a Consensus match that's under way, over the game's own setting (`purr({ lateJoiners })` in the Vite config). `sim.lateJoiners` changes it for the next join. Default: the game's setting. |
| `lateJoinLimit?: number` | With `lateJoiners: "checked"`, how many seconds this page may take to play the match from its start before it takes a player's copy instead: 1 to 3600. Default: 20. |
{% endversion %}

| Property | What it is |
|---|---|
| `print?: (line: string) => void` | Where the game's `Debug.Log` goes. Default: `console.log`. |
| `printErr?: (line: string) => void` | Where the game's errors go. Default: `console.error`. |
| `canvas?: HTMLElement` | The element the game is played on, like `renderer.domElement`. The mouse, touches and screen size are measured on it. Default: the whole window. |
| `camera?: { readonly matrixWorld: { readonly elements: ArrayLike<number> }; readonly projectionMatrixInverse: { readonly elements: ArrayLike<number> } }` | The camera the page draws the game with, like the `THREE.PerspectiveCamera` it gives `renderer.render(scene, camera)`: every input carries it, for [`PlayerCamera.of`](input.md#playercamera) and for a replay seen through the player's eyes, and `devices.camera` asks it in an input's `sample`. A page with its own renderer names it here or with `sim.camera(camera)`; `@purrnet/three` hears the camera its scene is drawn with and needs neither. Anything with Three.js's `matrixWorld` and `projectionMatrixInverse` will do. |

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `correctionSmoothing?: number` | How softly objects move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this page shows. Default: 1. |
{% endversion %}

| Property | What it is |
|---|---|
| `desyncCheck?: boolean` | Runs every tick twice and reports fields that differ, to find nondeterministic code. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `consoleKey?: ConsoleKey \| null` | The key that opens the dev console, as `KeyboardEvent.code` names it, like "F10". null for no key. A release build has no console. Default: "Backquote". |
{% endversion %}

| Property | What it is |
|---|---|
| `timeTravel?: TimeTravelOptions` | Keeps recent ticks and records the match for time travel (`sim.pause()`, `sim.showTick(...)`, `sim.recording()`). |
| `checkpoint?: Uint8Array` | Checkpoint from `sim.saveCheckpoint()` to restore at startup. |

{% version range="<0.56.0" %}
| Property | What it is |
|---|---|
| `hosting?: "consensus" \| "player-hosted"` | How others join a match opened with [`Session.open()`](#session). "consensus": no player hosts, so the match goes on when any of them leaves. A released page needs a `projectKey` for it. "player-hosted": the player who opens the match runs it for everyone. Default: "consensus". |
{% endversion %}

## Status

`interface Status`

The session as of the last frame.

| Property | What it is |
|---|---|
| `state: "offline" \| "connecting" \| "connected"` | In no match, waiting for one, or playing. |
| `player: number` | This machine's player, from 1, or 0 for none. |
| `room: string` | Code for others to join with [`Session.join`](#session), or "". |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `region: string` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

| Property | What it is |
|---|---|
| `server: boolean` | True if this machine runs the match's server. |
| `ping: number` | Round trip to the server in milliseconds. |

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `joinProgress: number` | How far this page is on its way into the match, from 0 to 1, for a loading bar: 1 once it's in, and 0 outside a match. It never goes back during a join. |
{% endversion %}

| Property | What it is |
|---|---|
| `message: string` | Why the match ended or opening the room was refused, or "". |
| `reason: DisconnectReason` | Why the match ended or opening the room was refused. Defaults to "left". |

## Disconnected

`interface Disconnected`

What [`Session.onDisconnected`](#session) gets. `message` is "" if there is nothing to add.

| Property | What it is |
|---|---|
| `reason: DisconnectReason` | Why, for code to test. |
| `message: string` | Why, in words to show the player, or "". |

## DisconnectReason

`type DisconnectReason = typeof DISCONNECT_REASONS[number]`

Why this machine is no longer in a match. "timed-out": the host stopped answering. "wrong-build": the host runs another build of the game. "server-left": the host left. "failed": the match couldn't start or be found. "denied": the game's MatchAuthenticator refused the player.

{% version range=">=0.56.0" %}
## HostingMode

`type HostingMode = "single-player" | "consensus" | "player-hosted" | "dedicated-server"`

Who runs a match: see [`LoadOptions.hosting`](#loadoptions).
{% endversion %}

{% version range=">=0.58.0" %}
## LateJoiners

`type LateJoiners = "checked" | "always-checked" | "never-checked"`

How this page joins a Consensus match that's under way. "checked": it plays every tick since the start itself, so a cheater can't give it a false state, and takes a player's copy only if that would take longer than `lateJoinLimit`. "always-checked": it never takes a copy, however long the join takes. "never-checked": it takes one right away, for the fastest joins.
{% endversion %}

## MatchAuthenticator

`class MatchAuthenticator<T>`

Checks who can join a match, like with a login token or a password. Export it from the module that `purr({ authenticator: "./src/auth.ts" })` names in vite.config.ts. On each join, `getClientPayload` runs on the joining page, then `validateClientPayload` on the host. The player is in the match only once it accepts. With a dedicated server, the check runs in Node without a page (`import.meta.env.SSR` is true there).

`T` is what the joining page sends as JSON, up to 4,096 bytes: text, a number, or an object of those.

| Method | What it does |
|---|---|
| `getClientPayload(): T \| Promise<T>` | Runs on the joining page. Returns proof of who the player is. Throw to cancel the join. The player is told the error's message. |
| `validateClientPayload(payload: T): AuthenticationResult \| Promise<AuthenticationResult>` | Runs on the host, for up to 30 seconds. Checks `payload` and returns who sent it. Don't trust anything in it, not even its type, until you've checked it. |

## AuthenticationResult

`class AuthenticationResult`

The result of checking a joining player: `AuthenticationResult.accept(account)` or `.deny("why")`.

| Property | What it is |
|---|---|
| `accepted: boolean` | True if the player can join. |
| `account: string` | The player's account, or "" if they can't join. |
| `message: string` | What the player is told, if they can't join. |

| Method | What it does |
|---|---|
| `static accept(account: string): AuthenticationResult` | Lets the player in. `account` must be unique to the player and never change, like a login ID. A player who joins again with the same account gets their place back while the slot is still theirs. |
| `static deny(message: string): AuthenticationResult` | Refuses the player and shows them `message`, up to 255 bytes. |

{% version range=">0.58.0" %}
## MatchPacket

`class MatchPacket`

A packet that goes from one player's page to others' outside the match, as soon as it can and with no promise that it arrives: voice, a cursor, a ping on a map. Extend it and add fields. Each needs a type or a value to start with, and a `#` field isn't sent. All of it together is 512 bytes at most.

```ts
export class VoiceFrame extends MatchPacket {
    sequence: i32 = 0;
    data = new Uint8Array();
}
```

Send one with `Session.sendPacket(frame)` and hear it with `Session.onPacket(VoiceFrame, (sender, frame) => { ... })`.
{% endversion %}

{% version range=">0.58.0" %}
## PacketClass

`type PacketClass<T> = new (...args: never[]) => T`

A class of packet, as [`Session.onPacket`](#session) takes it.
{% endversion %}

## PurrError

`class PurrError extends Error`

What the packages throw. `code` says what went wrong, and `message` what to do about it.

| Property | What it is |
|---|---|
| `code: PurrErrorCode` | Stable code identifying the failure. |
| `at?: SourceAt` | The line that failed. Missing in a --distribution build, or when the failure wasn't in the game's code. |
| `trace?: readonly SourceAt[]` | The game's calls at the failure, innermost first. The first is `at`. |
| `reason?: string` | Why the game stopped, like "assertion failed at ..." or "memory access out of bounds". |
| `output?: readonly string[]` | The last lines the game printed before it failed, oldest first. |

## PurrErrorCode

```ts
type PurrErrorCode =
    | "PWB0001" // Not in a browser
    | "PWB0002" // A second simulation on the page
    | "PWB0003" // Simulation.load given something other than a game module's `game`
    | "PWB0004" // purr.js, the program or its pack couldn't be downloaded
    | "PWB0005" // The program stopped (it failed, or ended)
    | "PWB0006" // A component or singleton the running program doesn't have
    | "PWB0007" // The module and the program are of two builds
    | "PWB0008" // A component of another game's module
    | "PWB0009" // The simulation was closed
    | "PWB0010" // Options that can't go together, or of the wrong kind
    | "PWB0011" // A binding's model or its options are wrong
    | "PWB0012" // Something that isn't one of this simulation's entities, where one was asked for
    | "PWB0013" // A command's, a worker's or an input's values, or a command's target, are wrong
    | "PWB0014" // The match didn't take a command or a Session call: the message has its own words for why
    | "PWB0015" // The page did what simulated code does (made, changed or destroyed one of the match's entities, or changed a constant that the match reads)
    | "PWB0016" // A simulated or input class the build bound no game to
    | "PWB0017" // The game's authenticator isn't one, or answered what it can't
    | "PWB0018" // A worker couldn't be started (no game is running, or the running game hasn't it)
    | "PWB0020" // A synchronous native method is missing or incompatible
    | "PWB0019" // A worker's work ended with no result (its game was built again, or the simulation closed)
    | "PWB0076"
```

What went wrong, as a code to test: `if (error.code === "PWB0004")`.
