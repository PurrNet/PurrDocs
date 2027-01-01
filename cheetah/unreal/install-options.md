---
description: Upgrade Cheetah for Unreal, stay on one version, or install it with git or a coding agent.
---

# Upgrade, and other ways to install

You don't need this page to start. [Installation](installation.md) is the usual way.

## Upgrade

1. Close the editor.
2. Delete `Plugins/Purr`.
3. Extract the [new zip](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip) into `Plugins`, and open the project.

Don't extract the new plugin over the old one: old files would stay behind.

If you installed it from **Tools > PurrNet > PurrNet Packages**, press **Update** there instead.

## Install with git

Run this in your project's folder. Then go on from [step 2](installation.md#2-if-you-write-c-add-one-line).

```sh
git clone --depth 1 https://github.com/PurrNet/Cheetah-Unreal.git Plugins/Purr
```

## Stay on one version

Do the same with the version you want:

```sh
git clone --depth 1 --branch v0.58.0 https://github.com/PurrNet/Cheetah-Unreal.git Plugins/Purr
```

## With a coding agent

Give your agent `https://purrnet.dev/api/mcp?engine=unreal` and ask it to install Cheetah. That page has the same steps as commands and file edits. It needs no account.

The address is also an [MCP server](../../services/ai-assistants.md), so the agent can search these docs.

## If your Build.cs has a list

Some projects list their modules with `AddRange`. Add `"Purr"` to that list instead:

```csharp
PublicDependencyModuleNames.AddRange(new[] { "Core", "CoreUObject", "Engine", "InputCore", "Purr" });
```

## Use your own purr

The plugin downloads the `purr` that matches its version. To use another one, set **Editor Preferences > Plugins > PurrNet Cheetah > Purr Path**, or the `PURR` environment variable on a build machine.

It must be the same version as the plugin. If it isn't, Play doesn't run it, and the Output Log says which version you need.
