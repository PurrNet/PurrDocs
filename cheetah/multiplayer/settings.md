---
description: Set how fast the match ticks, how many can play, how clients keep up, and who may join, once for the whole game.
---

# A game's settings

Some things describe the match itself rather than any one object: how fast it ticks, how many players it holds,
whether another player takes it over when its host leaves. You set these once for the whole game.

Every machine in a match needs a build with the same settings. The tick rate the host uses is the one every player
uses.

## What you can set

| Setting | What it does |
|---|---|
| Tick rate | Ticks per second, from 1 to 1000. The match's delta time is one tick. A change takes effect in the next match |
| Max players | The most players in a match. Network traffic grows with the square of it. Players need builds with the same value to play together |
| Max rewind | How many seconds back physics queries can look, for lag compensation ([Physics](../world/physics/README.md)). `0` keeps no history of colliders |
| Host migration | When the host leaves, another player's machine takes the match over ([When the host leaves](where-a-match-is-played/when-the-host-leaves.md)). It can only restore what that player could see, so leave it off in a game that hides state from players ([Hiding state from players](hiding-state.md)) |
| Authenticator | Who may join ([Who may join a match](who-may-join.md)). Without one, anyone can join |

## Where you set them

{% tabs %}
{% tab title="Unity" %}
One line of C#, once, in any script of the game:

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

A field you leave out keeps its default.

| Field | What it does | Default |
|---|---|---|
| `maxPlayers` | Max players, from 1 to 65536 | `16` |
| `prediction` | How clients keep up. `Prediction.Rollback` has little or no input delay: a client guesses others' inputs and runs ticks again when a guess was wrong. `Prediction.Delay` never guesses, and delays input until it reaches the host in time | `Prediction.Rollback` |
| `predictionRange` | With `Prediction.Rollback`, how far from this player's objects a client predicts, in world units. Objects farther away show their last confirmed state. Needs a `Transform` | everything is predicted |
| `maxRewind` | Max rewind, in seconds | `0` |
| `hostMigration` | Host migration | `false` |
| `shards` | Splits the world between several servers by position, for worlds too big for one. Needs `reach` | `false` |
| `reach` | With `shards`, how far anything in the game can see or act, in world units | none |
| `authenticator` | Who may join: `typeof` a `MatchAuthenticator<T>` of yours | anyone can join |

### The tick rate

You set the tick rate in the Inspector, in one place:

* **With a PurrNet NetworkManager in the scene**, it is the manager's **Tick Rate**. The match and PurrNet's own RPCs
  and SyncVars run at the same rate. A new NetworkManager starts at 20.
* **Without one**, it is the **Tick Rate** of the scene's `PurrRunner`, which is 60 unless you change it.

`Match.deltaTime` is one tick. The rate is read as the game starts and stays the same for the whole match. Players who
join run at the rate of the match they join. Unity's **Fixed Timestep** only affects Unity's own physics.

To set it from plain C#, set `NetworkManager.tickRate` before the manager starts, or `PurrRunner.current.tickRate` for
the next match.

{% hint style="warning" %}
Before v0.36.0 you set it with `tickRate` in the `Settings` attribute, or it followed Fixed Timestep. Using `tickRate`
there is now a compile error: remove it and set **Tick Rate** in the Inspector.
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
One line of C#, once, in any script of the game:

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

A field you leave out keeps its default.

| Field | What it does | Default |
|---|---|---|
| `tickRate` | Ticks per second. `Match.DeltaTime` is one tick | 60 Hz |
| `maxPlayers` | Max players, from 1 to 65536 | `16` |
| `prediction` | How clients keep up. `Prediction.Rollback` has little or no input delay: a client guesses others' inputs and runs ticks again when a guess was wrong. `Prediction.Delay` never guesses, and delays input until it reaches the host in time | `Prediction.Rollback` |
| `predictionRange` | With `Prediction.Rollback`, how far from this player's objects a client predicts, in world units. Objects farther away show their last confirmed state. Needs a node's position | everything is predicted |
| `maxRewind` | Max rewind, in seconds | `0` |
| `hostMigration` | Host migration | `false` |
| `shards` | Splits the world between several servers by position, for worlds too big for one. Needs `reach` | `false` |
| `reach` | With `shards`, how far anything in the game can see or act, in world units | none |
| `authenticator` | Who may join: `typeof` a `MatchAuthenticator<T>` of yours | anyone can join |
{% endtab %}

{% tab title="Godot" %}
Open **Project Settings > Cheetah**. **Debug > Desync Check** shows when **Advanced Settings** is on.

| Setting | What it is | Default |
|---|---|---|
| **Max Players** | Max players | `4` |
| **Host Migration** | Host migration | off |
| **Max Rewind** | Max rewind, in seconds | `0` |
| **Authenticator** | Who may join: the script of your `MatchAuthenticator` | anyone can join |
| **Debug > Desync Check** | Runs each tick again to find what doesn't agree (the desync check, in [Testing your game](../testing/README.md)) | off |

The tick rate is Godot's own, **Physics > Common > Physics Ticks per Second**, and a tick's `delta` is one tick. The
`Purr` runner's `tick_rate`, in its Inspector, runs the game at another rate (0 keeps the game's).

The game's title is **Application > Config > Name**.

Clients keep up by rollback: a client guesses the other players' inputs, and runs ticks again when a guess was wrong.

For a headless build, set the keys in `project.godot` before building. For example, to allow eight players, put
`max_players=8` under `[cheetah]`. The other keys are `cheetah/host_migration`, `cheetah/max_rewind` (in seconds),
`cheetah/authenticator` and `cheetah/debug/desync_check`.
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

| Option | What it is | Default |
|---|---|---|
| `tickRate` | Tick rate. `Match.deltaTime` is one tick | `60` |
| `maxPlayers` | Max players | `16` |
| `maxRewind` | Max rewind, in seconds | `0` |
| `hostMigration` | Host migration. It works in relay rooms | `false` |
| `authenticator` | Who may join: the module of your `MatchAuthenticator`, like `"./src/auth.ts"`. A dedicated server built with `purr-server` uses the same one | anyone can join |
| `title` | The game's name | the name in `package.json` |

Clients keep up by rollback: a client guesses the other players' inputs, and runs ticks again when a guess was wrong.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
`Prediction.Owned` predicts what this player owns (and its children). Everything else is shown from the host's
confirmed ticks.

The attribute has seven more fields, for games built by `purr` with no engine: `title`, `appId`, `version`,
`startScene`, `stats`, `debugViews` and `ticksAlongsideViews`. In Unity they change nothing:

* A Unity build's title, app ID and version are its Player Settings.
* The match starts in the first simulated scene of the Scene List (see [Which scenes a match plays](../world/scenes.md)).
* The match's ticks run on Unity's frames.
{% endtab %}

{% tab title="Godot C#" %}
A game with no `[assembly: Settings(...)]` takes its settings from **Project Settings > Cheetah**, as GDScript does:
Max Players (4 unless you change it), Host Migration and Max Rewind, and it ticks 60 times a second.

Once the game has the attribute, the attribute is all of its settings. A field it leaves out has the attribute's
default, not the Project Settings value.

The game's title is Godot's **Application > Config > Name**.

For a headless build, set the keys in `project.godot` before building. For example, to allow eight players, put
`max_players=8` under `[cheetah]`. The other keys are `cheetah/host_migration`, `cheetah/max_rewind` (in seconds),
`cheetah/authenticator` and `cheetah/debug/desync_check`.
{% endtab %}
{% endtabs %}

## Next

* [Where a match is played](where-a-match-is-played.md) to host and join.
* [Who may join a match](who-may-join.md) to write an authenticator.
* [When the host leaves](where-a-match-is-played/when-the-host-leaves.md) for host migration.
