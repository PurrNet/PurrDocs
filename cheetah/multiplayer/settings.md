---
description: Set the player limit, the tick rate, host migration and who may join, once for the whole game.
---

# Match settings

These settings are about the whole match: how many players it holds, how fast it runs, what happens when its host leaves. You set them once for the game.

{% tabs %}
{% tab title="Unity" %}
Write one line, once, in any script of the game:

```csharp
using PurrNet.Cheetah;
using UnityEngine;

[assembly: Settings(maxPlayers = 4, hostMigration = true)]

public class Ship : SimulatedIdentity
{
    public float speed = 5;

    [Simulate]
    void Fly() => transform.localPosition += transform.localRotation * Vector3.forward * speed * Match.deltaTime;
}
```

The `[assembly: Settings(...)]` line is the setting. The class below it is an ordinary simulated script. A field you leave out keeps its default.

You set the tick rate in the Inspector instead. See [The tick rate](#the-tick-rate).

| Field | What it does | Default |
|---|---|---|
| `maxPlayers` | The most players in a match, from 1 to 65536 | `16` |
| `lateJoiners` | How a player who joins a [Consensus](consensus.md#late-joiners) match under way gets its state: `LateJoiners.Checked`, `LateJoiners.AlwaysChecked` or `LateJoiners.NeverChecked` | `LateJoiners.Checked` |
| `lateJoinLimit` | With `LateJoiners.Checked`, how many seconds a late joiner may take to play the match from its start, from 1 to 3600 | `20` |
| `hostMigration` | When the host leaves, another player's machine takes the match over | `false` |
| `propagateOwnership` | Children get their parent's owner too. See [Ownership](../simulated-code/ownership.md#children-get-the-owner-too) | `true` |
| `authenticator` | Who may join: `typeof` a `MatchAuthenticator<T>` of yours | anyone can join |
| `maxRewind` | How many seconds back physics queries can look, for lag compensation | `0` |
| `prediction` | How clients keep up. See [Prediction](#prediction) | `Prediction.Rollback` |
| `predictionRange` | With `Prediction.Rollback`, how far from this player's objects a client predicts, in world units. Needs a `Transform` | everything is predicted |
| `shards` | Splits the world between several servers by position, for worlds too big for one. Needs `reach` | `false` |
| `reach` | With `shards`, how far anything in the game can see or act, in world units | none |
{% endtab %}

{% tab title="Godot C#" %}
Write one line, once, in any script of the game:

{% code title="Ship.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

[assembly: Settings(tickRate = 30, maxPlayers = 4, hostMigration = true)]

public partial class Ship : SimulatedIdentity
{
    public float Speed = 5f;

    [Simulate]
    void Fly() => Position += Vector3.Forward * Speed * Match.DeltaTime;
}
```
{% endcode %}

The `[assembly: Settings(...)]` line is the setting. The class below it is an ordinary simulated script.

{% hint style="warning" %}
Once the game has this attribute, it replaces **Project Settings > Cheetah**. A field you leave out has the default below, not the Project Settings value.
{% endhint %}

| Field | What it does | Default |
|---|---|---|
| `tickRate` | Ticks per second. `Match.DeltaTime` is one tick | 60 Hz |
| `maxPlayers` | The most players in a match, from 1 to 65536 | `16` |
| `lateJoiners` | How a player who joins a [Consensus](consensus.md#late-joiners) match under way gets its state: `LateJoiners.Checked`, `LateJoiners.AlwaysChecked` or `LateJoiners.NeverChecked` | `LateJoiners.Checked` |
| `lateJoinLimit` | With `LateJoiners.Checked`, how many seconds a late joiner may take to play the match from its start, from 1 to 3600 | `20` |
| `hostMigration` | When the host leaves, another player's machine takes the match over | `false` |
| `propagateOwnership` | Children get their parent's owner too. See [Ownership](../simulated-code/ownership.md#children-get-the-owner-too) | `true` |
| `authenticator` | Who may join: `typeof` a `MatchAuthenticator<T>` of yours | anyone can join |
| `maxRewind` | How many seconds back physics queries can look, for lag compensation | `0` |
| `prediction` | How clients keep up. See [Prediction](#prediction) | `Prediction.Rollback` |
| `predictionRange` | With `Prediction.Rollback`, how far from this player's objects a client predicts, in world units. Needs a node's position | everything is predicted |
| `shards` | Splits the world between several servers by position, for worlds too big for one. Needs `reach` | `false` |
| `reach` | With `shards`, how far anything in the game can see or act, in world units | none |

**Without the attribute**, the game takes its settings from **Project Settings > Cheetah**, as GDScript does: Max Players (16 unless you change it), Late Joiners, Host Migration, Propagate Ownership, Max Rewind and Prediction. It then ticks 60 times a second.
{% endtab %}

{% tab title="Godot" %}
Open **Project Settings > Cheetah**:

| Setting | What it does | Default |
|---|---|---|
| **Max Players** | The most players in a match | `16` |
| **Late Joiners** | How a player who joins a [Consensus](consensus.md#late-joiners) match under way gets its state. Each player can have their own | **Checked** |
| **Late Join Limit** | With **Checked**, how many seconds a late joiner may take to play the match from its start, from 1 to 3600 | `20` |
| **Host Migration** | When the host leaves, another player's machine takes the match over | off |
| **Propagate Ownership** | Children get their parent's owner too. See [Ownership](../simulated-code/ownership.md#children-get-the-owner-too) | on |
| **Max Rewind** | How many seconds back physics queries can look, for lag compensation | `0` |
| **Prediction** | How clients keep up. See [Prediction](#prediction) | **Rollback** |
| **Correction Smoothing** | How softly objects move to their right place after a wrong guess. `2` takes twice as long, `0` jumps at once. Each player can have their own | `1` |
| **Authenticator** | Who may join: the script of your `MatchAuthenticator` | anyone can join |
| **Debug > Desync Check** | Runs each tick again to find what doesn't agree (see [Testing your game](../testing/README.md)). It shows when **Advanced Settings** is on | off |

You set the tick rate in Godot's own settings. See [The tick rate](#the-tick-rate).
{% endtab %}

{% tab title="Three.js" %}
Pass options to `purr()` in `vite.config.ts`:

```ts
import { defineConfig } from "vite";
import purr from "@purrnet/vite";

export default defineConfig({
    plugins: [purr({ tickRate: 30, maxPlayers: 4, hostMigration: true })],
});
```

| Option | What it does | Default |
|---|---|---|
| `tickRate` | Ticks per second. `Match.deltaTime` is one tick | `60` |
| `maxPlayers` | The most players in a match | `16` |
| `lateJoiners` | How a player who joins a [Consensus](consensus.md#late-joiners) match under way gets its state: `"checked"`, `"always-checked"` or `"never-checked"` | `"checked"` |
| `lateJoinLimit` | With `"checked"`, how many seconds a late joiner may take to play the match from its start, from 1 to 3600 | `20` |
| `hostMigration` | When the host leaves, another player's machine takes the match over. It works in relay rooms | `false` |
| `propagateOwnership` | Children get their parent's owner too. See [Ownership](../simulated-code/ownership.md#children-get-the-owner-too) | `true` |
| `authenticator` | Who may join: the module of your `MatchAuthenticator`, like `"./src/auth.ts"`. A dedicated server built with `purr-server` uses the same one | anyone can join |
| `maxRewind` | How many seconds back physics queries can look, for lag compensation | `0` |
| `prediction` | How clients keep up. See [Prediction](#prediction) | `"rollback"` |
| `predictionRange` | With `"rollback"`, how far from this player's entities a client predicts, in world units | everything is predicted |
| `title` | The game's name | the name in `package.json` |
{% endtab %}

{% tab title="Unreal" %}
Open **Project Settings > Plugins > PurrNet Cheetah**. The next Play or package has a change.

| Setting | What it does | Default |
|---|---|---|
| **Tick Rate** | Ticks per second. `Match::DeltaTime()` is one tick | `60` |
| **Max Players** | The most players in a match | `16` |
| **Late Joiners** | How a player who joins a [Consensus](consensus.md#late-joiners) match under way gets its state. Each player can have their own | **Checked** |
| **Late Join Limit** | With **Checked**, how many seconds a late joiner may take to play the match from its start, from 1 to 3600 | `20` |
| **Host Migration** | When the host leaves, another player's machine takes the match over. It needs **Hosting Mode** at **Player Hosted** | off |
| **Propagate Ownership** | Attached Actors get their parent's owner too. See [Ownership](../simulated-code/ownership.md#children-get-the-owner-too) | on |
| **Max Rewind** | How many seconds back physics queries can look, for lag compensation | `0` |
| **Prediction** | How clients keep up. See [Prediction](#prediction) | **Rollback** |
| **Prediction Range** | With **Rollback**, how far from this player's Actors a client predicts, in centimeters | `0`: everything is predicted |
| **Correction Smoothing** | How softly Actors move to their right place after a wrong guess. `2` takes twice as long, `0` jumps at once. Each player can have their own | `1` |
| **Authenticator** | Who may join: your `UMatchAuthenticator` class | anyone can join |
| **Desync Check** | Runs each tick again to find what doesn't agree (see [Testing your game](../testing/README.md)) | off |
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Every machine in a match needs a build with the same settings. After you change one, build the game again for everyone.
{% endhint %}

## Pick good values

* **Max players:** network traffic grows with the square of it, so set only what your game needs.
* **Host migration:** the new host can only restore what that player could see. Leave it off in a game that [hides information from players](hiding-state.md). See [When the host leaves](where-a-match-is-played/when-the-host-leaves.md).
* **Authenticator:** without one, anyone can join. See [Choose who can join](who-may-join.md).
* **Max rewind:** `0` keeps no history of colliders. See [Physics](../world/physics/README.md).

## The tick rate

A *tick* is a fixed step of the match's time. The tick rate is how many ticks run each second, from 1 to 1000. The match's delta time is one tick. A change takes effect in the next match.

Every player uses the rate of the host.

{% tabs %}
{% tab title="Unity" %}
You set it in the Inspector, in one place:

* **Without a PurrNet NetworkManager in the scene**, it is the **Tick Rate** of the scene's `PurrRunner`, which is 60 unless you change it.
* **With one**, it is the manager's **Tick Rate**. The match runs at the same rate as PurrNet's own RPCs and SyncVars. A new NetworkManager starts at 20.

To set it from plain C#, set `PurrRunner.current.tickRate` for the next match, or `NetworkManager.tickRate` before the manager starts.

The rate is read as the game starts and stays the same for the whole match. Unity's **Fixed Timestep** only affects Unity's own physics.

{% version range="<0.36.0" %}
Set it with `tickRate` in the `Settings` attribute. Without it, the match follows **Fixed Timestep**. From 0.36.0 on, `tickRate` there is a compile error: remove it, and set **Tick Rate** in the Inspector.
{% endversion %}
{% endtab %}

{% tab title="Godot" %}
Set Godot's own **Physics > Common > Physics Ticks per Second**. A tick's `delta` is one tick.

To run the game at another rate, set the `Purr` runner's `tick_rate` in its Inspector. 0 keeps the game's rate.
{% endtab %}

{% tab title="Godot C#" %}
Set `tickRate` in the `Settings` attribute. Without the attribute, the game ticks 60 times a second.
{% endtab %}

{% tab title="Three.js" %}
Set `tickRate` in the options of `purr()`.
{% endtab %}

{% tab title="Unreal" %}
Set **Project Settings > Plugins > PurrNet Cheetah > Tick Rate**.
{% endtab %}
{% endtabs %}

## Prediction

Clients keep up with the host by *rollback*. A client guesses the other players' inputs, and runs ticks again when a guess was wrong.

{% tabs %}
{% tab title="Unity" %}
You can choose another way with `prediction`:

| Value | What it does |
|---|---|
| `Prediction.Rollback` | Little or no input delay. A client guesses others' inputs and runs ticks again when a guess was wrong |
| `Prediction.Delay` | Never guesses. It delays input until it reaches the host in time |
| `Prediction.Owned` | Predicts what this player owns, and its children. Everything else is shown from the host's confirmed ticks |

With `predictionRange`, objects farther away than the range show their last confirmed state.

{% version range=">0.58.0" %}
Players hear each other's inputs a little before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, set `earlyInputs = false` in the `Settings` attribute.
{% endversion %}
{% endtab %}

{% tab title="Godot" %}
You can choose another way in **Project Settings > Cheetah > Prediction**:

| Value | What it does |
|---|---|
| **Rollback** | Little or no input delay. A client guesses others' inputs and runs ticks again when a guess was wrong |
| **Delay** | Never guesses. It delays input until it reaches the host in time |
| **Owned** | Predicts what this player owns, and its children. Everything else is shown from the host's confirmed ticks |

{% version range=">0.58.0" %}
Players hear each other's inputs a little before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, turn off **Project Settings > Cheetah > Early Inputs**.
{% endversion %}
{% endtab %}

{% tab title="Godot C#" %}
You can choose another way with `prediction`:

| Value | What it does |
|---|---|
| `Prediction.Rollback` | Little or no input delay. A client guesses others' inputs and runs ticks again when a guess was wrong |
| `Prediction.Delay` | Never guesses. It delays input until it reaches the host in time |
| `Prediction.Owned` | Predicts what this player owns, and its children. Everything else is shown from the host's confirmed ticks |

With `predictionRange`, objects farther away than the range show their last confirmed state.

{% version range=">0.58.0" %}
Players hear each other's inputs a little before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, set `earlyInputs = false` in the `Settings` attribute.
{% endversion %}
{% endtab %}

{% tab title="Three.js" %}
You can choose another way with `prediction`:

```ts
purr({ prediction: "owned" })
```

| Value | What it does |
|---|---|
| `"rollback"` | Little or no input delay. A client guesses others' inputs and runs ticks again when a guess was wrong |
| `"delay"` | Never guesses. It delays input until it reaches the host in time |
| `"owned"` | Predicts what this player owns, and its children. Everything else is shown from the host's confirmed ticks |

With `predictionRange`, entities farther away than the range show their last confirmed state. It only works with `"rollback"`.

{% version range="<=0.56.0" %}
`prediction` and `predictionRange` do nothing. Clients always use rollback.
{% endversion %}

{% version range=">0.58.0" %}
Players hear each other's inputs a little before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, pass `earlyInputs: false` to `purr()`.
{% endversion %}
{% endtab %}

{% tab title="Unreal" %}
You can choose another way in **Project Settings > Plugins > PurrNet Cheetah > Prediction**:

| Value | What it does |
|---|---|
| **Rollback** | Little or no input delay. A client guesses others' inputs and runs ticks again when a guess was wrong |
| **Delay** | Never guesses. It delays input until it reaches the host in time |
| **Owned** | Predicts the Actors this player owns, and those attached to them. Everything else is shown from the host's confirmed ticks |

With **Prediction Range**, Actors farther away than the range show their last confirmed state. It only works with **Rollback**.

{% version range="<=0.56.0" %}
**Prediction** and **Prediction Range** do nothing. Clients always use rollback.
{% endversion %}

{% version range=">0.58.0" %}
Players hear each other's inputs a little before the tick they're for, so they guess less. A cheater could use that moment to react first. If that would be unfair in your game, turn off **Early Inputs** in the same place.
{% endversion %}
{% endtab %}
{% endtabs %}

### Other players overshoot when they stop

A client guesses that another player still holds what they last held, for up to 0.15 seconds. So when they let go, you see them go a little too far and ease back. Your own player never does this.

{% tabs %}
{% tab title="Unity / Godot C#" %}
To have less of it:

* **Show others from confirmed ticks.** Set `prediction = Prediction.Owned`. They no longer overshoot, and are shown slightly in the past. So is everything else you don't own: a ball you push moves once the host has confirmed it.
* **Guess less.** Give your own input an [`Extrapolate` method](../world/input/your-own-input.md#write-your-own-guess).
* **Ease back more softly.** Set **Correction Smoothing** to `2`. In Unity it's on the `PurrRunner`, under **Advanced Settings**. In Godot it's in **Project Settings > Cheetah**. They still go as far.
{% endtab %}
{% tab title="Godot" %}
To have less of it:

* **Show others from confirmed ticks.** Set **Project Settings > Cheetah > Prediction** to **Owned**. They no longer overshoot, and are shown slightly in the past. So is everything else you don't own: a ball you push moves once the host has confirmed it.
* **Guess less.** Mark the movement in [your own input](../world/input/your-own-input.md#how-a-guest-guesses-other-players-input) with `#@dont_extrapolate`. Others then stop at once in a guess.
* **Ease back more softly.** Set **Project Settings > Cheetah > Correction Smoothing** to `2`. They still go as far.
{% endtab %}
{% tab title="Three.js" %}
To have less of it:

* **Show others from confirmed ticks.** Set `prediction: "owned"`. They no longer overshoot, and are shown slightly in the past. So is everything else you don't own: a ball you push moves once the host has confirmed it.
* **Guess less.** Mark the movement in [your own input](../world/input/your-own-input.md#how-a-guest-guesses-other-players-input) with `@dontExtrapolate`. Others then stop at once in a guess.
* **Ease back more softly.** Pass `correctionSmoothing: 2` to `Simulation.load`. They still go as far.
{% endtab %}
{% tab title="Unreal" %}
To have less of it:

* **Show others from confirmed ticks.** Set **Prediction** to **Owned**. They no longer overshoot, and are shown slightly in the past. So is everything else you don't own: a ball you push moves once the host has confirmed it.
* **Guess less.** Mark the movement in [your own input](../world/input/your-own-input.md#how-a-guest-guesses-other-players-input) with `meta = (DontExtrapolate)`. Others then stop at once in a guess.
* **Ease back more softly.** Set **Correction Smoothing** to `2`. They still go as far.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Details

The attribute has seven more fields, for games built by `purr` with no engine: `title`, `appId`, `version`, `startScene`, `stats`, `debugViews` and `ticksAlongsideViews`. In Unity they change nothing:

* A Unity build's title, app ID and version are its Player Settings.
* The match starts in the first simulated scene of the Scene List. See [Scenes in a match](../world/scenes.md).
* The match's ticks run on Unity's frames.
{% endtab %}

{% tab title="Godot / Godot C#" %}
## Details

The game's title is Godot's **Application > Config > Name**.

**For a headless build,** set the keys in `project.godot` before building. For example, to allow eight players, put `max_players=8` under `[cheetah]`. The other keys are:

* `cheetah/host_migration`
* `cheetah/max_rewind`, in seconds
* `cheetah/prediction`: `0` Rollback, `1` Delay, `2` Owned
* `cheetah/correction_smoothing`
* `cheetah/authenticator`
* `cheetah/debug/desync_check`
{% endtab %}
{% endtabs %}

## Next

* [Host, join and leave](where-a-match-is-played.md): open a match and let others in.
* [Choose who can join](who-may-join.md): write an authenticator.
* [When the host leaves](where-a-match-is-played/when-the-host-leaves.md): how host migration works.
