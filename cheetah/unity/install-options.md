---
description: Upgrade Cheetah for Unity, stay on one version, or install it from OpenUPM, with Lion or with a coding agent.
---

# Upgrade, and other ways to install

You don't need this page to start. [Installation](installation.md) is the usual way.

## Upgrade

When a new version is out, an orange update button appears in Unity's main toolbar. Press it. Unity does the rest.

If you installed from OpenUPM, press **Update** in the Package Manager instead.

## Stay on one version

Add the version to the address you paste:

```
https://github.com/PurrNet/Cheetah-Unity.git#v0.58.0
```

You can also write it in `Packages/manifest.json`, inside `dependencies`:

```
"dev.purrnet.cheetah": "https://github.com/PurrNet/Cheetah-Unity.git#v0.58.0"
```

## Install from OpenUPM

With [OpenUPM](https://openupm.com/), you don't need git. If you installed Cheetah from the git address before, remove it first.

1. Open **Edit > Project Settings > Package Manager**.
2. Under **Scoped Registries**, press **+**, fill this in and press **Save**:

| Field | Value |
|---|---|
| **Name** | `OpenUPM` |
| **URL** | `https://package.openupm.com` |
| **Scope(s)** | `dev.purrnet` |

3. Open **Window > Package Manager** and choose **My Registries**.
4. Select **PurrNet Cheetah** and press **Install**.

## Use it with Lion

[PurrNet Lion](../README.md#cheetah-and-lion) is PurrNet's other Unity library, with the `NetworkManager`, RPCs and SyncVars. Cheetah works without it. If you've never used Lion, you don't need it.

If your project has Lion, install Cheetah the usual way. Cheetah finds Lion and uses its connection. Then see [With Lion's NetworkManager](with-networkmanager.md).

* You need Lion 1.26 or newer. The Package Manager lists it as **PurrNet**.
* [Consensus](../multiplayer/consensus.md) needs a newer one: `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13`.
* Use the package, not a copy of Lion under `Assets`.

## With a coding agent

Give your agent `https://purrnet.dev/api/mcp?engine=unity` and ask it to install Cheetah. That page has the same steps as commands and file edits. It needs no account.

The address is also an [MCP server](../../services/ai-assistants.md), so the agent can search these docs.

## If Unity shows CS8652

This can happen once, when you open a project whose scripts already use Cheetah. Cheetah sets up `Assets/csc.rsp`, and Unity compiles again by itself. Wait for `Tundra build success`.

* **In Unity 2022.3**, close the project and open it again if it stops there.
* **If the error stays**, check the `csc.rsp` of the assembly it names. Cheetah doesn't change a language version you set yourself.
* **To avoid it on other machines**, commit the `csc.rsp` files with your scripts.

## The folder Cheetah writes

Each time you save a script, a prefab or a scene, the editor builds your match and writes code into `Packages/dev.purrnet.cheetah.generated`.

Don't edit that folder: your changes would be lost. Keep your scripts in `Assets`.

## Use your own purr

Each version of the package downloads the `purr` that matches it, and keeps it under your local application data (`PurrNet/Cheetah/purr/`). To use another one, set one of these:

| What | In the editor | On a build server |
|---|---|---|
| `purr` | **Project Settings > PurrNet Cheetah** | `PURR_COMMAND` |
| The folder for downloads | | `PURR_TOOLCHAINS` |

It must match the package's version.
