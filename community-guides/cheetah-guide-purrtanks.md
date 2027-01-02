---
description: by Shelby
---

# PurrTanks - Open Source Cheetah Example Project

## Introduction
This guide will give an overview of PurrTanks, a small open source project built to show different features of Cheetah! It is split into different sections to cover each main feature, so feel free to poke around for the exact feature you are looking for! Each section links to the source, so you can see exactly where each snippet is coming from, as well as the relevant documentation, so you can learn more about how it works and how to use it in your own project!

| Menu | Gameplay |
| --- | --- |
| <img src="../.gitbook/assets/purrtanks-menu.jpg" alt="The PurrTanks main menu"> | <img src="../.gitbook/assets/purrtanks-match.jpg" alt="Two tanks in a match"> |

## Getting Started
To get started, you can download the project, or view the source on [GitHub](https://github.com/shelbyjuno/PurrTanks). If you just want to see it in action, you can also [play it in your browser](https://shelbyjuno.github.io/PurrTanks/) (you'll need 2 players)!

## Creating and Joining a Room

Before we can play, we need a room! To create one, we can call `Session.OpenAsync` from our `MainMenu`, and it will load the `Game` scene for us as well:

[MainMenu.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/UI/MainMenu.cs#L17-L22)
```csharp
public async void CreateRoom()
{
    ...
    var result = await Session.OpenAsync(scene: GameScene);
    if (!result.ok) ShowError(result.message);
}
```

Joining is the same idea, using `Session.JoinAsync` with the room code.

To leave, we can just call `Session.Leave()`. We also hook into `Session.Disconnected` to go back to the menu, so it covers losing connection too:

[LeaveMatch.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/UI/LeaveMatch.cs#L10-L18)
```csharp
void OnEnable() => Session.Disconnected += ReturnToMenu;
void OnDisable() => Session.Disconnected -= ReturnToMenu;

void Update()
{
    if (Keyboard.current.escapeKey.wasPressedThisFrame) Session.Leave();
}

void ReturnToMenu(DisconnectReason reason, string message) => SceneManager.LoadScene(MenuScene);
```

**Docs:** [Host, join and leave](../cheetah/multiplayer/where-a-match-is-played.md)

## Players Joining and Leaving

Now that players can join, we need to keep track of them. In `PlayerSeats`, we give each player a seat from 0 to 3, which decides their color and spawn point. Cheetah has built-in events for players joining and leaving, so we can just hook into those:

[PlayerSeats.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/PlayerSeats.cs#L15-L21)
```csharp
[On<Events.PlayerJoined>]
void TakeSeat(Events.PlayerJoined e)
{
    int emptySeat = seats.IndexOf(default);
    seats[emptySeat] = e.player;
    playerCount++;
}
```

We only have 4 seats, so we also limit the match to 4 players with `[assembly: Settings(maxPlayers = 4)]`.

**Docs:** [Built-in events](../cheetah/simulated-code/events/built-in-events.md), [Match settings](../cheetah/multiplayer/settings.md)

## Round States

[`RoundManager`](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/RoundManager.cs) is what runs the whole match! It's a simple state machine that runs every tick:

1. `Waiting`, until we have enough players.
2. `Countdown`, where we generate the map and count down to the round.
3. `Playing`, until there is only one tank left (or none).
4. `RoundOver`, where we show the winner, and then go back to the countdown.

You may be curious how the state and timer get synced, and the answer is that we don't have to! They are just normal fields on a `SimulatedIdentity`, so they are the same for every player.

This is far from the only or best way to do a state machine, so I would recommend writing a more robust system if your game requires!

**Docs:** [Simulated scripts](../cheetah/simulated-code/simulated-scripts.md)

## Random Map

To keep each round different, let's generate a new map every time! In `MapGenerator`, we go over each tile, skip the spawn points, and have a 5% chance to place a wall:

[MapGenerator.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/MapGenerator.cs#L29)
```csharp
if (Random.value < 0.05f)
```

This is the normal Unity `Random` (e.g. `Random.Range`, `Random.value`, etc.), but in simulated code every player gets the same numbers. That means everyone builds the same map, and we never have to send it.

**Docs:** [Random numbers](../cheetah/simulated-code/random.md)

## Spawning the Tanks

Now that everyone has a seat, we can spawn the tanks! For each player, we create a tank and give them ownership of it, which is what lets them control it:

[TankSpawner.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankSpawner.cs#L19-L21)
```csharp
var tank = Instantiate(tankPrefab, spawnPoints[seat].position, spawnPoints[seat].rotation);
tank.seat = seat;
tank.GiveOwnership(player);
```

**Docs:** [Spawning objects](../cheetah/simulated-code/spawning.md), [Ownership](../cheetah/simulated-code/ownership.md)

## Player Input

Now that we have our tanks, we need a way to control them. Our `TankInput` struct holds all of the input we want to use in our simulation:

[TankControls.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankControls.cs#L6-L11)
```csharp
public struct TankInput : IInput
{
    [Clamp(-1, 1)] public Vector2 move;
    [Absolute] public Vector3 aimPoint;
    [Accumulate] public bool shoot;
}
```

You may be curious what these attributes do, as each one is there for a reason:

* `[Clamp]` limits the value, so nobody can cheat by sending a bigger one.
* `[Absolute]` keeps the last value if another player's input is late, so their turret doesn't suddenly aim somewhere else.
* `[Accumulate]` makes sure we don't miss a quick click between ticks, and resets after a tick has used it, so we don't keep shooting by accident.

To send it, we fill in the struct every frame in `TankControls` (just a normal `MonoBehaviour`), and pass it to `PurrRunner.current.SetInput`. Then, we can use it in any `[Simulate]` method:

[TankMovement.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankMovement.cs#L22-L23)
```csharp
[Simulate, With<Owner>]
void HandleInput(in TankInput input) => Move(new Vector3(input.move.x, 0f, input.move.y));
```

Keep in mind there are far simpler ways to handle input, but this allows you to have more control over how it is sent and processed.

**Docs:** [Your own input type](../cheetah/world/input/your-own-input.md)

## Moving and Aiming the Tank

We split the tank into two scripts, `TankMovement` to drive the body with a normal `CharacterController`, and `TankTurret` to aim and shoot. Both of them use the same `TankInput`.

For the turret, we want to aim from where the tank is *after* it has moved, and we can do that by adding `After<TankMovement>`:

[TankTurret.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankTurret.cs#L18-L25)
```csharp
[Rotation] Quaternion aim = Quaternion.identity;

[Simulate, With<Owner>, After<TankMovement>]
void HandleInput(in TankInput input)
{
    AimAt(input.aimPoint);
    ...
}

[View]
void ShowAim() => turretModel.rotation = aim;
```

### What Does `[Rotation]` Do?

Cheetah already smooths the tank for us, but since we rotate the turret model ourselves, we need to let Cheetah know that `aim` is a rotation. Now when we read it in a `[View]`, it turns smoothly between ticks, and eases back into place if a prediction was wrong! Our simulated code still gets the exact value, so this won't affect where we shoot.

The body is rotated in `[Simulate]` instead, which skips this smoothing. This is just personal preference, as I liked the snappier look. The same can be done for the turret if you want!

[TankMovement.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankMovement.cs#L36-L37)
```csharp
[Simulate, With<Owner>] // This could be View instead of Simulate for a smoother rotation.
void ShowHeading() => tankBody.rotation = heading;
```

**Docs:** [Characters](../cheetah/world/physics/character.md), [Choose what runs first](../cheetah/simulated-code/simulated-scripts/execution-order.md), [Smooth a model you place yourself](../cheetah/simulated-code/views/smoothing.md)

## Shooting

When we shoot, we spawn a `Bullet`, which moves itself with a `SphereCast` every tick. If it hits a wall it bounces once, and if it hits a tank, it's game over for that tank!

Cheetah has built-in collision detection using Events (e.g. `Events.Touched`), however this example was just easier to implement with a `SphereCast`.

The muzzle smoke is only visual, so we don't want it to be a part of our simulation. To do this, we can just put it inside of a `View`:

[TankTurret.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/Tank/TankTurret.cs#L47)
```csharp
View(() => Instantiate(muzzleSmoke, barrelTip, Quaternion.identity));
```

Just keep in mind that any class using `View(...)` needs to be `partial`!

**Docs:** [Raycasts and queries](../cheetah/world/physics/queries.md), [Built-in events](../cheetah/simulated-code/events.md#built-in-events), [Effects and sounds](../cheetah/simulated-code/effects.md)

## Showing the Match on Screen

The last thing we need is to show everyone what is going on! For most of the text, `RoundUI` (another normal `MonoBehaviour`) can just read the current state from our `RoundManager`.

For the winner, we send an event when the round ends, and subscribe to it in `RoundUI`:

[RoundManager.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/RoundManager.cs#L83) and [RoundUI.cs](https://github.com/shelbyjuno/PurrTanks/blob/b930983a70c397d21a2f5a3918ebdc229bd4ddcb/Assets/Scripts/UI/RoundUI.cs#L15)
```csharp
// RoundManager
Match.Send(new RoundEnded { winnerSeat = FindLastTankSeat() });

// RoundUI
PurrEvents.Subscribe<RoundEnded>(ShowResult, verified: true);
```

You may wonder why we need `verified: true`, and that is because our game predicts ahead, and sometimes it can be wrong. This way, we wait for the server to confirm the result, and never show the wrong winner!

**Docs:** [Events](../cheetah/simulated-code/events.md), [Listen from a HUD](../cheetah/simulated-code/events/details.md#listen-from-a-hud), [Showing the match on screen](../cheetah/simulated-code/views.md)

## Conclusion
Feel free to open an issue or a pull request on [GitHub](https://github.com/shelbyjuno/PurrTanks) if you find a problem or want to add something!

If you have any questions, feel free to ask in the [Discord server](https://discord.gg/HnNKdkq9ta)!
