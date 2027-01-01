---
description: Add PurrNet Lion to a Unity project from a Git URL, the Asset Store or a .unitypackage.
icon: unity
---

# Installation

Lion needs Unity 2022.3 or newer. Its package is called **PurrNet** in Unity.

{% embed url="https://youtu.be/NPwPKmw2Cd8" %}

## Install from a Git URL

This is the way we recommend, because you can update it inside Unity later. You need [Git](https://git-scm.com/) installed.

1. Open Unity's **Package Manager**.
2. Press **+** and choose **Install package from git URL** (**Add package from git URL** in Unity 2022).
3. Paste this URL:

```
https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#release
```

Unity now has a **Tools > PurrNet** menu.

{% hint style="info" %}
**Unity can't find Git?** If you just installed Git, restart Unity and Unity Hub. If that doesn't help, restart your computer.
{% endhint %}

For features that aren't in a stable release yet, use `#dev` instead of `#release`. For a game in production, [pin one version](../readme/releases-and-stability.md#pin-a-version-for-production).

## Other ways to install

* **[Unity Asset Store](https://assetstore.unity.com/packages/slug/297320):** add it to your assets, then import it from the Package Manager.
* **`.unitypackage`:** download it from [GitHub releases](https://github.com/PurrNet/PurrNet/releases) and open it with your project running.

## Next

* [Minimal setup](getting-started.md): add a Network Manager and start a host.
* [Packages](../readme/addon-library.md): add prediction, lobbies or voice chat.
