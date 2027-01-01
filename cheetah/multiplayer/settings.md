---
description: Set how many players fit in a match, the tick rate, what happens when the host leaves, and more.
---

# Match settings

These settings are for the whole game. You change them in one place:

{% tabs %}
{% tab title="Unity" %}
Open **Project Settings > PurrNet Cheetah**, and look under **Match**.

| Setting | In C# | What it does | Default |
|---|---|---|---|
| **Max players** | `maxPlayers` | How many players fit in a match, from 1 to 65536 | 16 |
| **Timeout** | `timeout` | After how many seconds without an answer a player is dropped, from 2 to 3600 | 5 |
| **Late joiners** | `lateJoiners` | How a player who joins late gets the match. Only for Consensus rooms. See [When someone joins late](consensus/late-joiners.md) | Checked |
| **Late join limit** | `lateJoinLimit` | With **Checked**, how many seconds a late joiner may take to catch up, from 1 to 3600 | 20 |
| **Host migration** | `hostMigration` | When the host leaves, another player becomes the host. See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) | off |
| **Propagate ownership** | `propagateOwnership` | Children get the same owner as their parent. See [Ownership](../simulated-code/ownership.md#children-get-the-same-owner) | on |
| **Max rewind** | `maxRewind` | How many seconds physics queries can look back. See [Lag compensation](../world/physics/hitting-what-a-player-saw.md) | 0 |
| **Prediction** | `prediction` | How clients keep up with the match. See [Prediction](settings/prediction.md) | Rollback |
| **Prediction range** | `predictionRange` | With **Rollback**, how far away objects are still predicted. See [Predict only what is near](settings/prediction.md#predict-only-what-is-near) | everything |
| **Authenticator** | `authenticator` | Your class that checks [who can join](who-may-join.md) | None |
| | `shards` | Splits a very big world between several servers, by position | off |
| | `reach` | With `shards`, how far anything in the game can see or act | |

The tick rate is on your runner. See [The tick rate](#the-tick-rate).

## Set them in code

You can also write them in one line, in any script:

```csharp
[assembly: Settings(maxPlayers = 4, hostMigration = true)]
```

This line then replaces the page. A setting that you leave out has its default value.
{% endtab %}

{% tab title="Godot" %}
Open **Project Settings > Cheetah**.

| Setting | What it does | Default |
|---|---|---|
| **Max Players** | How many players fit in a match, from 1 to 65536 | 16 |
| **Timeout** | After how many seconds without an answer a player is dropped, from 2 to 3600 | 5 |
| **Late Joiners** | How a player who joins late gets the match. Only for Consensus rooms. See [When someone joins late](consensus/late-joiners.md) | Checked |
| **Late Join Limit** | With **Checked**, how many seconds a late joiner may take to catch up, from 1 to 3600 | 20 |
| **Host Migration** | When the host leaves, another player becomes the host. See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) | off |
| **Propagate Ownership** | Children get the same owner as their parent. See [Ownership](../simulated-code/ownership.md#children-get-the-same-owner) | on |
| **Max Rewind** | How many seconds physics queries can look back. See [Lag compensation](../world/physics/hitting-what-a-player-saw.md) | 0 |
| **Prediction** | How clients keep up with the match. See [Prediction](settings/prediction.md) | Rollback |
| **Correction Smoothing** | How softly objects move to their right place after a wrong guess. See [Prediction](settings/prediction.md#make-corrections-softer) | 1 |
| **Separate Thread** | Runs the match beside the drawing. See [When the game stutters](settings/stutter.md#run-the-match-on-its-own-thread) | off |
| **Authenticator** | Your class that checks [who can join](who-may-join.md) | none |
| **Debug > Desync Check** | Finds code that gives another result on another machine. See [Find a desync](../testing/desync-check.md). It shows when **Advanced Settings** is on | off |
{% endtab %}

{% tab title="Godot C#" %}
Open **Project Settings > Cheetah**.

| Setting | In C# | What it does | Default |
|---|---|---|---|
| **Max Players** | `maxPlayers` | How many players fit in a match, from 1 to 65536 | 16 |
| **Timeout** | `timeout` | After how many seconds without an answer a player is dropped, from 2 to 3600 | 5 |
| **Late Joiners** | `lateJoiners` | How a player who joins late gets the match. Only for Consensus rooms. See [When someone joins late](consensus/late-joiners.md) | Checked |
| **Late Join Limit** | `lateJoinLimit` | With **Checked**, how many seconds a late joiner may take to catch up, from 1 to 3600 | 20 |
| **Host Migration** | `hostMigration` | When the host leaves, another player becomes the host. See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) | off |
| **Propagate Ownership** | `propagateOwnership` | Children get the same owner as their parent. See [Ownership](../simulated-code/ownership.md#children-get-the-same-owner) | on |
| **Max Rewind** | `maxRewind` | How many seconds physics queries can look back. See [Lag compensation](../world/physics/hitting-what-a-player-saw.md) | 0 |
| **Prediction** | `prediction` | How clients keep up with the match. See [Prediction](settings/prediction.md) | Rollback |
| | `predictionRange` | With **Rollback**, how far away objects are still predicted. See [Predict only what is near](settings/prediction.md#predict-only-what-is-near) | everything |
| | `authenticator` | Your class that checks [who can join](who-may-join.md) | none |
| **Correction Smoothing** | | How softly objects move to their right place after a wrong guess. See [Prediction](settings/prediction.md#make-corrections-softer) | 1 |
| **Separate Thread** | | Runs the match beside the drawing. See [When the game stutters](settings/stutter.md#run-the-match-on-its-own-thread) | off |
| **Debug > Desync Check** | | Finds code that gives another result on another machine. See [Find a desync](../testing/desync-check.md). It shows when **Advanced Settings** is on | off |
| | `shards` | Splits a very big world between several servers, by position | off |
| | `reach` | With `shards`, how far anything in the game can see or act | |

## Set them in code

You can also write the settings that have a C# name in one line, in any script:

```csharp
[assembly: Settings(tickRate = 30, maxPlayers = 4, hostMigration = true)]
```

This line then replaces those in Project Settings. A setting that you leave out has its default value, and the tick rate is 60.
{% endtab %}

{% tab title="Three.js" %}
Give them to `purr()` in `vite.config.ts`:

```ts
import { defineConfig } from "vite";
import purr from "@purrnet/vite";

export default defineConfig({
    plugins: [purr({ tickRate: 30, maxPlayers: 4, hostMigration: true })],
});
```

| Option | What it does | Default |
|---|---|---|
| `tickRate` | How many ticks run each second. See [The tick rate](#the-tick-rate) | `60` |
| `maxPlayers` | How many players fit in a match, from 1 to 65536 | `16` |
| `timeout` | After how many seconds without an answer a player is dropped, from 2 to 3600 | `5` |
| `lateJoiners` | How a player who joins late gets the match. Only for Consensus rooms. See [When someone joins late](consensus/late-joiners.md) | `"checked"` |
| `lateJoinLimit` | With `"checked"`, how many seconds a late joiner may take to catch up, from 1 to 3600 | `20` |
| `hostMigration` | When the host leaves, another player becomes the host. See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) | `false` |
| `propagateOwnership` | Children get the same owner as their parent. See [Ownership](../simulated-code/ownership.md#children-get-the-same-owner) | `true` |
| `maxRewind` | How many seconds physics queries can look back. See [Lag compensation](../world/physics/hitting-what-a-player-saw.md) | `0` |
| `prediction` | How clients keep up with the match. See [Prediction](settings/prediction.md) | `"rollback"` |
| `predictionRange` | With `"rollback"`, how far away objects are still predicted. See [Predict only what is near](settings/prediction.md#predict-only-what-is-near) | everything |
| `authenticator` | The file with your class that checks [who can join](who-may-join.md), such as `"./src/auth.ts"` | none |
| `title` | The game's name | the name in `package.json` |
{% endtab %}

{% tab title="Unreal" %}
Open **Project Settings > Plugins > PurrNet Cheetah**.

| Setting | What it does | Default |
|---|---|---|
| **Tick Rate** | How many ticks run each second. See [The tick rate](#the-tick-rate) | 60 |
| **Max Players** | How many players fit in a match, from 1 to 65536 | 16 |
| **Timeout** | After how many seconds without an answer a player is dropped, from 2 to 3600 | 5 |
| **Late Joiners** | How a player who joins late gets the match. Only for Consensus rooms. See [When someone joins late](consensus/late-joiners.md) | Checked |
| **Late Join Limit** | With **Checked**, how many seconds a late joiner may take to catch up, from 1 to 3600 | 20 |
| **Host Migration** | When the host leaves, another player becomes the host. See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) | off |
| **Propagate Ownership** | Attached Actors get the same owner as their parent. See [Ownership](../simulated-code/ownership.md#children-get-the-same-owner) | on |
| **Max Rewind** | How many seconds physics queries can look back. See [Lag compensation](../world/physics/hitting-what-a-player-saw.md) | 0 |
| **Prediction** | How clients keep up with the match. See [Prediction](settings/prediction.md) | Rollback |
| **Prediction Range** | With **Rollback**, how far away Actors are still predicted. See [Predict only what is near](settings/prediction.md#predict-only-what-is-near). In centimeters | 0: everything |
| **Correction Smoothing** | How softly Actors move to their right place after a wrong guess. See [Prediction](settings/prediction.md#make-corrections-softer) | 1 |
| **Unreal Collision** | Simulated Actors keep Unreal's own collision too. Turn it off for a crowd that moves. See [Physics outside simulated code](../world/physics/plain-code.md#use-unreals-own-collision) | on |
| **Separate Thread** | Runs the match beside the drawing. See [When the game stutters](settings/stutter.md#run-the-match-on-its-own-thread) | off |
| **Authenticator** | Your class that checks [who can join](who-may-join.md) | none |
| **Desync Check** | Finds code that gives another result on another machine. See [Find a desync](../testing/desync-check.md) | off |
{% endtab %}
{% endtabs %}

## The tick rate

A *tick* is one step of the match. At 60 ticks a second, your simulated code runs 60 times a second. The rate can be from 1 to 1000, and up to 120 in a [Consensus](consensus.md) room.

{% tabs %}
{% tab title="Unity" %}
Set **Tick Rate** on your runner. It is 60 unless you change it.

**Do you use Lion's `NetworkManager`?** The match uses the manager's **Tick Rate**, which is 20 for a new manager. To give the match another rate than your RPCs and SyncVars, turn on **Override NetworkManager** on the runner.

From a script, set `PurrRunner.current.tickRate` for the next match. Unity's **Fixed Timestep** doesn't change the match.
{% endtab %}
{% tab title="Godot" %}
Set Godot's **Physics > Common > Physics Ticks per Second**.

To run the match at another rate than Godot, set `tick_rate` on the `Purr` runner. With 0, it uses Godot's.
{% endtab %}
{% tab title="Godot C#" %}
Set Godot's **Physics > Common > Physics Ticks per Second**. If your game sets its settings [in code](#set-them-in-code), use `tickRate` there instead.
{% endtab %}
{% tab title="Three.js" %}
Set `tickRate` in the options of `purr()`.
{% endtab %}
{% tab title="Unreal" %}
Set **Tick Rate** in the same place as the other settings.
{% endtab %}
{% endtabs %}

Everyone in a match uses the rate of that match, whatever their own game is set to. A new rate starts with the next match.

## Good to know

* **Everyone needs the same settings.** After you change one, build the game again for everyone.

{% tabs %}
{% tab title="Unity" %}
* **Some can differ for each player:** the timeout, and the two settings for late joiners. You can also set them on your runner, for one scene.
* **Commit `ProjectSettings/PurrCheetahMatch.asset`.** The settings are saved in it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Some can differ for each player:** the timeout, the two settings for late joiners, the correction smoothing, the separate thread and the desync check.
{% endtab %}
{% tab title="Three.js" %}
* **Some can differ for each player:** the timeout, and the two settings for late joiners.
{% endtab %}
{% tab title="Unreal" %}
* **Some can differ for each player:** the timeout, the two settings for late joiners, the correction smoothing, the Unreal collision, the separate thread and the desync check.
* **A change counts from the next Play** or the next packaged game.
{% endtab %}
{% endtabs %}

* **Set no more players than you need.** The network traffic grows with the square of it.
* **Leave host migration off if your game [hides information](hiding-state.md).** The new host only knows what that player could see.

## Next

* [Prediction](settings/prediction.md): choose how the other players are shown.
* [When the game stutters](settings/stutter.md): loading screens, and slow ticks.
* [Ways to connect players](README.md): the Hosting Mode is a setting too.
