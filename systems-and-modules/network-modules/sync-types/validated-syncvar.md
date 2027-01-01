---
description: Let the owner change a value right away and have the server check it. A refused change is undone.
---

# Validated SyncVar

The owner sets a Validated SyncVar and sees the change right away. The server then accepts or refuses it. If the server refuses, the owner gets the old value back. Use it when a click should feel instant but players could cheat with the value.

## Check a change on the server

Return `true` from `serverValidation` to accept the new value. Here a player picks a team, and the server refuses a full one:

```csharp
private ValidatedSyncVar<int> team = new();

protected override void OnSpawned()
{
    team.serverValidation += CanJoin;
    team.onValidationFail += OnRefused;
    team.onChanged += ShowTeam;
}

private void PickTeam(int newTeam)
{
    if (isOwner)
        team.value = newTeam;
}

// Runs on the server
private bool CanJoin(int oldTeam, int newTeam)
{
    return newTeam is 1 or 2 && !IsFull(newTeam);
}

// Runs for the owner
private void OnRefused(int refused, int current)
{
    Debug.Log($"Team {refused} is full. You stay in {current}.");
}

private void ShowTeam(int newTeam, bool validated)
{
    Debug.Log($"Team {newTeam}, accepted: {validated}");
}
```

## When the events run

| What happens | The owner | Other players |
|---|---|---|
| The owner sets a value | `onChanged` right away, with `validated` false | Nothing yet |
| The server accepts it | `onChanged` again, with `validated` true | `onChanged`, with `validated` true |
| The server refuses it | `onChanged` with the old value and `validated` true, then `onValidationFail` | Nothing |

`onChangedWithOld` runs at the same times and also gives you the old value.

## Good to know

* **The owner and the server can set it.** The server's own changes are checked too. When anyone else sets it, nothing happens.
* **With several `serverValidation` methods**, all of them have to return `true`.
* **If the owner changes it quickly several times**, they always see their latest value. Answers to earlier changes are ignored.

## Next

* [SyncVar](syncvar.md): a value that doesn't need a check.
* [Ownership](../../network-identity/ownership.md): who owns an object, and how to change it.
