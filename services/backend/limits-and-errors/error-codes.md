---
description: Every error code of PurrBackend and sign-in, by subject, with what it means and what to do.
---

# Error codes

Search this page for the code you got. In Unity it is `errorCode`, and over HTTP it is `code`. The text next to it can change between versions, but a code never does.

`result.errorDetail` often says more: the field that is wrong, the limit you reached, or when to try again.

## No answer from the server

| Code | What it means | What to do |
| --- | --- | --- |
| `unreachable` | The player is offline, or the server can't be reached | Nothing was sent. Try again later |
| `request_timeout` | No answer in time. The request may have worked | Read the value again before you write again |
| `not_configured` | The project isn't linked | [Link it](../../install-purrservices.md#link-your-project) |
| `insecure_transport` | The address is plain HTTP on another computer | Use HTTPS |
| `invalid_response` | The answer couldn't be read | Update PurrServices, or check for a proxy |

## Your request

| Code | What it means | What to do |
| --- | --- | --- |
| `invalid_json`, `invalid_body`, `json_too_deep` | The body isn't a JSON object, or has more than 100 levels | Fix the request |
| `unknown_field`, `unknown_parameter`, `duplicate_parameter` | A field or parameter the call doesn't know, or one sent twice | Check the spelling. `allowed` lists the right ones |
| `invalid_key`, `invalid_file_name` | The name isn't allowed | Use 1 to 64 letters, digits, `.` `_` `-` |
| `invalid_if_version`, `invalid_visibility`, `invalid_operation` | A value the call doesn't take | See [player data](../player-data/details.md) |
| `duplicate_key`, `too_many_operations` | The same key twice, or more than 25 changes | Split it into several calls |
| `invalid_scope`, `invalid_player_id`, `invalid_url`, `invalid_limit`, `invalid_cursor`, `invalid_display_name`, `invalid_parameter`, `invalid_confirm` | That value is wrong | Fix it |
| `body_too_large`, `value_too_large` | Over the [size limit](../limits-and-errors.md#player-data-and-files) | Make it smaller, or split it |
| `invalid_policy` | The access policy has a mistake | `problems` says where |
| `no_such_route`, `method_not_allowed`, `not_implemented` | The server doesn't have this call | Check the address and the method |
| `request_body_timeout` | The body took too long to arrive | Send it again |
| `conflict` | Something else changed at the same time | Read again, then retry |

## Keys and sessions

| Code | What it means | What to do |
| --- | --- | --- |
| `missing_api_key`, `invalid_api_key` | No key, or an unknown one | Check the link in **Tools → PurrNet → PurrServices** |
| `session_required`, `session_invalid`, `missing_player_session`, `invalid_player_session` | The player isn't signed in, or the session ended | Sign the player in again |
| `public_key_required` | A secret or admin key was used where a game's key belongs | If that key is in your game, revoke it now |
| `secret_key_required` | This call is for game servers | Use the secret key, on your server |
| `admin_key_required` | This call changes the configuration | Use the admin key, in your own tools |
| `support_grant_required`, `erasure_grant_required`, `grant_other_player`, `erasure_grant_used` | Only the dashboard can do this | Open the player again on the dashboard |
| `backend_not_enabled`, `forbidden` | The backend isn't on for this project | Press **Enable backend** under **Services** |
| `project_deleted` | The project was deleted | |
| `backend_service_lapsed` | The project can only read now | [Ask on Discord](https://discord.gg/NP9tP9Qx9R) |
| `player_banned` | Your server banned the player | Show them `expiresAt`. See [bans](../game-servers/bans.md) |

## Too many requests

| Code | What it means | What to do |
| --- | --- | --- |
| `rate_limited` | Over [a limit](../limits-and-errors.md#requests-per-minute) | Wait `retryAfterSeconds`, and combine changes |
| `too_many_concurrent_requests` | Too many calls for this player at the same time | Send fewer together |
| `too_many_file_transfers`, `too_many_large_answers` | Too many files or large answers for this player at the same time | Load them one after another |
| `project_requests_busy`, `project_file_transfers_busy`, `project_large_answers_busy` | The same for your whole project | Try again after `retryAfterSeconds` |
| `file_download_budget_exceeded` | The project's file downloads for this month are used up | [Ask on Discord](https://discord.gg/NP9tP9Qx9R) |

## A problem on our side

Nothing is wrong with your request. Send it again after a moment, or after `retryAfterSeconds`.

| Code | What it means |
| --- | --- |
| `internal_error`, `unavailable`, `identity_unavailable`, `publisher_unknown` | A part of the service doesn't answer |
| `database_busy`, `file_transfers_busy`, `large_answers_busy` | The service is busy. Nothing was changed |
| `file_changing` | The file is being replaced right now |
| `export_busy` | Another export is running |
| `not_recorded` | The history couldn't be written. A configuration change still worked. Send anything else again |

## Player data and files

| Code | What it means | What to do |
| --- | --- | --- |
| `not_found` | Not saved yet, or hidden from this caller | Use your default value |
| `server_only` | Only your server can change this | Write it from your [game server](../game-servers.md), or change the [access policy](../access-policy.md) |
| `version_conflict` | It changed since you read it | Read it again and retry |
| `key_limit`, `file_limit`, `byte_limit` | The player has too many values, files or bytes | Delete what you don't need |
| `project_data_full`, `project_storage_full` | The whole project is full | Delete old data, or [ask on Discord](https://discord.gg/NP9tP9Qx9R) |
| `project_scope_limit` | The project stores data in too many scopes | Empty one you don't use |

## Stats and leaderboards

| Code | What it means | What to do |
| --- | --- | --- |
| `unknown_stat` | No stat has this name in this scope | [Add it](../stats-and-leaderboards.md#defining-stats) |
| `server_only` | Only your server can write this stat | Set its **Writes** to `player`, or write it from your server |
| `invalid_stats` | The definitions have a mistake | `problems` says where |
| `invalid_stat_name`, `invalid_stat_value` | The name isn't allowed, or the value isn't a whole number | Fix it |
| `invalid_update`, `duplicate_stat`, `too_many_updates` | A wrong update, the same stat twice, or more than 25 | Send each stat once |
| `stat_out_of_range`, `stat_out_of_bounds` | The new value is over the largest number, or over the stat's own `min` or `max` | |
| `stat_change_too_large` | The change is larger than the stat allows in one write | |
| `stat_only_grows` | A battle pass uses this stat, so it can't go down | |
| `stat_limit` | The scope has 50 stats | Remove one |
| `stat_wrong_entity`, `entity_leaderboard` | The stat belongs to an entity, or to the player instead | Write and read it there |
| `invalid_offset`, `invalid_radius`, `invalid_period` | The page is out of range, or the stat never starts over | |
| `definitions_changed` | Someone changed the stats at the same time | Send it again |

## Entities and names

| Code | What it means | What to do |
| --- | --- | --- |
| `unknown_entity_type` | This type isn't declared, or is closed to players | Check it under **Players → Friends & characters** |
| `invalid_entity_id`, `invalid_id`, `invalid_entity_name` | The id or the name isn't allowed | |
| `entity_limit`, `entity_total_limit` | The player has the most of this type, or of all types | Delete one first |
| `entity_retained` | It holds something that you keep | Delete it from your server |
| `entities_unavailable` | This server has no entities | |
| `name_taken` | Someone has this name | Ask for another one |
| `name_in_use` | Your server tried to free a name that someone uses | Rename that player or entity |
| `rename_cooldown` | It is too early to rename again | Wait until `until` |
| `rename_item_required` | The player doesn't have the item that a rename costs | Give or sell it |
| `rename_cost_unavailable` | That item isn't in the catalog any more | Fix the entity type |
| `invalid_charge` | `charge` has to be `true` or `false` | |
| `find_by_name_off` | Searching by name is off | Use a [friend code](../friends.md) |

## Friends

| Code | What it means | What to do |
| --- | --- | --- |
| `invalid_friend_code` | Not a friend code | Check what the player typed |
| `cannot_friend_self` | Your own code | |
| `friend_limit`, `following_limit`, `blocked_limit` | The list is full | Remove someone first |
| `blocked` | You blocked this player | Unblock them first |
| `request_waiting` | They already asked you | Accept or decline |
| `friends_mode` | The game uses follows instead of friends, or the other way around | Use the other calls |
| `server_only` | Only your server changes friends in this game | |

## Items and shop

| Code | What it means | What to do |
| --- | --- | --- |
| `unknown_item` | No item has this name in this scope | Check **Inventory** |
| `insufficient_items` | The player doesn't have enough | `errorDetail` names the item |
| `not_for_sale`, `not_listed` | The item has no price, or isn't sold right now | |
| `price_changed` | The price isn't the one the player saw | Show the new one and ask again |
| `purchase_limit` | The player bought the most for now | |
| `stack_limit`, `item_out_of_range`, `duration_limit` | The player would have too many, or for too long | |
| `not_consumable`, `not_timed` | The item doesn't work that way | |
| `item_held` | The item came from a trade and is still locked | |
| `item_wrong_entity` | The item belongs to an entity, or to the player instead | Use that inventory |
| `invalid_items` | The catalog has a mistake | `problems` says where |
| `invalid_item_name`, `invalid_amount`, `invalid_price`, `duplicate_item` | A wrong value, or the same item twice | |

For [items with their own data](../inventory/gear.md):

| Code | What it means |
| --- | --- |
| `instances_required` | Name the instance, not an amount |
| `not_instanced` | This item has no instances |
| `invalid_instance`, `duplicate_instance`, `invalid_instance_data` | A wrong id, one named twice, or data over 4 KiB |
| `too_many_instances` | More than 25 in one call |
| `instance_limit` | The player has 500 |

## Trades

| Code | What it means |
| --- | --- |
| `trading_disabled` | Trading is off in this game |
| `trade_refused` | These two players can't trade with each other |
| `not_tradable` | This item can't be traded |
| `invalid_trade`, `invalid_trade_line`, `too_many_lines`, `invalid_expires_in` | The offer has a mistake, too many lines or a wrong duration |
| `open_offer_limit`, `pair_offer_limit`, `daily_limit` | Too many open offers, or too many trades today |
| `trade_unavailable` | Someone doesn't have the items any more |
| `trade_closed` | The offer was accepted, declined or ran out |
| `trades_unavailable` | This server has no trades |

## Seasons and battle passes

| Code | What it means | What to do |
| --- | --- | --- |
| `no_season` | No season is running | |
| `unknown_season` | This season has no battle pass here | |
| `season_closed` | The season hasn't started, or its claims have ended | |
| `tier_locked` | The player hasn't reached this tier | |
| `tier_claimed` | Nothing is left to claim | |
| `pass_required` | The rest of the tier needs the pass | Offer it to the player |
| `invalid_tiers`, `claim_too_large` | Wrong tiers, or too many together | Claim fewer |
| `invalid_seasons` | The calendar has a mistake | `problems` says where |
| `season_started` | A season that started can't change like this | Change a later one |
| `season_misconfigured` | The pass and its season or stat don't fit | Check **Progression → Seasons** |
| `seasons_unreadable` | The stored calendar can't be read | Save a new one |

## Payments

| Code | What it means | What to do |
| --- | --- | --- |
| `unknown_product`, `product_unavailable` | The product isn't sold here, or isn't in the catalog any more | Check the catalog |
| `product_limit` | The player bought it as often as they can | |
| `provider_unavailable`, `payments_unavailable`, `unknown_provider`, `provider_flow` | The store is off, unknown, or used the wrong way | Check **In-game purchases** |
| `payment_pending` | The store hasn't confirmed yet | Finish again in a moment |
| `too_many_pending_orders` | 10 orders wait for the player | Finish or cancel one |
| `order_not_found`, `order_closed`, `not_finishable`, `invalid_finish` | There is no such order, or this doesn't fit its state | Read the order again |
| `sandbox_payment` | A test payment in `production` | Test in another scope |
| `receipt_used`, `receipt_other_buyer`, `receipt_family_shared` | The purchase belongs to someone else | Don't confirm it |
| `receipt_buyer_missing` | The purchase doesn't say who bought it | Call `PrepareStoreAsync` before each purchase |
| `receipt_invalid`, `receipt_not_ours`, `receipt_too_large`, `receipt_type_unsupported` | Not a receipt of this app, or a subscription | |
| `receipt_revoked` | The store refunded it | |
| `invalid_currency`, `currency_unavailable`, `invalid_country`, `country_required`, `invalid_platform` | The currency, country or platform is missing or not supported | |
| `steam_id_required`, `steam_ticket_invalid`, `steam_order_unknown` | Steam doesn't know the player or the order | [Sign in with Steam](../sign-in/steam.md) |
| `steam_purchase_locked` | This Steam account can't buy | |
| `store_unavailable`, `webhook_retry` | The store doesn't answer | Try again |
| `store_auth_failed`, `payment_settings_invalid`, `payment_settings_unreadable`, `settings_invalid`, `settings_incomplete`, `invalid_setting`, `unknown_setting`, `settings_changed` | Your store settings are wrong | Check them on the dashboard |

## Cloud code

| Code | What it means | What to do |
| --- | --- | --- |
| `function_not_found` | No function has this name in this scope, or the player can't call it | Check the name, the scope and who can call it |
| `function_error` | Your function refused | Your own code is in `errorDetail.functionError` |
| `function_failed` | Your function failed, or its answer was too large | Read its logs |
| `function_timeout` | No answer in time. It may still have worked | Only call it again if that is safe |
| `function_args_too_large` | The arguments are too large | Send less |
| `function_busy`, `function_player_busy`, `function_project_busy`, `function_waking`, `function_backing_off`, `hosting_busy` | The function wasn't called, because it is busy, starting or failing | Call again after `retryAfterSeconds` |
| `function_quota_exceeded`, `hosting_compute_exceeded` | Over the month's [safety limit](../cloud-code/README.md#fair-use) | [Ask on Discord](https://discord.gg/NP9tP9Qx9R), or wait for the next month |
| `functions_paused`, `functions_unavailable`, `functions_usage_unavailable`, `function_settings_unreadable`, `function_allowance_unavailable`, `hosting_unavailable`, `hosting_allowance_unavailable` | Cloud code doesn't run right now | Try again later |
| `function_grant_other_player`, `function_grant_not_accepted`, `function_grant_invalid`, `function_grant_invalid_scope`, `hosted_grant_not_accepted`, `hosting_egress_refused` | A function used its permission for another player or call | Use the secret key on your own server |
| `invalid_event`, `event_too_large` | A server event isn't a JSON object, or is over 4 KB | |

When you deploy or change the settings:

| Code | What it means | What to do |
| --- | --- | --- |
| `build_failed`, `hosted_check_failed`, `invalid_source` | The code doesn't build or doesn't start | Read the message |
| `invalid_functions`, `invalid_schedules`, `invalid_rules`, `invalid_analytics`, `invalid_deploy_trust`, `invalid_hosting` | The settings have a mistake | `problems` says where |
| `hosting_not_enabled` | Hosting is off for this scope | [Turn it on](../cloud-code/hosted.md#set-it-up-once) |
| `hosting_preparing`, `hosting_turning_on` | Hosting is starting for the first time | Deploy again in a few minutes |
| `hosting_deploy_limit` | Over 50 deploys a day, or 500 a month | Wait |
| `hosting_limit_reached`, `hosting_account_too_new`, `hosting_suspended` | The project can't turn hosting on | [Ask on Discord](https://discord.gg/NP9tP9Qx9R) |
| `deploy_replaced` | Someone deployed before you | Look at the live version first |
| `invalid_replaces`, `invalid_version`, `invalid_deploy`, `invalid_project`, `deploy_not_allowed` | The deploy request itself is wrong | Update PurrServices, or use the [workflow](../cloud-code/deploying.md) |
| `version_not_kept`, `below_rollback_floor`, `below_baseline`, `rollback_check_failed` | You can't go back to that version | Pick a newer one |
| `deploy_not_trusted`, `deploy_token_invalid`, `deploy_source_not_allowed` | GitHub or the editor can't deploy here | See [Deploying](../cloud-code/deploying.md) |
| `deploy_unavailable`, `deploy_check_unavailable` | GitHub or PurrNet couldn't be asked | Deploy again in a moment |
| `deploy_endpoint_changed` | A deploy can't change the endpoint | Set it on the dashboard first |
| `endpoint_check_failed` | Your endpoint doesn't answer | Check its address |
| `too_many_signing_keys`, `signing_key_in_use` | The scope has 5 signing keys, or this one is still used | |
| `too_many_secrets`, `invalid_secret`, `secret_is_a_key` | 20 secrets at most, and never one of PurrNet's keys | |
| `too_many_hosts`, `invalid_host` | The list of addresses your code can call has a mistake | |

## Sign-in and links

| Code | What it means | What to do |
| --- | --- | --- |
| `provider_not_enabled`, `unknown_provider`, `invalid_provider` | This way in is off, or doesn't exist | Turn it on under **Players → Sign-in** |
| `provider_not_configured` | It isn't set up | Press **Set up** next to it |
| `invalid_request`, `invalid_credentials`, `unauthorized` | The service refused the player's ticket or token | See that service's page under [Sign-in](../sign-in/README.md) |
| `provider_unavailable`, `steam_unavailable`, `email_unavailable` | Steam, the email or another service doesn't answer | Try again |
| `username_taken` | Someone has this username | Ask for another one |
| `wrong_email_or_password` | One of the two is wrong | |
| `invalid_email`, `invalid_password` | Not an email address, or a password that isn't allowed | |
| `email_code_invalid` | The code is wrong, old or used | Send a new one |
| `too_many_email_codes`, `too_many_new_accounts` | Too many from this network | Wait |
| `no_browser_sign_in` | This way in doesn't work in the browser | See [the table](../sign-in/README.md#sign-in-with-an-account) |
| `code_required`, `wrong_code`, `code_attempts_exhausted` | The code from the game is missing or wrong | After five tries, start again |
| `sign_in_expired`, `sign_in_refused`, `too_many_pending_sign_ins` | The player took too long, said no, or started too often | Start again |
| `identity_in_use` | That way in has an account already | Sign in with it instead |
| `primary_identity` | The first way in can't be removed | |
| `too_many_links` | The account has 10 ways in | Remove one |
| `managed_by_website` | PurrNet's sign-in does this, not the backend | |
| `project_frozen` | The project can't sign players in now | [Ask on Discord](https://discord.gg/NP9tP9Qx9R) |

## Game servers

| Code | What it means | What to do |
| --- | --- | --- |
| `ticket_rejected` | The ticket is old, used, or another player's | Refuse the connection. The game asks for a new ticket |
| `invalid_ticket` | Not a ticket | Pass on exactly what the game got |
| `ticket_limit` | The player has 10 unused tickets | Ask for one right before you connect |
| `invalid_custom_id` | The id for [server sign-in](../sign-in/game-server.md) isn't allowed | |
| `invalid_ban_expiry` | The end of the ban isn't a time in the future | |
| `lobby_limit_reached` | The project has its most lobbies | Close lobbies you don't use |

## Deleting accounts

Send the same deletion again for the codes in the first row. That is always safe.

| Code | What it means |
| --- | --- |
| `account_not_deleted`, `storage_unavailable`, `file_removal_pending`, `deletion_interrupted` | Not finished yet. The account may still work |
| `deletion_incomplete` | The account is deleted, but something was saved meanwhile. Delete the player from your server |
| `account_being_deleted` | The account is being deleted right now |
| `account_deleted` | The account was deleted while this call ran |
| `credentials_changed` | The session ended before anything was deleted. Sign in and delete again |

## Imported accounts

| Code | What it means |
| --- | --- |
| `import_not_found` | No account waits under this id |
| `import_claimed`, `player_already_imported` | Another player took it, or this player already has one |
| `import_invalid` | The data doesn't fit your setup. `problems` says where |
| `invalid_legacy_id`, `invalid_import_source` | The id or the source isn't allowed |

## Next

* [Limits & errors](../limits-and-errors.md): the limits, and how to handle an error in code.
* [Discord](https://discord.gg/NP9tP9Qx9R): ask us about a code that makes no sense.
