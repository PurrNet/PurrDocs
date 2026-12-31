---
description: "API reference of Cheetah for Godot. What runs a match in your project, and the ready-made parts."
---

# Runner and components

## PurrRunner

`class PurrRunner extends Node`

Runs the game's simulation, as the `Purr` autoload. It loads the built game, runs it every frame and updates each simulated node. Only one can run at a time.

| Property | What it is |
|---|---|
| `hosting_mode = HostingMode.PROJECT_SETTING` | Who runs the game's matches. Read as the game starts. |
| `region = ""` | The PurrLay region for new Consensus rooms, like `france`. Empty uses the project's setting, or the region that answers first. |
| `arguments: PackedStringArray = []` | The game's command line, like `--start`, `--host`, `--join <room>` or `--seed <n>`. One that starts, hosts or joins a match is used instead of Project Settings > Cheetah > Testing's start flags. |
| `tick_rate = 0` | Ticks per second. 0 uses the game's own setting. |
| `build_folder = ""` | The folder with the built game. Empty uses the project's (res://.godot/purr). |
| `godot_network = false` | Off (the default): matches use Purr's rooms. Open gives a room code to join with. On: matches use Godot's own UDP. Open listens on a port, Join takes "&lt;address>:&lt;port>" and find_hosts finds matches on the LAN. A change applies to the next match opened or joined. |
| `bind_address = "*"` | The address Godot's UDP listens on: "\*" for every address, "127.0.0.1" for this machine only. |

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `correction_smoothing = float(ProjectSettings.get_setting(CORRECTION_SMOOTHING_SETTING, 1.0))` | How softly objects move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this machine shows. Starts as Project Settings > Cheetah > Correction Smoothing. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `late_joiners = LateJoiners.PROJECT_SETTING` | How this machine joins a Consensus match that's under way, over Project Settings > Cheetah > Late Joiners. It applies to the next join, so a game can always check its ranked matches and never those among friends.<br>`Purr.late_joiners = PurrRunner.LateJoiners.ALWAYS_CHECKED` |
| `late_join_limit = 20` | With LateJoiners.CHECKED, how many seconds this machine may take to play the match from its start before it takes a player's copy instead: 1 to 3600. Set `late_joiners` to CHECKED first: the others have no limit. |
| `separate_thread = bool(ProjectSettings.get_setting(SEPARATE_THREAD_SETTING, false))` | Runs the simulation on its own thread, so a slow tick doesn't hold up the frame. What you see is one frame later, or more while ticks are slow. Has no effect on the web. Starts as Project Settings > Cheetah > Separate Thread. |
{% endversion %}

| Property | What it is |
|---|---|
| `hosts_found: Array[String]` | The matches find_hosts can see now, each as "&lt;address>:&lt;port>". |
| `error = ""` | Why the game isn't running, or "" while it is. |

{% version range=">=0.47.0" %}
| Property | What it is |
|---|---|
| `clock = {"time_scale": 1.0, "lost": 0.0, "missed": 0, "level_at": 0.0}` | What the match last said of its clock, which Match reads: its time scale, the ticks and the fixed steps it has lost to it (Purr's Time.Scale, in a game that sets Match.time_scale), and `level_at`, the match's time at its last scene change (SceneLoads.Scenes.loadedAt, of a game whose simulated code changes the scene or reads which the match has) |
{% endversion %}

| Property | What it is |
|---|---|
| `held_folder = ""` | Where a match whose edits its editors share has its build (purr_edits_game.gd), "" for the project's |

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `players: Array[int]` | Everyone in the match this machine is in, lowest number first, as player_joined and player_left tell of them. |
{% endversion %}

{% version range="<0.47.0" %}
| Property | What it is |
|---|---|
| `clock = {"scaled": false, "time_scale": 1.0, "delta_time": 0.0, "time": 0.0, "fixed_time": 0.0, "level_at": 0.0}` | The match's clock as the game last said it (Godot.MatchTime), which Match reads: scaled is whether the game set Match.time_scale, and so says its times itself; `level_at`, the match's time at its last scene change (GodotLevelsStatics.loadedAt, where simulated code reads Match.time_since_level_load) |
{% endversion %}

| Method | What it does |
|---|---|
| `static project_key() -> String` | The linked project's public key, or "" when none is linked. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `static console_key() -> int` | The key that opens the dev console, KEY_NONE for none and in a release export, which has no console |
{% endversion %}

{% version range=">=0.56.0" %}
| Method | What it does |
|---|---|
| `static hosting_of(own: HostingMode) -> HostingMode` | The Hosting Mode of a game with this runner's: its own, or the project's |
{% endversion %}

| Method | What it does |
|---|---|
| `find_hosts(listen = true) -> bool` | Looks for matches of this game on the LAN that use Godot's UDP. host_found and host_gone report changes, and hosts_found lists them all. Returns false if it can't listen. find_hosts(false) stops. |
| `game_folder() -> String` | Where the game's files are: `build_folder` where it's set; `--purr-folder <path>` after Godot's `--` on the command line; an exported game's `purr` folder beside its executable (PurrExport); else the editor's build of the project |
| `static wheel_frame(b: Basis) -> Basis` | The turn a VehicleWheel3D's basis stands for, as Godot reads one: it hangs along its y and turns about its x, whatever its scale is and whichever side is mirrored |
| `set_input(input: SimulatedInput) -> bool` | Sets what this player's input is from now on: an object of the script that extends [`SimulatedInput`](input.md#simulatedinput). Call it in a plain script's `_process`, as often as it changes. The last one set is every tick's, and a bool that was true for one frame is in the next tick. Its fields are copied, so you can keep one object and set it again. A field with `#@accumulate` is added to what was set of it since the last tick, and is 0 (or false) in your object after this. A game with several sets each on its own, and the others stay as they are.<br>`Purr.set_input(aim)`<br>False, said once, where it isn't an input of the game's. |
| `command(node: Node, method: StringName, values: Array = []) -> bool` | Sends a simulated command to a node, with `values` as its parameters in order. Prefer [`Simulated.send_command`](match.md#simulated). |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `shared_command(space: Script, method: StringName, values: Array = []) -> bool` | Sends a command of a .purr file that no entity is sent, `Duel.restart`, by its namespace's class |
{% endversion %}

| Method | What it does |
|---|---|
| `held_keys() -> Array` | The keys the match holds down, as \[physical keycode, location\] pairs. |
| `set_desync_check(on: bool) -> void` | Turns the desync check on or off. |
| `save_checkpoint() -> PackedByteArray` | Saves the host's world in memory, including solo play. Returns an empty array on a guest or on failure. |
| `load_checkpoint(bytes: PackedByteArray) -> bool` | Restores the match from the bytes of `save_checkpoint()`. Works after code changes too. |
| `set_time_travel(seconds: float) -> void` | Keeps the last `seconds` of ticks for time travel and recording. 0 turns it off. |
| `pause() -> bool` | Pauses the match or recording, to look at earlier ticks. |
| `resume() -> bool` | Resumes the match from its latest tick, or the recording. |
| `step() -> bool` | While paused, moves one tick forward. |
| `show_tick(tick: int) -> bool` | While paused or replaying, shows the world after `tick` ticks. |
| `continue_from_here() -> bool` | While paused on an earlier tick, continues the match from there. |
| `recording() -> PackedByteArray` | Returns the match recording (`.purrrec`), or nothing if there is none. |
| `save_recording(path: String) -> bool` | Saves the match recording to `path` (e.g. `user://match.purrrec`). |
| `replay(bytes: PackedByteArray) -> bool` | Replays a `.purrrec` recording from its first tick, paused. |
| `end_replay() -> void` | Stops the replay and returns to the match. |
| `travel() -> Dictionary` | The time travel state: `{ state, first, kept, last, shown, tick_rate, paused, replaying, playing, hash, ... }`. |
| `inspect_packet() -> PackedByteArray` | The full state at the shown tick, for debuggers and inspectors. |

{% version range="<0.56.0" %}
| Method | What it does |
|---|---|
| `static opens_consensus(own: HostingMode) -> bool` | Whether a game with this runner's Hosting Mode opens Consensus rooms: its own, or the project's |
{% endversion %}

| Signal | When it happens |
|---|---|
| `frame_shown(packet: PurrPacket)` | Emitted every frame, after the match's state was read. |
| `logged(kind: int, text: String)` | Emitted for each line the game logs (Debug.Log) and each message from Purr. |

{% version range=">=0.53.0" %}
| Signal | When it happens |
|---|---|
| `connected()` | Emitted once this machine is in a match. Same as Session.connected. |
{% endversion %}

| Signal | When it happens |
|---|---|
| `disconnected(reason: int, message: String)` | Emitted when this machine leaves a match, is removed from it, or can't join it. `reason` is a Session.Reason. Same as Session.disconnected. |

{% version range=">=0.53.0" %}
| Signal | When it happens |
|---|---|
| `room_changed(room: String)` | Emitted when the code others join with changes. Same as Session.room_changed. |
| `player_joined(player: int)` | Emitted when another player joins the match. Same as Session.player_joined. |
| `player_left(player: int)` | Emitted when another player leaves the match. Same as Session.player_left. |
| `host_changed(here: bool)` | Emitted when another machine takes over the match. Same as Session.host_changed. |
{% endversion %}

| Signal | When it happens |
|---|---|
| `failed(error: String)` | Emitted when the game can't start. `error` says why. |
| `host_found(room: String)` | Emitted when find_hosts finds a match on the LAN. Join it with "&lt;address>:&lt;port>". |
| `host_gone(room: String)` | Emitted when a found match closed or left the network. |

### PurrRunner.ComponentRows

`class PurrRunner.ComponentRows`

One component in the current blended frame. A read gets packed rows and their stride in bytes.

| Method | What it does |
|---|---|
| `copy_to(destination: Variant, field: String) -> int` | Replace the packed array's contents and return the number of rows. |

### PurrRunner.HostingMode

`enum PurrRunner.HostingMode`

Who runs the game's matches.

| Value | What it means |
|---|---|
| `PROJECT_SETTING` | Project Settings > Cheetah > Hosting Mode |
| `PLAYER_HOSTED` | The player who opens the match runs it for everyone |
| `CONSENSUS` | No player hosts, so the match goes on when any of them leaves |

{% version range=">=0.56.0" %}
| Value | What it means |
|---|---|
| `DEDICATED_SERVER` | A server you deploy runs the matches, and players join it. Session.open() has nothing to open |
| `SINGLE_PLAYER` | One player and no network. Session.start() starts the match, and nobody can join it |
{% endversion %}

{% version range=">=0.58.0" %}
### PurrRunner.LateJoiners

`enum PurrRunner.LateJoiners`

How this machine joins a Consensus match that's under way

| Value | What it means |
|---|---|
| `PROJECT_SETTING` | Project Settings > Cheetah > Late Joiners, or `[assembly: Settings]` in a C# game that has one |
| `CHECKED` | Plays every tick since the start itself, so a cheater can't give it a false state. If that would take longer than `late_join_limit`, it takes a player's copy instead |
| `ALWAYS_CHECKED` | Never takes a copy, however long the join takes |
| `NEVER_CHECKED` | Takes a player's copy right away, for the fastest joins |
{% endversion %}

{% version range=">=0.52.0" %}
## PurrPlayerSpawner2D

`class PurrPlayerSpawner2D extends Node2D`

Spawns a scene for each player who joins the match, and gives it to them. Works with GDScript and C# players, with no code. A player who comes back while their node is still there goes on with it.

| Property | What it is |
|---|---|
| `player_scene: PackedScene` | Spawned for each player who joins, who then owns it. Its root needs a simulated script. |
| `spawn_points: Array[Node2D] = []` | Where players appear, in turn, like Marker2D nodes. They go with the spawner. With none, players appear at the spawner. |
| `despawn_on_leave = true` | Remove a player's node when they leave the match. |
{% endversion %}

{% version range=">=0.52.0" %}
## PurrPlayerSpawner3D

`class PurrPlayerSpawner3D extends Node3D`

Spawns a scene for each player who joins the match, and gives it to them. Works with GDScript and C# players, with no code. A player who comes back while their node is still there goes on with it.

| Property | What it is |
|---|---|
| `player_scene: PackedScene` | Spawned for each player who joins, who then owns it. Its root needs a simulated script. |
| `spawn_points: Array[Node3D] = []` | Where players appear, in turn, like Marker3D nodes. They go with the spawner. With none, players appear at the spawner. |
| `despawn_on_leave = true` | Remove a player's node when they leave the match. |
{% endversion %}
