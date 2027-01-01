---
description: In PurrNet Lion each network component has its own observers. What happens when a player sees only some components of an object.
---

# Observers of one component

Visibility belongs to each network component, not to the whole GameObject. Every `NetworkBehaviour`, `NetworkTransform` and other network component has its own observers, whitelist and blacklist.

You won't notice most of the time, because the components of one object usually follow the same rules. This page is for when they don't, for example after you blacklist a player on only one of them.

## Components on the same object

* **The object stays while the player sees one of its components.** It is destroyed for them once they see none.
* **A hidden component stops updating.** It still exists for that player, but its `ObserversRpc` calls and synced values no longer reach them.
* **It catches up when it's visible again.** The player receives its current state. The object doesn't respawn for this.
* **`observers`, `IsObserver`, `whitelist` and `blacklist` describe one component**, the one you read them from.
* **`OnObserverAdded` and `OnObserverRemoved`** run on every network component when the object appears or disappears for a player, and on one component when only that one changes.

## Children

* **A hidden parent hides everything below it**, whatever the children's lists and rules say. A parent is hidden when the player sees none of its components.
* **A visible parent doesn't make its children visible.** Each child is checked too.
* **Moving an object under a hidden parent hides it**, and moving it out shows it again.

{% hint style="info" %}
To show or hide a whole object, change every network component on it and on its children. [Whitelist and blacklist](whitelist-and-blacklist.md) has an example.
{% endhint %}
