---
description: Every tool an AI assistant has for the backend, by subject.
---

# Tools for the backend

These are the tools that an [AI assistant](../ai-assistants.md) gets with **Backend configuration**. You don't call them yourself. The assistant picks them from what you ask.

| Subject | Tools |
| --- | --- |
| [Access policy](../access-policy.md), entities and friends | `get_policy`, `set_policy`, `reset_policy`, `check_policy`, `get_policy_schema` |
| [Stats](../stats-and-leaderboards.md) | `get_stats`, `set_stats`, `reset_stats`, `check_stats`, `get_stats_schema` |
| [Items](../inventory.md) | `get_items`, `set_items`, `reset_items`, `check_items`, `get_items_schema`, `get_items_player_view` |
| Seasons and battle passes | `get_seasons`, `set_seasons`, `reset_seasons`, `check_seasons`, `get_seasons_schema` |
| [Shared data](../shared-data.md) | `list_publisher_data`, `get_publisher_data`, `set_publisher_data`, `delete_publisher_data` |
| [Project data](../project-data.md) | `list_project_data`, `get_project_data`, `set_project_data`, `delete_project_data` |
| [Cloud code](../cloud-code/README.md) settings | `get_functions`, `set_functions`, `delete_functions`, `get_functions_schema`, `get_functions_usage`, `delete_signing_key` |
| Hosted cloud code | `get_hosting`, `set_hosting`, `delete_hosting`, `get_allowed_hosts`, `set_allowed_hosts`, `list_function_secrets`, `delete_function_secret`, `set_rollback_floor` |
| Deploys from GitHub | `get_deploy_trust`, `set_deploy_trust`, `delete_deploy_trust` |
| [Schedules](../cloud-code/schedules.md) | `get_schedules`, `set_schedules`, `delete_schedules`, `get_schedule_runs` |
| [Rules](../cloud-code/rules.md) | `get_rules`, `set_rules`, `check_rules`, `delete_rules`, `test_rule`, `get_rule_runs`, `get_events_schema` |
| [Event forwarding](../analytics.md) | `get_analytics`, `set_analytics`, `delete_analytics` |
| History | `get_config_log`, `get_privacy_log` |
| Scopes | `list_scopes` |

With **Cloud code deploys**, it also gets:

| Tool | What it does |
| --- | --- |
| `list_cloud_code_versions` | The live version and the ones that are kept |
| `deploy_cloud_code` | Builds C# code and puts it live |
| `rollback_cloud_code` | Puts an earlier version live again |
| `read_cloud_code_logs` | What your functions logged last |

On a [backend you run yourself](../self-hosting.md), `npm run mcp` starts the same tools for that backend. There, the assistant can also set up payments, with `list_payment_providers`, `get_payment_provider`, `set_payment_provider`, `test_payment_provider`, `delete_payment_provider` and `get_payments_schema`.

## Next

* [AI assistants for the backend](../ai-assistants.md): connect one, and what to ask it.
* [Permissions and tools](../../ai-assistants/tools.md): everything outside the backend.
