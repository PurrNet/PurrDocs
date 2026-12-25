---
description: Install PurrNet Cheetah in a Unity project, standalone or with PurrNet Lion.
---

# Installation

{% hint style="info" %}
**Early access:** while Cheetah is in early access, its GitHub repositories are private, so the git and GitHub download links on this page won't work for you yet. Sign in and download it from [purrnet.dev/early-access](https://purrnet.dev/early-access) instead: it has every version, with the same install steps.
{% endhint %}

Cheetah for Unity is a package you add from git through the Package Manager. It works on its own, or together with PurrNet Lion, PurrNet's Unity networking library.

{% embed url="https://youtu.be/omXKnPN6Cb8" when="available" %}

## What you need

* Unity 6000.0 or newer.
* [git](https://git-scm.com/downloads), which Unity uses to install packages from a git URL.

## Add the package

1. Open **Window > Package Manager**.
2. Press **+** > **Install package from git URL...**.
3. Paste this URL and press **Install**:

```
https://github.com/PurrNet/Cheetah-Unity.git
```

**PurrNet Cheetah** now shows in the Package Manager's list.

## Standalone or with Lion

The two setups differ in who connects the players. Your simulated code is the same in both, and you can switch later.

* **Standalone**: Cheetah on its own. It connects the players itself.
* **With Lion**: you also use [PurrNet Lion](../README.md#cheetah-and-lion), the library with the `NetworkManager`, RPCs and SyncVars. Its manager connects the players, and Cheetah's match runs over that connection.

If you're not sure, or have never used Lion, choose standalone.

{% tabs %}
{% tab title="Standalone" %}
Install just Cheetah, and put no `NetworkManager` or transport in the scene. That covers solo play, [relay rooms](../multiplayer/where-a-match-is-played/relay-rooms.md), [direct UDP](../multiplayer/where-a-match-is-played/your-own-network.md) or [dedicated servers](../multiplayer/where-a-match-is-played/dedicated-servers.md).

The first game shows how others join.
{% endtab %}
{% tab title="With Lion" %}
Keep your Lion [NetworkManager](../multiplayer/where-a-match-is-played/with-networkmanager.md#a-player-hosted-game), transport and lobby. Cheetah detects the Lion package (called **PurrNet** in the Package Manager, 1.26 or newer) and uses the manager's connection.

* If you don't have Lion yet, install it through the same Package Manager menu.
* One version that also supports [Consensus](../multiplayer/consensus.md) is `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13`.
* Use the package version of Lion. A copy under `Assets/` can cause duplicate player types.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Cheetah never installs or updates Lion for you.
{% endhint %}

## Pinning a version

To stay on one release until you choose to upgrade, add its tag to the URL: `https://github.com/PurrNet/Cheetah-Unity.git#vX.Y.Z` (a release's tag, such as `v0.8.0`).

For a batch install, add this entry inside the existing `dependencies` object in `Packages/manifest.json`. Keep the project's other dependencies, and replace the example tag with the release you want.

```
"dev.purrnet.cheetah": "https://github.com/PurrNet/Cheetah-Unity.git#v0.17.0"
```

## The purr download

`purr` is the program that builds your game. Each version of the package fits one version of `purr`, so the package downloads its own: the editor fetches the matching `purr` (about 70 MB) the first time it's needed, and shows progress in **Background Tasks**. Play waits until it is there.

Each version is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`), so projects on different versions don't get in each other's way.

## On first open

The first time it opens, Cheetah writes `-langversion:preview` to `Assets/csc.rsp`, and beside each of your game's `.asmdef` files, so Unity can compile generic attributes like `[On<T>]`.

If your scripts already use them, the log can repeat `CS8652: The feature 'generic attributes' is currently in Preview` and show `Tundra build failed`. Unity picks up the new files and recompiles in the same run. Wait for `Tundra build success`.

If CS8652 persists, check the affected assembly's `csc.rsp`. Cheetah preserves an explicit language version.

To avoid those messages in a fresh checkout, commit the generated `csc.rsp` files with your scripts. For a new project created by a script, you can write them before launching Unity ([Testing your game](../testing/README.md)).

## Using a purr of your own

A `purr` you built yourself, or a cache of your own on a build server, is named in **Project Settings > PurrNet Cheetah**, or with the `PURR_COMMAND` environment variable. It must match the package's version.

`PURR_TOOLCHAINS` names the folder the editor keeps its downloads in.

## What purr writes

The editor builds the game each time a script, a `.purr` file, a prefab or a scene is saved. It writes the C# of your game's types (its components, singletons, events and commands) into `Packages/dev.purrnet.cheetah.generated`.

That folder belongs to `purr`: it changes with your game, and an edit there doesn't last. Each C# file in it starts by saying so:

```csharp
// Packages/dev.purrnet.cheetah.generated is purr's: purr unity writes it of the game's types, and an edit here
// doesn't last. Where it doesn't compile after dev.purrnet.cheetah or purr changed, run
// `purr unity Assets -o Library/Purr --assets Assets --once --dev` in the project's folder, with a purr built from the
// package's sources: it writes the folder again. Deleting the folder does too, where the project compiles without it.
```

Put your own scripts in `Assets`, never in that folder. If the folder stops compiling after an upgrade, see [When the generated folder doesn't compile](../getting-started/upgrading.md#when-the-generated-folder-doesnt-compile).

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, a scene, Play, and a second player.
* [Upgrading](../getting-started/upgrading.md): moving to a new version, or from PurrNet Simulation.
