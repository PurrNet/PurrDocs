---
description: >-
  Rules that keep predicted gameplay correct: what may change in a tick, what
  to use instead of RPCs and SyncVars, and what to test.
---

# Best practices

When a predicted object jitters, repeats a sound or differs between machines, one of these rules is usually the reason.

## Put everything that changes in state

Every value that changes during the game and affects a later tick belongs in `STATE`: velocity, cooldowns, counters, targets, the current mode. A normal field keeps its new value after a rollback, so the replay starts from something wrong. [State handling](state-handling.md) shows where the line is.

Set Inspector fields once and leave them alone. If a value can change during the game, copy it into state.

## Keep simulation replay-safe

`Simulate` can run several times for the same tick. Inside it, change only state and predicted objects. Anything that can't be undone has to happen elsewhere:

| What | Where |
| --- | --- |
| Sounds, particles, UI | `UpdateView`, or a [Predicted Event](effects-and-sounds.md) |
| Rewards, saving, analytics | On the server, behind `isServer` |
| Something every machine does once | Behind `predictionManager.isVerifiedView` |

```csharp
public struct GoalState : IPredictedData<GoalState>
{
    public int score;
    public void Dispose() { }
}

public class Goal : PredictedIdentity<GoalState>
{
    private PredictedEvent _scored;

    protected override void LateAwake()
    {
        _scored = new PredictedEvent(predictionManager, this);
        _scored.AddListener(() => Debug.Log("Cheer!"));
    }

    // Call this from Simulate in another predicted script
    public void Score()
    {
        // Runs on every replay
        currentState.score++;

        // The listener runs once
        _scored.Invoke();
    }
}
```

## Don't mix regular networking into predicted gameplay

A predicted script is not a Network Identity. Lion's usual tools don't take part in a rollback, so inside predicted gameplay use the predicted version:

| Instead of | Use |
| --- | --- |
| RPCs that change gameplay | [Input](input-handling.md) for what the player wants, state for the result |
| `SyncVar` and other sync types | Fields in your state |
| `Instantiate` and `Destroy` | [`hierarchy.Create` and `hierarchy.Delete`](predicted-hierarchy.md) |
| Network Transform | [Predicted Transform](built-in-components/predicted-transform.md) or [Predicted Rigidbody](built-in-components/predicted-rigidbody-2d-and-3d.md). Never put both on one object. |
| Network Animator | Set the Animator's parameters [in `UpdateView`](views-and-interpolation.md) |
| A reference to a Transform, GameObject or script | [Its ID](predicted-object-references.md) |

RPCs and sync types are still fine for chat, menus or a player's name. If a predicted prefab needs them, put a [Network Identity](built-in-components/predicted-identity-spawner.md) on it.

## Read time and random numbers from PurrDiction

A replay has to see the same time and the same random numbers as the first run. So don't use `Time` or `UnityEngine.Random` in `Simulate`:

| Instead of | Use |
| --- | --- |
| `Time.deltaTime` | The `delta` that `Simulate` gets |
| `Time.time` | `predictionManager.time.time` |
| `Random.Range` | `predictionManager.random.Next(min, max)` or `NextFloat(min, max)` |

## Test as a client, with a bad connection

A host is the server and never has to correct itself, so most mistakes only show on a client. Test with a second editor and [simulated latency and packet loss](../systems-and-modules/transports/simulating-latency.md), and try:

* spawning and deleting objects while latency is high
* a player who joins in the middle of the match, and one who leaves and comes back
* a change of owner
* different frame rates
* a teleport or a big correction

The profiler under **Tools > PurrDiction > Analysis > Profiler** shows which state takes the most bandwidth.

## Next

* [Security](security.md): what a modified client can and can't do.
* [Prediction policies](prediction-policies.md): choose the cheapest one that feels right.
* [Development shortcuts](development-shortcuts.md): what you can get away with in a prototype.
