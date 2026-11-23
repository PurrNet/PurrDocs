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

There are two ways to connect it. Both give the assistant the same tools.

## From the dashboard (hosted)

Nothing to install. On the dashboard: your project → **Backend** → **Connect AI**.

1. Under **Tokens**, give the token a name ("My laptop's Claude Code") and **Create token**. Copy it: it is shown only once.
2. Copy the server's URL from the page, and add it to your client. For Claude Code the page shows the command:

```bash
claude mcp add --transport http purrnet-backend <URL from the page> --header "Authorization: Bearer <your token>"
```

For other clients, the page shows a config to paste:

```json
{
  "mcpServers": {
    "purrnet-backend": {
      "type": "http",
      "url": "<URL from the page>",
      "headers": { "Authorization": "Bearer <your token>" }
    }
  }
}
```

- **A token acts as you**, the project's owner, and stops working if you no longer own the project.
- Tokens expire after **90 days**. Revoke one on the same page when you no longer need it.
- The client sends the token as an `Authorization: Bearer` header. Clients that can only sign in with OAuth are not supported yet.
- Changes show in the change history as yours, marked **via MCP**.

## On your machine, with the admin key

Runs locally (Node 20 or newer, no dependencies) and holds your project's **admin key**.

1. On the project's **API keys** page, create an **admin** key.
2. Add the server to your client:

```json
{
  "mcpServers": {
    "purrnet-backend": {
      "command": "npx",
      "args": ["-y", "@purrnet/backend-mcp"],
      "env": { "PURR_ADMIN_KEY": "ak_..." }
    }
  }
}
```

Claude Code: `claude mcp add purrnet-backend --env PURR_ADMIN_KEY=ak_... -- npx -y @purrnet/backend-mcp`

| Env | |
| --- | --- |
| `PURR_ADMIN_KEY` | required, the admin key. A secret (`sk_`) or public (`pk_`) key is refused at the start |
| `PURR_BACKEND_URL` | the backend's address; PurrNet's own by default. Plain `http` only for `127.0.0.1` or `localhost` |

- Changes show in the change history as the admin key's.
- It never repeats the key in a message or an error.

{% hint style="warning" %}
Put the config in your user settings, not in a file the project commits. An admin key in git is a leaked key: revoke it on the dashboard.
{% endhint %}

## Production is changed in two steps

**Every tool takes a scope**, and none falls back to `production` because a scope was left out. The assistant asks if you did not say.

- A change to `production` first comes back as a **preview** of what would change, path by path, and changes nothing. The assistant shows it to you and applies it only once you agree.
- The same goes in **every** scope for a change that deletes leaderboard values: resetting the stats, or removing a stat or changing its `reset` or `entity`.
- A preview is checked as the real change would be: one the service would refuse says so, with the problems, and offers nothing to confirm.

The confirm step guards against an assistant's mistake. It is not a security boundary: whoever holds the admin key or a token can make the change directly. Keep both as safe as a password.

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
| `list_telemetry_events`, `query_telemetry` | read-only questions about the project's Telemetry ("how many players were active each day this week?", "revenue by currency this month"). Only on the dashboard's connection (**Backend > Connect AI**), only on a token made with **Also answer questions about Telemetry** ticked, and only while Telemetry is on. Totals and charts only: it refuses to group or filter by a player's id |
| `list_publisher_data`, `get_publisher_data`, `set_publisher_data`, `delete_publisher_data` | shared data |
| `get_config_log`, `get_privacy_log` | the change history and the privacy log |
| `list_scopes` | `production` and every scope that has configuration |

You don't call these yourself: the assistant picks them from what you ask.
