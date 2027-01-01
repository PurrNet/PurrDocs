---
description: Who controls an object in PurrNet Lion, and how to check it with isController.
---

# Controller

The controller is whoever is in charge of an object right now: the player who owns it, or the server if it has no owner. If the owner disconnects and the object stays, the server controls it.

Check it with `isController` in any networked script:

```csharp
private void Update()
{
    if (!isController)
        return;

    // Runs on one machine only: the owner's, or the server
}
```

Use it for objects that sometimes have an owner, such as a car. It drives itself on the server until a player owns it.

If your script has an [Owner Auth](owner-auth.md) setting, pass it along. When it is `false`, only the server is the controller:

```csharp
[SerializeField] private bool _ownerAuth = true;

private void Update()
{
    if (!IsController(_ownerAuth))
        return;
}
```
