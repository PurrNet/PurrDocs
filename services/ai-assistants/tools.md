---
description: The permissions of an AI assistant's token, and the PurrNet tools that each of them unlocks.
---

# Permissions and tools

This page lists what an [AI assistant](../ai-assistants.md) can do with each permission. You don't call the tools yourself. The assistant picks them from what you ask.

## Permissions

| Permission | The assistant can |
| --- | --- |
| **Docs only** | Read the docs and plan a setup. It can't see your projects. |
| **Project setup** | Create projects, link Unity, rename a project, create public keys, choose how players sign in, turn services on, publish [web games](../web-games.md) |
| **Diagnostics** | Read incidents and stack traces, resolve or reopen them, ask for captures |
| **Telemetry** | Read totals and charts, never the events of one player |
| **Relay** | Read rooms, players, traffic and usage |
| **Lobbies and matchmaking** | Read lobbies without their join codes, read matches, and change queues |
| **Backend configuration** | Change [the backend's configuration](../backend/ai-assistants.md) |
| **Cloud code deploys** | Put [cloud code](../backend/ai-assistants.md#cloud-code-deploys) live |

With **Project setup** together with **Telemetry** or **Diagnostics**, it can also make Telemetry dashboards and change what Diagnostics captures.

A tool works only while the project uses that service. Matchmaking, Telemetry and Diagnostics have to be turned on by PurrNet. [Ask on Discord](https://discord.gg/NP9tP9Qx9R) and say which project.

## Without a token

| Tool | What it does |
| --- | --- |
| `search_docs`, `list_docs_pages`, `read_docs_page` | Find and read pages, for the versions you use |
| `get_docs_versions` | The released versions of each product |
| `plan_cheetah_setup` | The steps to set up Cheetah in Unity, Godot, Unreal or a web game |
| `plan_game_setup` | The steps to set up a game with Lion, or only the services |
| `plan_migration` | The steps to move from another networking library |
| `publish_html_game` | Puts a small HTML and JavaScript game online |
| `publish_web_game` | How to build a game for the web and put the build online |

## With a token

| Tool | What it does | Permission |
| --- | --- | --- |
| `list_projects` | Your projects | Any |
| `get_project_overview`, `report_project_packages` | The project's services and PurrNet packages | Any |
| `create_project` | A new project, at most 20 a day | Project setup |
| `get_unity_link`, `check_project_setup` | Links Unity and checks the setup | Project setup |
| `get_project_settings`, `rename_project`, `create_public_key`, `set_sign_in_methods`, `enable_service` | The project itself | Project setup |
| `list_web_games`, `list_game_on_games_site` | Web games, and their page on the games site | Project setup |
| `get_relay_status`, `list_relay_rooms`, `get_relay_usage` | The relay | Relay |
| `get_lobby_status`, `list_lobbies` | Lobbies | Lobbies and matchmaking |
| `get_matchmaking`, `save_matchmaking_queue`, `archive_matchmaking_queue` | Matchmaking queues | Lobbies and matchmaking |
| `get_game_host`, `set_game_host` | [Game hosts](../backend/game-hosts.md), but not their spending limits | Lobbies and matchmaking |
| `list_telemetry_events`, `query_telemetry`, `list_telemetry_dashboards` | Telemetry | Telemetry |
| `create_telemetry_dashboard`, `add_telemetry_widget` | Telemetry dashboards | Telemetry and Project setup |
| `list_incidents`, `get_incident`, `get_incident_stats`, `read_incident_detail`, `read_peer_report`, `list_drops`, `list_versions` | Crashes, errors and lost connections | Diagnostics |
| `resolve_incident`, `reopen_incident`, `request_capture`, `list_capture_requests` | Close an incident, or ask for more details about it | Diagnostics |
| `get_diagnostics_settings`, `set_diagnostics_settings` | What Diagnostics captures | Diagnostics, and Project setup to change it |

The backend's tools have [their own list](../backend/ai-assistants/tools.md).

## Next

* [AI assistants](../ai-assistants.md): connect one.
* [AI assistants for the backend](../backend/ai-assistants.md): what to ask it about leaderboards, items and access rules.
