---
description: "API reference of Cheetah for Unity. What runs a match in your project, and the ready-made parts."
---

# Runner and components

## PurrRunner

`class PurrRunner : MonoBehaviour`

Runs the match on this machine and shows its entities as GameObjects. Play adds one by itself to a scene with a simulated script. Put one in the scene to change its settings.

{% version range=">=0.56.0" %}
| Property | What it is |
|---|---|
| `PurrHostingMode hosting` | Who runs this runner's matches: its own Hosting Mode, or the project's where it has none. Player Hosted where a PurrNet transport or a network of the game's own carries them. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `PurrLateJoiners lateJoiners` | How this machine joins a Consensus match that's under way, over the game's `lateJoiners` setting. Setting it applies to the next join, so a game can always check its ranked matches and never those among friends. |
| `int lateJoinLimit` | With [`PurrLateJoiners.Checked`](session.md#purrlatejoiners), how many seconds this machine may take to play the match from its start before it takes a player's copy instead: 1 to 3600, 20 unless you set it. Set `lateJoiners` to `Checked` first: the others have no limit. |
| `float joinProgress` | How far this machine is on its way into the match, from 0 to 1, for a loading bar: 1 once it's in, and 0 outside a match. It never goes back during a join. |
{% endversion %}

| Property | What it is |
|---|---|
| `PhysicsMirror physicsMirror` | What Unity's own physics sees of the match's objects. |
| `int tickRate` | Ticks per second of the matches this machine starts: the PurrNet NetworkManager's Tick Rate where there is one, else this runner's. Setting it overrides the NetworkManager's for the match, and leaves PurrNet's own as it is. Setting it during a match applies from the next match on, and joining a match runs at that match's rate. |

{% version range=">=0.48.0" %}
| Property | What it is |
|---|---|
| `int timeout` | How many seconds a silent player stays in the match before they're dropped, and how long this machine waits for a silent host. 0: the game's `timeout` setting. Setting it applies at once. On PurrNet's transports it isn't used, as their own timeout decides. |
{% endversion %}

| Property | What it is |
|---|---|
| `PurrStartFlags startServerFlags` | Where this game starts the match's server by itself. With `PurrRunner.startClientFlags` too, it hosts and plays. A NetworkManager in the scene has its own flags, and these aren't used. |
| `PurrStartFlags startClientFlags` | Where this game joins the match by itself. In Single Player and Consensus nobody hosts, so either flag starts the match. |
| `string address` | The address a game that joins by itself connects to. `127.0.0.1` is this computer. |
| `ushort port` | The port a game that hosts by itself listens on, and one that joins by itself connects to. |
| `string arguments` | Command line options, like `--host 5000` or `--join CODE`. One that starts, hosts or joins a match is used instead of the start flags. |
| `string relay` | The address of another relay. Leave it empty to use Purr's. |
| `PurrHostingMode hostingMode` | Who runs the match. Applies when the game starts. |
| `string region` | The PurrLay region for new Consensus rooms, like `france`. Leave it empty for the region that answers first. |
| `string projectKey` | The PurrNet project's public key, for matches on PurrLay without a PurrNet transport. Leave it empty to use the project's linked key. |
| `bool pool` | Keeps the GameObject of a removed entity, inactive, and reuses it for the next one from the same prefab. |
| `bool runInBackground` | Keeps the game running when its window loses focus. |
| `bool readEverything` | Reads every component, singleton and event from the match each frame, not only the ones your scripts use. |
| `PurrTimeTravel timeTravel` | Where matches this machine runs are recorded, so you can pause, rewind and replay them. |
| `float keepSeconds` | How many seconds of recent ticks to keep ready. Older ticks are replayed from the recording. |

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `float correctionSmoothing` | How softly objects move to their right place after a wrong prediction. 1 adapts to the player's ping, 0 jumps right away. Changes only what this machine shows. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `bool separateThread` | Runs the simulation on its own thread, so a slow tick doesn't hold up the frame. What you see is one frame later. Has no effect on the web. |
{% endversion %}

| Property | What it is |
|---|---|
| `IPurrSpawner spawner` | Makes and releases the GameObjects that show entities. Null uses `Instantiate` and `Destroy`, or the pool. |
| `List<PurrViewRule> views` | Which GameObject shows an entity that has no prefab of its own. The first rule that matches is used. |
| `List<PurrPrefabLink> prefabs` | The prefabs the game spawns. The editor fills them in. |
| `static PurrRunner current` | The runner of the open scenes, or null. |
| `PurrPacket packet` | What this frame shows of the match, as the game wrote it. |
| `PurrSchema schema` | The types of the running game, or null when none runs. |
| `PurrEmbedStatus status` | Everything the game says about its session this frame. |
| `bool running` | Whether a game is running. |
| `PurrSessionState state` | Whether this machine is in a match. |

{% version range=">=0.39.0" %}
| Property | What it is |
|---|---|
| `int ping` | Round trip to the machine that runs the match, in milliseconds. In a Consensus room, to its relay. 0 on the host, in a match played alone and outside a match. |
{% endversion %}

| Property | What it is |
|---|---|
| `string effectiveProjectKey` | The PurrLay project key the running game uses, or `""` for none. |
| `string room` | The code others join the match with, or `""`. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `string roomRegion` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. `PurrRunner.region` is the setting for where new rooms open. |
{% endversion %}

| Property | What it is |
|---|---|
| `string message` | Why the last match ended, like a kick's message, or how the host's build differs from this one. In a match, why others can't join it. |
| `PurrUnityMap map` | Which GameObject shows an entity of the project's prefabs and scenes. |
| `bool waiting` | Whether the runner is waiting for its network before it starts the game. |
| `int buildsTaken` | How many new builds the running match has switched to without restarting. |
| `int buildsStartedOver` | How many new builds made the game start over. The Console says why. |
| `string lastBuildSaid` | The last message about switching to a new build, or null. |
| `PurrTravel travel` | Where time travel is, as of the last frame. |
| `bool timeTravelOn` | Whether matches are recorded here, as `PurrRunner.timeTravel` says. |

{% version range=">=0.56.0" %}
| Property | What it is |
|---|---|
| `bool unplayed` | Whether this machine runs the match with no player of its own in it, as a server does. |
{% endversion %}

| Property | What it is |
|---|---|
| `int askedCount` | How many session calls from plain C# wait for the next frame. |
| `IPurrNetwork network` | What carries the game's matches in place of Purr's own rooms and ports, or null for those. A runner finds a PurrNet transport by itself. A match that was on another network ends. |

| Method | What it does |
|---|---|
| `bool SetInput<T>(T input)` | Sets this player's input: the struct your simulated code reads as `in PlayerInput input`. The last value set is what every tick sends, so set it each frame. A bool that was true in any frame since the last tick is true in the next one, so a short press is never lost. An `[Accumulate]` field is added to what was set of it since the last tick, so give it this frame's alone. Set before the game runs, the input is kept and used once the game starts, with nothing in its `[Accumulate]` fields. A game with several [`IInput`](input.md#iinput) structs sets each on its own, and the others stay as they are. Returns false, with the reason in the Console, if `T` isn't an [`IInput`](input.md#iinput) struct of the game's. |
| `PurrPacket Inspect()` | Every entity, component and singleton of the match and of this machine, as of the tick shown. Null when no game runs. |
| `void InspectAgain()` | Makes the next `Inspect` read everything again, like after a change. |
| `bool SetMatchField(int type, uint offset, PurrEntityId entity, byte[] value)` | Changes a field of the match for every player, as an editor's Inspector does. False if it can't be changed. |
| `bool SetLocalField(int type, uint offset, ulong birth, ulong lineage, byte[] value)` | Changes a field of this machine's local state, right away. False if it can't be changed. |
| `PlayerID PlayerOf(uint place)` | The PurrNet player with this number in the match (1 and up). Returns `default` if there is no such player, outside a match, or on the first frame you ask. Without a PurrNet connection, the player's id is the same number. |
| `uint PlaceOf(PlayerID player)` | A PurrNet player's number in the match, or 0 for the server and for a player who isn't in the match. |
| `void SetDesyncCheck(bool on)` | Turns the desync check on or off. It runs each tick twice and compares the results. |
| `string StartWords()` | How the start flags start this game: "--start" to play alone, "--host 5000" to host, "--host 5000 --no-player" to run the match without playing in it, "--connect 127.0.0.1:5000" to join. Null when no match starts until the game calls [`Session`](session.md#session). |
| `byte[] SaveCheckpoint()` | Saves the match to bytes you can pass to `PurrRunner.LoadCheckpoint`. Returns null if it can't. |
| `byte[] SaveCheckpoint(out string said)` | Saves the match to bytes. If it can't, returns null with the reason in `said`. |
| `bool LoadCheckpoint(byte[] bytes)` | Restores the match from bytes made by `PurrRunner.SaveCheckpoint`. If the data layout changed, fields are matched by name. |
| `bool LoadCheckpoint(byte[] bytes, out string said)` | Restores the match from bytes. If it can't, returns false with the reason in `said`. |
| `void Read<T>()` | Reads component `T` from the match from now on, even if no GameObject has one yet. For a component that entities get as the game runs, which a script reads with `GetComponent`. |
| `bool Read(string name)` | Reads a component, singleton or event from the match from now on, by its name, like `Combat.Health`. False if the running game has none by that name. |
| `bool Reads(string name)` | Whether the type with this name is read from the match. |
| `T Get<T>()` | The match's singleton `T` this frame. Outside a match it's null, or zero for a struct, except for the match's result, which stays until the next match. Copy what you want to keep: its lists are filled again each frame. |
| `void On<T>(Action<T> heard)` | Calls `heard` for each `T` the match sends, right away. A wrong prediction can call it for an event that didn't happen. For what must be certain, use `OnVerified`. |
| `void OnVerified<T>(Action<T> heard)` | Calls `heard` for each `T` the match sends, once it's certain to have happened. |
| `void Off<T>(Action<T> heard)`<br>`void Off<T>(Action<T, PurrEventInfo> heard)` | Stops what [`On`](attributes.md#on) began. |
| `void OffVerified<T>(Action<T> heard)`<br>`void OffVerified<T>(Action<T, PurrEventInfo> heard)` | Stops what `OnVerified` began. |
| `void On<T>(Action<T, PurrEventInfo> heard)` | Calls `heard` for each `T` the match sends, right away, with its tick, its target and whether it's verified. |
| `void OnVerified<T>(Action<T, PurrEventInfo> heard)` | Calls `heard` for each `T` the match sends, once it's certain to have happened, with its tick and its target. |
| `PurrEntityId EntityOf(GameObject shown)` | The match's entity a GameObject shows this frame. None if it shows none, or one of this machine's local entities. |
| `PurrLocalEntityId LocalEntityOf(GameObject shown)` | The local entity a GameObject shows this frame. None if it shows none, or an entity of the match. |
| `GameObject GameObjectOf(PurrEntityId entity)` | The GameObject that shows an entity of the match this frame, or null. |
| `GameObject GameObjectOf(PurrLocalEntityId entity)` | The GameObject that shows a local entity of this machine this frame, or null. |
| `void SceneCame(Scene scene)` | Call this from an [`IPurrNetworkScenes`](session.md#ipurrnetworkscenes) network when it has loaded `scene` on this machine. |
| `bool Set<T>(T value)` | Writes singleton `T`: a local one whole, or the `[Local]` fields of one of the match's. False if nothing was written, and the Console says why. |
| `bool TryGetSingleton<T>(out T value)` | Reads a singleton's value this frame. False outside a match. |
| `void KeepTicks()` | Applies a changed `PurrRunner.timeTravel` or `PurrRunner.keepSeconds` to the running game. |
| `bool Pause()` | Pauses the match at its latest tick, or stops a recording from playing. False if it can't, and `travel.why` says why. |
| `bool Resume()` | Goes on from the match's latest tick, or plays a recording from the tick shown. |
| `bool Step()` | Runs one tick while paused, or shows a recording's next tick. |
| `bool ShowTick(uint tick)` | Shows the match as it was after this many ticks, from `travel.first` to `travel.last`. Works while paused or in a recording. |
| `bool ContinueFromHere()` | Goes back to the tick shown and plays on from there, for every player. The ticks after it are gone. Works while paused. |
| `byte[] Recording()` | The match's recording from its start, which another machine's editor can replay. Null if there is none. |
| `bool SaveRecording(string path)` | Writes the match's recording to a file. False if nothing was recorded or the file can't be written. |
| `bool Replay(byte[] recording)` | Shows a recording from its first tick, paused. The match, if there is one, pauses meanwhile. False if it can't be shown, and `travel.refused` says why. |
| `bool ReplayFile(string path)` | Shows a recording from a file, paused at its first tick. False if it can't be read or shown. |
| `void EndReplay()` | Goes back from a recording to the match, paused where it was. |
| `bool Request(PurrRequest kind, string text = null, uint number = 0)` | Makes a session call from plain C#, like opening a match. [`Session.Open()`](session.md#session) and the others are the usual way. False if it does nothing, and the Console says why. |
| `void NetworkState(out PurrEmbedNetwork state)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): what the match asks of the network now. |
| `uint NetworkIn(uint serial, byte[] records, int size)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): hands in the datagrams that arrived. Returns how many the match took. |
| `byte* NetworkOut(out uint size)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): the datagrams the match wrote since the last call, or null. Valid until the next call. |
| `void NetworkAddress(uint serial, string text)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): says what others join this machine's match with, which [`Session.Room`](session.md#session) then gives. |
| `bool NetworkPeer(uint serial, uint peer, bool connected)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): says that a connection was made, or ended. |

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `void NetworkReliable(uint serial, bool reliable)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): says whether everything sent arrives, once and in order, as over a WebSocket. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool NetworkFailed(uint serial, PurrDisconnect reason, string message)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): ends the match on this machine, because the network can't carry it. |
| `bool NetworkPlace(uint serial, uint peer, string where)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): says who takes the match over when this host leaves, and where players find it. |
| `void NetworkSelf(uint number)` | For an [`IPurrNetwork`](session.md#ipurrnetwork): says what number the network gives this machine's own player. |
| `bool PlayerNumber(uint player, out uint number)` | The number the host's network gave a player of the match. False for a player the match never had, and in the first frame you ask. |
| `bool Send(PurrCommand command, GameObject target = null)` | Sends a command to the entity `target` shows, or to the match without one. False if it can't be sent, and the Console says why. |
| `bool Send(PurrCommand command, Component target)` | Sends a command to the entity this component's GameObject shows. False if it can't be sent, and the Console says why. |
| `bool SendCommand(string command, PurrEntityId target, object[] values)` | Sends a command by its name, like `Toss`, with its values in order. Without a target it goes to the match. False if it can't be sent, and the Console says why. |
| `bool SendCommand(string command, PurrLocalEntityId target, object[] values)` | Always false: a command goes to the match, not to a local entity of this machine. |
| `bool Send<T>(T value)` | Sends a command's value to the match. False for a type that isn't a command of the game, or one with text or lists. |
| `bool Send<T>(T value, PurrEntityRow target)` | Sends a command's value to an entity. |

| Event | When it happens |
|---|---|
| `PurrRunner.InputEdit editInput` | Called each frame once the keyboard, mouse, gamepad and touches are read. Change the input here for an on-screen stick, a bot or a test. |
| `Action quitAsked` | Called when the match's code calls [`Application.Quit`](match.md#application). Without a handler, the game quits, or Play mode ends. With one, the handler decides. |

### PurrRunner.InputEdit

`delegate void PurrRunner.InputEdit(ref PurrEmbedInput input)`

What [`PurrRunner.editInput`](#purrrunner) calls with this machine's input, to change it.

## PlayerSpawner

`class PlayerSpawner : SimulatedIdentity`

Spawns the player prefab for each player who joins the match, and gives it to them. One who comes back to a body they still have goes on in it.

It has everything [`SimulatedIdentity`](match.md#simulatedidentity) has, and:

| Property | What it is |
|---|---|
| `GameObject playerPrefab` | Spawned for each player who joins, who then owns it. Needs a simulated script on it. |
| `List<Transform> spawnPoints` | Where players appear, in turn. With none, they appear at the spawner. |
| `bool despawnOnLeave` | Whether a player's object is destroyed when they leave the match. |

## IPurrSpawner

`interface IPurrSpawner`

Makes and releases the GameObjects that show entities, in place of `Instantiate` and `Destroy`. Write one to use your own pool, and set it with [`PurrRunner.spawner`](#purrrunner).

| Method | What it does |
|---|---|
| `GameObject Make(GameObject prefab)` | Makes the GameObject for an entity that shows through `prefab`. |
| `void Release(GameObject prefab, GameObject made)` | Takes back what `Make` gave for `prefab`, once nothing shows through it. |

## PurrViewRule

`class PurrViewRule`

Which GameObject shows an entity: the first rule whose `match` is the entity's prefab or a component it has.

| Property | What it is |
|---|---|
| `string match` | The name of a prefab or component, like `Combat.Health`. The rule is for every entity that has it, this machine's local ones too. |
| `GameObject prefab` | What shows the entity. |

## CheetahStatistics

`class CheetahStatistics : MonoBehaviour`

Shows the match's ping, bandwidth and resimulated ticks on the screen.

| Property | What it is |
|---|---|
| `float checkInterval` | Seconds between updates. |
| `CheetahStatistics.Placement placement` | The corner of the screen. With `None`, nothing is drawn, and the values can still be read from code. |
| `CheetahStatistics.Display displayType` | Which numbers to show. |
| `CheetahStatistics.Target displayTarget` | Where they are drawn. |
| `float fontSize` | The size of the text. |
| `Color textColor` | The color of the text. |
| `int ping` | Round trip to the host in milliseconds, 0 on the host. |
| `float upload` | KB sent a second. |
| `float download` | KB received a second. |
| `float resimulated` | Predicted ticks run again a second, after one went otherwise than guessed. |
| `int desyncs` | Times in this match the host sent the world again because it came out differently here (a desync). |

### CheetahStatistics.Display

`enum CheetahStatistics.Display`

Which numbers to show.

| Value | What it means |
|---|---|
| `Ping` | The round trip to the host. |
| `Usage` | Data sent and received a second. |
| `Resimulation` | Ticks run again after a wrong prediction. |

### CheetahStatistics.Placement

`enum CheetahStatistics.Placement`

A corner of the screen, or nowhere.

`None`, `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight`

### CheetahStatistics.Target

`enum CheetahStatistics.Target`

Where the numbers are drawn.

| Value | What it means |
|---|---|
| `Editor` | In the editor. |
| `Build` | In a built game. |
