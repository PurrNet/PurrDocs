---
icon: robot
description: Connect Claude Code, Codex, Cursor or another AI assistant to PurrNet, so it reads these docs for your versions and sets up your game.
---

# AI assistants (MCP)

Connect your AI assistant to PurrNet and it reads these docs for the versions you use. With a token, it also sets up your projects. It works with Claude Code, Codex, Cursor and every other assistant that supports the Model Context Protocol (MCP).

## Connect it

You need no account for the docs, for planning a setup, or for [putting a web game online](web-games.md). Run the line of your assistant in a terminal:

```bash
# Claude Code
claude mcp add --transport http purrnet https://purrnet.dev/api/mcp

# Codex
codex mcp add purrnet --url https://purrnet.dev/api/mcp
```

For Cursor and other assistants, add this to their MCP settings:

```json
{
  "mcpServers": {
    "purrnet": {
      "type": "http",
      "url": "https://purrnet.dev/api/mcp"
    }
  }
}
```

Then open the assistant in your game's folder and tell it what you want.

## Let it work on your projects

With a token, the assistant can create a project, link it to Unity, turn services on and read your dashboard.

1. Sign in and open [purrnet.dev/dashboard/mcp](https://purrnet.dev/dashboard/mcp).
2. Name the token, pick its permissions and press **Create token**. Copy it, because you see it only once.
3. Run the command that the page shows for your assistant. For Claude Code, that is:

```bash
claude mcp remove purrnet
claude mcp add --transport http purrnet https://purrnet.dev/api/mcp --header "Authorization: Bearer <your token>"
```

This token works for every project you own. For a token that only reaches one project, open that project, go to **Connect AI** and press **Only this project**.

{% hint style="warning" %}
Keep the token in your own settings, never in a file of the project. If it ends up in version control, press **Revoke** next to it on the same page.
{% endhint %}

## What to ask

| You want | Ask |
| --- | --- |
| A multiplayer game in Unity, Godot, Unreal or the web | "Set up PurrNet Cheetah in this project." |
| Friends who join with a code | "I'm making a small co-op game where friends join with a code. Set up everything I need with PurrNet." |
| A game to share | "Make a two-player tank game, publish it and give me the link." |
| Saves, leaderboards or items | "Add a weekly leaderboard for kills." See [the backend](backend/ai-assistants.md). |
| Answers about your game | "Why do players lose their connection?" |

The assistant asks you when it can't decide something.

## Move a game to PurrNet

Open the assistant in your game's folder and say, for example:

> Move this game from FishNet to PurrNet.

* **From FishNet,** it installs the [Conversion Tool](../tools/conversion-tool/README.md), runs it on your prefabs, scenes and code, and fixes what is left.
* **From Mirror, Netcode for GameObjects, Photon and others,** it rewrites the code itself. Plan more time for that and for testing.

Commit your project before you start, and play through the game afterwards.

## The docs for your versions

Some pages differ between versions of PurrNet. The assistant gets them for the versions in your game.

It knows them from Unity: while you are signed in under **Tools → PurrNet → PurrServices**, the editor tells your project which PurrNet packages and which Unity version you use. It sends nothing else. Without a linked project, the assistant asks you, or reads the docs of the newest stable release.

## Good to know

* **A token does only what its permissions allow.** [Permissions and tools](ai-assistants/tools.md) lists them. **Edit access** changes them later.
* **A token expires after 90 days.** It acts as you, but never on projects that others shared with you.
* **Some things stay with you:** deleting a project, revoking keys, team members, billing and secret keys.
* **Assistants that only support OAuth** can't use a token yet.

## Next

* [Permissions and tools](ai-assistants/tools.md): what each permission allows.
* [AI assistants for the backend](backend/ai-assistants.md): leaderboards, items, access rules and cloud code.
* [Web games](web-games.md): share a game with a link.
