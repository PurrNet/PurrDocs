---
description: Keep rounds, phases and other states of your game the same for every player with PurrNet Lion's State Machine.
icon: table-cells
---

# Network State Machine

The State Machine keeps all players in the same state of your game: a countdown, then a wave of enemies, then the boss, then the shop. One machine changes the state, and everyone follows. You can also use it for the states of one player.

{% embed url="https://youtu.be/rJm0YPoLBGs" %}

## Set up the scene

1. Add an object with a **State Machine** (**Add Component > PurrNet > State Machine**).
2. For each state, add a child object with a script for that state (see below).
3. Drag the states into the State Machine's list, in the order they're played.

<figure><img src="../.gitbook/assets/image (2) (1) (1) (1) (1).png" alt=""><figcaption><p>A State Machine with its states as children</p></figcaption></figure>

When it spawns, the State Machine enters the first state in the list. In its Inspector you can see the current state while you play, and switch to another.

## Write a state

A state is a script that derives from `StateNode`. This countdown runs for five seconds, then moves on:

```csharp
using PurrNet.StateMachine;
using UnityEngine;

public class CountdownState : StateNode
{
    private float _timeLeft;

    public override void Enter()
    {
        _timeLeft = 5f;
    }

    public override void StateUpdate()
    {
        _timeLeft -= Time.deltaTime;

        // Only the server may change the state
        if (isServer && _timeLeft <= 0f)
            machine.Next();
    }

    public override void Exit()
    {
        Debug.Log("Go!");
    }
}
```

`Enter`, `StateUpdate` and `Exit` run on every machine. `StateUpdate` runs every frame while the state is active. A `StateNode` is a `NetworkBehaviour`, so RPCs and SyncVars work in it.

## Change the state

Inside a state, use `machine`. In other scripts, use a reference to the State Machine:

```csharp
machine.Next();              // The next one in the list
machine.Previous();          // The one before
machine.SetState(shopState); // This one
```

After the last state, `Next` starts again at the first.

Only the server can change the state. If the owner should do it, such as for the states of a player's character, turn on **Owner Auth** on the State Machine.

## Give a state data

Derive from `StateNode<T>` to receive a value when the state starts, for example the number of the wave:

```csharp
using PurrNet.StateMachine;
using UnityEngine;

public class WaveState : StateNode<int>
{
    public override void Enter(int wave)
    {
        Debug.Log($"Wave {wave}");
    }
}
```

Pass the value when you change the state:

```csharp
machine.Next(5);
machine.SetState(waveState, 5);
```

If the state is entered without a value, `Enter()` runs instead of `Enter(int wave)`.

## Good to know

* **Late joiners** enter the current state, with its data.
* **The change isn't instant.** It happens at the end of the frame, so `machine.currentStateNode` is still the old one right after `Next()`.

## Next

* [More about states](state-machine-auto-networked/details.md): conditions, adding states while playing, and every member.
* [Awaitable RPC](../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md): wait until all players are ready.
