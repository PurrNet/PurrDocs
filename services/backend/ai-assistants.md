---
icon: robot
---

# AI assistants (MCP)

Let an AI assistant change your project's backend configuration in plain words: "hide `private.*` from players in production", "add a weekly kills leaderboard", "set the motd for all our games". It works with Claude Code, Claude Desktop, Cursor and any other client that speaks the Model Context Protocol (MCP).

It reaches what the [admin key](README.md#three-keys-three-jobs) reaches and nothing more:

| It can | It can't |
| --- | --- |
| read and change the [access policy](access-policy.md), entity types and friends settings included | read or change any player's data, files or stats |
| read and change [stat definitions](stats-and-leaderboards.md#defining-stats) | sign a player in |
| read and change [shared data](shared-data.md), which every game of your account reads | change another project's policy or stats |
| read the change history and the privacy log | |
| list the project's scopes | |

## Connect it

Nothing to install. On the dashboard: your project → **Manage** → **Connect AI**, then **Connect all projects**
(or **Only this project**). It is one connection for the whole dashboard: the same token can also reach the project's Diagnostics, Telemetry, Relay, lobbies and matchmaking if you
tick them, and always reads these docs for your game's versions ([AI assistants](../ai-assistants.md)).

1. Give the token a name ("My laptop's Claude Code"), tick what it may reach (**Backend configuration** for everything
   on this page but [cloud code deploys](#cloud-code-deploys), which has a tick of its own) and **Create token**. Copy it: it is shown only once.
2. Copy the server's URL from the page, and add it to your client. For Claude Code the page shows the command:

```bash
claude mcp add --transport http purrnet <URL from the page> --header "Authorization: Bearer <your token>"
```

For other clients, the page shows a config to paste:

```json
{
  "mcpServers": {
    "purrnet": {
      "type": "http",
      "url": "<URL from the page>",
      "headers": { "Authorization": "Bearer <your token>" }
    }
  }
}
```

- **A token reaches only what you ticked for it.** Give a teammate's assistant Diagnostics without the backend
  configuration, for example. **Access** next to a token changes what it reaches, at once.
- **A token acts as you**, the project's owner, and stops working if you no longer own the project.
- Tokens expire after **90 days**. Revoke one on the same page when you no longer need it.
- A client set up with an older address of this page (`.../backend/mcp`) keeps working.
- The client sends the token as an `Authorization: Bearer` header. Clients that can only sign in with OAuth are not supported yet.
- Changes show in the change history as yours, marked **via MCP**.

{% hint style="warning" %}
Put the token in your user settings, not in a file the project commits. A token in git is a leaked token: revoke it on the same page.
{% endhint %}

## Production is changed in two steps

**Every tool takes a scope**, and none falls back to `production` because a scope was left out. The assistant asks if you did not say.

- A change to `production` first comes back as a **preview** of what would change, path by path, and changes nothing. The assistant shows it to you and applies it only once you agree.
- The same goes in **every** scope for a change that deletes leaderboard values: resetting the stats, or removing a stat or changing its `reset` or `entity`.
- A preview is checked as the real change would be: one the service would refuse says so, with the problems, and offers nothing to confirm.

The confirm step guards against an assistant's mistake. It is not a security boundary: whoever holds the admin key or a token can make the change directly. Keep both as safe as a password.

## Cloud code deploys

Tick **Cloud code deploys** and the assistant can put [functions PurrNet hosts](cloud-code/hosted.md) live, with nobody signed in to Unity: "write a daily reward function and deploy it to staging", "why does `claimReward` fail?", "roll staging back to version 6". [Hosting](cloud-code/hosted.md#once-before-the-first-deploy) has to be on for the scope, with the Unity editor allowed to deploy; with **Backend configuration** ticked too, the assistant can turn it on.

| Tool | Does |
| --- | --- |
| `list_cloud_code_versions` | the live version and the kept ones |
| `deploy_cloud_code` | builds the C# files sent and makes them live. They replace every function of the scope |
| `rollback_cloud_code` | makes a kept version live again |
| `read_cloud_code_logs` | what your functions logged on their newest calls, player ids included |

- In `production` a deploy or rollback first comes back as a preview, and the assistant is told to ask you. In other scopes it happens at once.
- The project's owner gets a mail the first time a token deploys to a scope.
- A deploy takes about 400 KB of source. Deploy a larger folder from Unity.

{% hint style="warning" %}
Code an assistant deploys runs with the scope's [secrets](cloud-code/hosted.md#secrets) and can change your players' data. Give this tick only to an assistant you would trust with both, and untick it when you are done.
{% endhint %}

## Tools

| Tool | Does |
| --- | --- |
| `get_policy`, `set_policy`, `reset_policy`, `check_policy`, `get_policy_schema` | the access policy: read, replace, back to default, check without saving, the format |
| `get_stats`, `set_stats`, `reset_stats`, `check_stats`, `get_stats_schema` | stat definitions, likewise |
| `get_items`, `set_items`, `reset_items`, `check_items`, `get_items_schema`, `get_items_player_view` | the item catalog, likewise, and what a player is shown of it |
| `get_seasons`, `set_seasons`, `reset_seasons`, `check_seasons`, `get_seasons_schema` | seasons and battle passes, likewise |
| `list_payment_providers`, `get_payment_provider`, `set_payment_provider`, `delete_payment_provider`, `test_payment_provider`, `get_payments_schema` | payment providers (on your machine only: the dashboard's assistant never handles store credentials) |
| `get_functions`, `set_functions`, `delete_functions`, `get_functions_schema`, `delete_signing_key` | [cloud code](cloud-code/README.md): what is deployed and who may call each function. No tool makes a signing key: its secret never passes through an assistant |
| `get_deploy_trust`, `set_deploy_trust`, `delete_deploy_trust` | which GitHub repository and branch may deploy cloud code |
| `get_functions_usage` | this month's cloud code calls against the allowance |
| `get_events_schema`, `get_rules`, `check_rules`, `set_rules`, `delete_rules`, `test_rule`, `get_rule_runs` | [rules](cloud-code/rules.md): which function to call when something happens, a made-up event to try one, and its recent runs |
| `get_analytics`, `set_analytics`, `delete_analytics` | [analytics](analytics.md): which backend events go to the project's Telemetry |
| `list_telemetry_events`, `query_telemetry` | read-only questions about the project's Telemetry ("how many players were active each day this week?", "revenue by currency this month"). Only on the dashboard's connection (**Manage > Connect AI**), only on a token with **Telemetry** ticked, and only while Telemetry is on. Totals and charts only: it refuses to group or filter by a player's id |
| `list_publisher_data`, `get_publisher_data`, `set_publisher_data`, `delete_publisher_data` | shared data |
| `get_config_log`, `get_privacy_log` | the change history and the privacy log |
| `list_scopes` | `production` and every scope that has configuration |

You don't call these yourself: the assistant picks them from what you ask.
