---
description: Keep a networked object when the scene changes in PurrNet Lion, with DontDestroyOnLoad.
---

# Don't destroy on load

Some networked objects should stay when the scene changes, such as a chat or a player's inventory. Use Unity's `DontDestroyOnLoad`, as you would in any game.

## Keep an object

Move it in `Awake`, before the network starts:

```csharp
private void Awake()
{
    DontDestroyOnLoad(gameObject);
}
```

Then turn on **Always Include Dont Destroy On Load Scene** in your [Network Rules](../network-manager/network-rules.md), so Lion looks for networked objects there. You don't need this if your Network Manager has **Dont Destroy On Load** on too.

## Good to know

* **"Not Spawned" in the inspector** means that Lion doesn't know the object. Check that rule, and that the object moves before the network starts.
* **The object has to be the root of its hierarchy.** This is Unity's own rule.

## Next

* [Scene Management](../scene-module.md): change scenes for all players
* [Instance Handler](../instance-handler.md): reach the object from any script
