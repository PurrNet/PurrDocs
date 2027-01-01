---
description: Call an event for every player with a SyncEvent. You can connect it in the Inspector like a UnityEvent.
---

# SyncEvent

A SyncEvent is an event that you invoke on the server and that runs for every player. Use it for things that happen once, such as a goal or an explosion, and when you want to connect them in the Inspector.

## Invoke an event for everyone

```csharp
[SerializeField] private SyncEvent<int> onGoal = new();

protected override void OnSpawned()
{
    onGoal.AddListener(ShowGoal);
}

// Call this on the server
private void ScoreGoal(int team)
{
    onGoal.Invoke(team);
}

private void ShowGoal(int team)
{
    Debug.Log($"Team {team} scored!");
}
```

An event can have up to five values, for example `SyncEvent<PlayerID, int>`, or none: `SyncEvent`. Instead of `AddListener` and `RemoveListener` you can write `+=` and `-=`.

## Connect it in the Inspector

With `[SerializeField]` it looks like a `UnityEvent`, so a designer can add what should happen:

<figure><img src="../../../.gitbook/assets/image (9) (1).png" alt="A SyncEvent in the Inspector, like a UnityEvent"><figcaption></figcaption></figure>

## Good to know

* **The owner can invoke it instead.** Use `new(ownerAuth: true)`.
* **Late joiners don't get earlier events.** For something that stays, such as an open door, use a [SyncVar](syncvar.md).

## Next

* [Remote Procedure Calls](../../remote-procedure-call-rpc/README.md): the same from code, with more options.
* [Sync Types](README.md): all of them, and what they share.
