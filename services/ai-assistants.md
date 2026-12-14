---
icon: robot
---

# AI assistants (MCP)

Connect an AI assistant to PurrNet: it reads these docs for the versions your game uses, and, for a project you own, its services: "why are players getting kicked from the relay?", "what changed in PurrDiction 1.5?", "pause the ranked queue". It works with Claude Code, Claude Desktop, Cursor and any other client that speaks the Model Context Protocol (MCP).

There are two servers:

| Server | Address | Needs |
| --- | --- | --- |
| **PurrNet docs** | `https://purrnet.dev/api/mcp` | nothing: no account, no token |
| **Your project** | shown on the dashboard, under **Manage → Connect AI** | a token you make there |

The project's server has the docs tools too, so one connection is enough once you have a project.

## The docs, for your versions

The docs server searches and reads every page of these docs, kept up to date as they change.

Pages that differ between versions are read for the versions you use. With the project's server, these are the versions your game reported: the Unity editor sends them by itself (see below). Without a project, the assistant asks for the versions or passes them itself, and otherwise reads the newest stable release. Every answer says which versions it was read for.

Add it to Claude Code:

```bash
claude mcp add --transport http purrnet-docs https://purrnet.dev/api/mcp
```

For other clients:

```json
{
  "mcpServers": {
    "purrnet-docs": { "type": "http", "url": "https://purrnet.dev/api/mcp" }
  }
}
```

| Tool | Does |
| --- | --- |
| `search_docs` | finds pages, by product if you like |
| `read_docs_page` | a page as Markdown, for the given versions or the project's |
| `list_docs_pages` | the pages of a product or section |
| `get_docs_versions` | the released versions of each product, newest first |

## Your project

On the dashboard: your project → **Manage** → **Connect AI**.

1. Give the token a name ("My laptop's Claude Code"), tick what it may reach and **Create token**. Copy it: it is shown only once.
2. Copy the server's URL from the page and add it to your client. For Claude Code the page shows the command:

```bash
claude mcp add --transport http purrnet <URL from the page> --header "Authorization: Bearer <your token>"
```

For other clients the page shows a config to paste, like the one above with an `Authorization: Bearer <your token>` header.

Every token can read the docs and knows the project: which services it uses, what the token may do with each, and the PurrNet packages your game uses. What else it reaches is what you tick:

| Tick | It can |
| --- | --- |
| **Diagnostics** | read incidents and stack traces, resolve or reopen them, request captures |
| **Telemetry** | answer questions with totals, counts and charts. It never shows one player's events |
| **Relay** | read rooms, players, traffic, limits and daily usage. It cannot change anything |
| **Lobbies and matchmaking** | read your lobbies (never their join codes). With matchmaking on, read queues and recent matches, and create, change, archive or restore a queue under the same rules as the dashboard |

A tick shows only for a service the project has switched on, and a token loses a service's tools when you switch that service off. The [Backend](backend/ai-assistants.md) has a tick of its own, with its own page.

- **A token reaches only what you ticked for it.** **Access** next to a token changes what it reaches, at once.
- **A token acts as you**, the project's owner, and stops working if you no longer own the project. It never reaches your other projects.
- Tokens expire after **90 days**. Revoke one on the same page when you no longer need it.
- Clients that can only sign in with OAuth are not supported yet.

{% hint style="warning" %}
Put the token in your user settings, not in a file the project commits. A token in git is a leaked token: revoke it on the same page.
{% endhint %}

### Your game's versions

While you are signed in to PurrNet in the Unity editor and the project is linked (**Tools → PurrNet → PurrServices**), the editor tells the project which PurrNet packages it uses, with their versions and the Unity version. It sends them when the editor starts and whenever packages change, and only when something changed. Nothing else of your project is sent. The assistant can also report them itself (`report_project_packages`), for example from a project not linked in the editor.

| Tool | Does |
| --- | --- |
| `get_project_overview` | the project's services, what this token can do with each, and its PurrNet packages with any update available |
| `report_project_packages` | saves which PurrNet packages the game uses and their versions |
| `get_relay_status`, `list_relay_rooms`, `get_relay_usage` | the relay (**Relay**) |
| `get_lobby_status`, `list_lobbies` | lobbies (**Lobbies and matchmaking**) |
| `get_matchmaking`, `save_matchmaking_queue`, `archive_matchmaking_queue` | matchmaking, while it is on (**Lobbies and matchmaking**) |
| `list_telemetry_events`, `query_telemetry` | Telemetry (**Telemetry**) |

You don't call these yourself: the assistant picks them from what you ask.
