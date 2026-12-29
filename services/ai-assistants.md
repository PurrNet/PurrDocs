---
icon: robot
---

# AI assistants (MCP)

Connect an AI assistant to PurrNet and let it do the setting up: "make a PurrNet project for my game and set up online co-op", "move my game from FishNet to PurrNet", "why are players getting kicked from the relay?", "pause the ranked queue". It also reads these docs for the versions your game uses. It works with Claude Code, Claude Desktop, Cursor and any other client that speaks the Model Context Protocol (MCP).

## Connect in one step

You need no account and no token for the docs, a setup plan and [putting a web game online](web-games.md). Run the line for your assistant in a terminal:

```bash
# Claude Code
claude mcp add --transport http purrnet https://purrnet.dev/api/mcp

# Codex
codex mcp add purrnet --url https://purrnet.dev/api/mcp
```

For Cursor and other clients, add this to the client's MCP settings:

```json
{
  "mcpServers": {
    "purrnet": { "type": "http", "url": "https://purrnet.dev/api/mcp" }
  }
}
```

Then open the assistant in your game's folder and say what you want:

> Set up PurrNet Cheetah in this project.

## More access

There are three ways to connect. Each has everything the one before it has:

| Connection | Address | Needs |
| --- | --- | --- |
| **The docs**, and planning a setup | `https://purrnet.dev/api/mcp` | nothing: no account, no token |
| **One project** | shown on the project, under **Manage → Connect AI → Only this project** | a token you make there |
| **Your whole account**: all your projects, and making new ones | `https://purrnet.dev/api/mcp` | a token you make at [purrnet.dev/dashboard/mcp](https://purrnet.dev/dashboard/mcp) |

You need a token once the assistant should make or change PurrNet projects. Connect your whole account if you're not sure: one token covers every project you own, new ones included.

## Set everything up with an assistant

1. Sign in and open [purrnet.dev/dashboard/mcp](https://purrnet.dev/dashboard/mcp) (**Connect AI** on your projects page).
2. Name the token, leave the ticks as they are and press **Create token**. Copy it: it is shown only once.
3. Add the server to your assistant. The page shows the command for Claude Code and a config for other clients:

```bash
claude mcp add --transport http purrnet https://purrnet.dev/api/mcp --header "Authorization: Bearer <your token>"
```

If you connected without a token before, remove that connection first: `claude mcp remove purrnet`.

4. Open the assistant in your game's Unity project folder and tell it what you want, in your own words:

> I want to make a small co-op game where friends join with a code. Set up everything I need with PurrNet.

It asks what it cannot decide, makes the project, adds the packages, links Unity, switches on what the game needs and checks that it arrived. To add PurrLobby it asks you to close Unity for a few minutes. PurrVoice you install yourself from the PurrNet Packages window in Unity; it tells you when.

## Make a game and share it

Any connection can do this, even the docs address with no account:

> Make a small two-player tank game, publish it and give me the link.

The assistant puts the game online and answers with a link anyone can play it from. It works with web builds from any engine. With an account token that has **Project setup** ticked, the game goes to one of your projects and stays up. Without one, the link is temporary. See [Web games](web-games.md).

## Move a game to PurrNet

Connect as above, open the assistant in your game's folder and say:

> Swap this game from FishNet to PurrNet.

From **FishNet** it installs PurrNet and the [Conversion Tool](../tools/conversion-tool/), runs the tool on your prefabs, scenes and code, fixes what the tool leaves, removes FishNet, and sets up your PurrNet project. From **Mirror**, **Netcode for GameObjects**, **Photon** or another library there is no automatic converter: the assistant rewrites the code itself, so plan more time for it and for testing.

{% hint style="warning" %}
Commit or back up your project first. The assistant is told to check this, but it is your game. Play through it when it is done: code that compiles can still behave differently.
{% endhint %}

## The docs, for your versions

The docs server searches and reads every page of these docs, kept up to date as they change.

Pages that differ between versions are read for the versions you use. With a project, these are the versions your game reported: the Unity editor sends them by itself (see below). Without one, the assistant asks for the versions or passes them itself, and otherwise reads the newest stable release. Every answer says which versions it was read for.

These tools work without an account:

| Tool | Does |
| --- | --- |
| `plan_game_setup` | the steps to set up a game, from what it should have. Also adds only the services, such as lobbies, to a game without PurrNet networking |
| `plan_cheetah_setup` | the steps to set up PurrNet Cheetah in Unity, Godot, Unreal or a web game |
| `plan_migration` | the steps to move a game from another networking library to PurrNet |
| `search_docs` | finds pages, by product if you like |
| `read_docs_page` | a page as Markdown, for the given versions or the project's |
| `list_docs_pages` | the pages of a product or section |
| `get_docs_versions` | the released versions of each product, newest first |
| `publish_html_game` | puts a small HTML and JavaScript game online and answers with its link |
| `publish_web_game` | how to build a game for the web with its engine, and the command that puts the build online |

## What a token reaches

Every token can read the docs, plan a setup and see the project: which services it uses and the PurrNet packages your game uses. What else it reaches is what you tick:

| Tick | It can |
| --- | --- |
| **Project setup** | link Unity, rename the project, make public keys, choose how players sign in, switch on the services you can switch on yourself, publish [web games](web-games.md) to the project. With an account token, also create projects. With Telemetry or Diagnostics ticked too, make Telemetry dashboards and change Diagnostics settings |
| **Diagnostics** | read incidents and stack traces, resolve or reopen them, request captures |
| **Telemetry** | answer questions with totals, counts and charts. It never shows one player's events |
| **Relay** | read rooms, players, traffic, limits and daily usage. It cannot change anything |
| **Lobbies and matchmaking** | read your lobbies (never their join codes). With matchmaking on, read queues and recent matches, and create, change, archive or restore a queue under the same rules as the dashboard |

The [Backend](backend/ai-assistants.md) has two ticks of its own, configuration and cloud code deploys, with their own page. A service's tools work only while the project has that service on. The relay, lobbies and sign-in are there from the start, and the assistant can switch the Backend on. Matchmaking, Telemetry and Diagnostics are in early access: ask on our [Discord](https://discord.gg/NP9tP9Qx9R) and say which project.

**Some things stay on the dashboard**, whatever you tick: deleting a project, revoking keys, members, billing, and anything secret. No tool shows an assistant a secret or admin key. One tick comes close: with **Cloud code deploys** it writes code that runs with your cloud code [secrets](backend/cloud-code/hosted.md#secrets), so give that one only to an assistant you would trust with them.

- **A token reaches only what you ticked for it.** **Access** next to a token changes what it reaches, at once.
- **A token acts as you.** A project's token works on that project only. An account token works on every project you own, now and later, and never on projects shared with you.
- An assistant can make at most 20 projects a day, all free ones.
- Tokens expire after **90 days**. Revoke one on the same page when you no longer need it.
- Clients that can only sign in with OAuth are not supported yet.

{% hint style="warning" %}
Put the token in your user settings, not in a file the project commits. A token in git is a leaked token: revoke it on the same page.
{% endhint %}

### Your game's versions

While you are signed in to PurrNet in the Unity editor and the project is linked (**Tools → PurrNet → PurrServices**), the editor tells the project which PurrNet packages it uses, with their versions and the Unity version. It sends them when the editor starts and whenever packages change, and only when something changed. Nothing else of your project is sent. The assistant can also report them itself (`report_project_packages`), for example from a project not linked in the editor.

| Tool | Does |
| --- | --- |
| `list_projects`, `create_project` | your projects, and a new one (account token; creating needs **Project setup**) |
| `get_project_overview` | the project's services, what this token can do with each, and its PurrNet packages with any update available |
| `report_project_packages` | saves which PurrNet packages the game uses and their versions |
| `get_unity_link`, `check_project_setup` | links the Unity project, and shows how far the setup got (**Project setup**) |
| `get_project_settings`, `rename_project`, `create_public_key`, `set_sign_in_methods`, `enable_service` | the project itself (**Project setup**) |
| `list_web_games` | the project's web games, their links, plays and stars (**Project setup**) |
| `list_game_on_games_site` | puts a web game on [purrnet.dev/games](https://purrnet.dev/games), changes its page, or takes it off again (**Project setup**) |
| `get_relay_status`, `list_relay_rooms`, `get_relay_usage` | the relay (**Relay**) |
| `get_lobby_status`, `list_lobbies` | lobbies (**Lobbies and matchmaking**) |
| `get_matchmaking`, `save_matchmaking_queue`, `archive_matchmaking_queue` | matchmaking, while it is on (**Lobbies and matchmaking**) |
| `get_game_host`, `set_game_host` | the [Game Host](backend/game-hosts.md) settings, where your own servers are switched on for the project (**Lobbies and matchmaking**). Spending limits can only be changed on the dashboard. |
| `list_telemetry_events`, `query_telemetry`, `list_telemetry_dashboards` | Telemetry (**Telemetry**) |
| `create_telemetry_dashboard`, `add_telemetry_widget` | Telemetry dashboards (**Telemetry** and **Project setup**) |
| `get_diagnostics_settings`, `set_diagnostics_settings` | what Diagnostics captures (**Diagnostics**; changing it needs **Project setup** too) |

You don't call these yourself: the assistant picks them from what you ask.
