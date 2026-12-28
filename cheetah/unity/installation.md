---
description: Install PurrNet Cheetah in a Unity project in a few steps.
---

# Installation

Cheetah for Unity is a package. You add it to your project from the Package Manager.

{% embed url="https://youtu.be/omXKnPN6Cb8" when="available" %}

## Install with a coding agent

The steps below are clicks in the Unity editor, which an agent can't do. The same install as file edits and commands is at `https://purrnet.dev/api/mcp?engine=unity`. Read that page before installing.

It needs no account. The address is also an [MCP server](../../services/ai-assistants.md), for searching the docs.

## Install Cheetah

You need Unity 2022.3 or newer. In 2022.3, the **File > Build Profiles** window these pages name is **File > Build Settings**.

1. Install [git](https://git-scm.com/downloads), if you don't have it. Unity uses it to download the package.
2. Open your project in Unity, then open **Window > Package Manager**.
3. Press **+** > **Install package from git URL...**.
4. Paste this URL and press **Install**:

```
https://github.com/PurrNet/Cheetah-Unity.git
```

5. Check that **PurrNet Cheetah** is in the Package Manager's list. Cheetah is installed.

Next, make [your first game](../getting-started/your-first-game.md).

The rest of this page is for later. Read it when you need it.

## Install from OpenUPM instead

With [OpenUPM](https://openupm.com/), you don't need git. New versions of Cheetah also show in the Package Manager window, with an **Update** button.

1. Open **Edit > Project Settings > Package Manager**.
2. Under **Scoped Registries**, press **+** and fill in:

| Field | Value |
|---|---|
| **Name** | `OpenUPM` |
| **URL** | `https://package.openupm.com` |
| **Scope(s)** | `dev.purrnet` |

3. Press **Save**.
4. Open **Window > Package Manager** and choose **My Registries**.
5. Select **PurrNet Cheetah** and press **Install**.

If you already installed Cheetah from the git URL, remove it from the Package Manager first.

## Standalone or with Lion

[PurrNet Lion](../README.md#cheetah-and-lion) is PurrNet's other Unity library, with the `NetworkManager`, RPCs and SyncVars. Cheetah works without it.

If you're not sure, or have never used Lion, choose standalone. Your simulated code is the same in both, and you can switch later. Only the way players connect is different.

{% tabs %}
{% tab title="Standalone" %}
Cheetah connects the players itself. Install only Cheetah, and put no `NetworkManager` or transport in the scene.

You can play alone, or connect players through:

* [relay rooms](../multiplayer/where-a-match-is-played/relay-rooms.md);
* [direct UDP](../multiplayer/where-a-match-is-played/your-own-network.md);
* [dedicated servers](../multiplayer/where-a-match-is-played/dedicated-servers.md).

The first game shows how others join.
{% endtab %}
{% tab title="With Lion" %}
Lion's `NetworkManager` connects the players, and Cheetah's match runs over that connection. Keep your Lion [NetworkManager](../multiplayer/where-a-match-is-played/with-networkmanager.md#a-player-hosted-game), transport and lobby. Cheetah finds the Lion package and uses the manager's connection.

* You need Lion 1.26 or newer. The Package Manager lists it as **PurrNet**.
* If you don't have Lion yet, install it through the same Package Manager menu. Cheetah never installs or updates Lion for you.
* One version that also supports [Consensus](../multiplayer/consensus.md) is `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13`.
* Use the package version of Lion. A copy under `Assets/` can cause duplicate player types.
{% endtab %}
{% endtabs %}

## The purr download

`purr` is the program that builds your game. The editor downloads it (about 70 MB) the first time it's needed. **Background Tasks** shows the progress, and Play waits until it is there.

Each version of the package has its own matching `purr`. Each `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way.

## Upgrade

When a new version is out, an orange update button appears in the main toolbar, beside Cheetah's version. Press it. The editor does the rest.

If you installed from OpenUPM, press **Update** in the Package Manager instead.

## Stay on one version

To stay on one release until you choose to upgrade, add its tag to the URL: `https://github.com/PurrNet/Cheetah-Unity.git#vX.Y.Z`. A tag looks like `v0.8.0`.

You can also write the version in `Packages/manifest.json`, for example for a batch install. Add this line inside the existing `dependencies` object, with the release you want. Keep the project's other dependencies.

```
"dev.purrnet.cheetah": "https://github.com/PurrNet/Cheetah-Unity.git#v0.56.0"
```

## If you see CS8652 the first time

The first time it opens, Cheetah writes a language version to `Assets/csc.rsp`, and beside each of your game's `.asmdef` files. Unity needs that line to compile generic attributes such as `[On<T>]`.

If your scripts already use them, the log can repeat `CS8652: The feature 'generic attributes' is currently in Preview` and show `Tundra build failed`. Unity picks up the new files and recompiles in the same run. Wait for `Tundra build success`.

* **In Unity 2022.3**, close the project and open it again if it stops on CS8652 the first time.
* **If CS8652 stays**, check the `csc.rsp` of the assembly it names. Cheetah doesn't change a language version you set yourself.
* **To avoid the messages in a fresh checkout**, commit the generated `csc.rsp` files with your scripts.
* **If a script creates your project**, it can write these files before it starts Unity ([Test your game](../testing/README.md)).

## What purr writes

The editor builds the game each time you save a script, a `.purr` file, a prefab or a scene. It writes C# for your game's components, singletons, events and commands into `Packages/dev.purrnet.cheetah.generated`.

Don't edit that folder or put your own scripts in it: `purr` writes it again as your game changes. Keep your scripts in `Assets`. Each C# file in the folder starts with this reminder:

```csharp
// Packages/dev.purrnet.cheetah.generated is purr's: purr unity writes it of the game's types, and an edit here
// doesn't last. Where it doesn't compile after dev.purrnet.cheetah or purr changed, run
// `purr unity Assets -o Library/Purr --assets Assets --dev` in the project's folder, with a purr built from the
// package's sources: it writes the folder again. Deleting the folder does too, where the project compiles without it.
```

The editor writes the folder again after an upgrade. If it can't, the Console says what to do.

## Use a purr of your own

You can use a `purr` you built yourself, or one from your own cache on a build server. Give its path in **Project Settings > PurrNet Cheetah**, or in the `PURR_COMMAND` environment variable. It must match the package's version.

To change where the editor keeps its downloads, set the `PURR_TOOLCHAINS` environment variable to a folder.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, a scene, Play, and a second player.
* [Convert scripts you already have](making-scripts-simulated.md): put an existing game in the match.
