---
icon: gauge
---

# Limits & errors

Use this reference to check request sizes, rate limits and error codes. PurrBackend is free in production. Reaching a technical limit never generates a bill.

In Unity, check `PlayerDataLimits` for player data constants. A rejected request includes details such as `limit`, `maxBytes`, `min` or `max` in `result.errorDetail`.

## Limits

### Player data

| Limit | Value | Over it |
| --- | --- | --- |
| Keys per player | **100** | 403 `key_limit` (with `limit`) |
| Size of one value | **64 KiB** (the value as JSON, UTF-8) | 413 `value_too_large` (with `max_bytes`) |
| Request body | **256 KiB** | 413 `body_too_large` (with `max_bytes`) |
| Key name | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit | 400 `invalid_key` |
| Changes in one request | **25**, each key once | 400 `too_many_operations`, `duplicate_key` |
| `ifVersion` | a whole number from 0 (writes) or 1 (deletes) | 400 `invalid_if_version` |

### Player files

| Limit | Value | Over it |
| --- | --- | --- |
| Files per player | **20** | 403 `file_limit` (with `limit`) |
| Size of one file | **5 MiB** | 413 `body_too_large` (with `max_bytes`) |
| All of a player's files together | **50 MiB** | 403 `byte_limit` (with `limit`) |
| File name | the same rule as key names | 400 `invalid_file_name` |

### Shared data

| Limit | Value | Over it |
| --- | --- | --- |
| Keys per account and scope | **200** | 403 `key_limit` (with `limit`) |
| Size of one value | **64 KiB** | 413 `value_too_large` |

### Project data

| Limit | Value | Over it |
| --- | --- | --- |
| Keys per project and scope | **200** | 403 `key_limit` (with `limit`) |
| Size of one value | **64 KiB** | 413 `value_too_large` |
| Keys in one change of several | **25**, each once | refused before sending (`ArgumentException`) |

### Access policy

| Limit | Value | Over it |
| --- | --- | --- |
| Rules per section (data, files) | **50** | 400 `invalid_policy` |
| Rule description | **200** characters | 400 `invalid_policy` |
| Time for a change to reach every server | up to **10 seconds** | |

### Stats & leaderboards

| Limit | Value | Over it |
| --- | --- | --- |
| Stats per project and scope | **50** | 400 `invalid_stats`; 403 `stat_limit` (with `limit`) when your server's write would create one more |
| Stat description | **200** characters | 400 `invalid_stats` |
| Stat name | the same rule as key names | 400 `invalid_stat_name` |
| A value | a whole number from **-9007199254740991 to 9007199254740991** (±(2^53 - 1)) | 400 `invalid_stat_value`; a sum past it: 400 `stat_out_of_range` |
| A stat's own `min` / `max` | what you define, within the range above; none by default | 400 `stat_out_of_bounds` (with `index`, `name`, `min`, `max`) |
| Stats changed in one request | **25**, each stat once; each counts as one request | 400 `too_many_updates`, `duplicate_stat` |
| Leaderboard page | **1 to 100** entries (10 by default) | 400 `invalid_limit` (with `min`, `max`) |
| Leaderboard offset | **0 to 10000** | 400 `invalid_offset` (with `min`, `max`) |
| Around me | **0 to 25** entries above and below (5 by default) | 400 `invalid_radius` (with `min`, `max`) |
| Around me depth | ranked down to **10001** | not an error: `rank` null, `value` set, `beyond` 10001 |
| Periods kept | the current and the previous one | older ones are removed |

### Entities

| Limit | Value | Over it |
| --- | --- | --- |
| Entity types per project and scope | **8** | 400 `invalid_policy` |
| Entities of one type per player | `maxPerPlayer`, **1 to 16** (3 by default) | 403 `entity_limit` (with `limit`, `type`) |
| Entities per player, all types together | **16** | 403 `entity_total_limit` (with `limit`, `type`) |
| What one entity holds | the player's own data and files limits, per entity | as for the player |
| Entity name | 1 to 64 characters of plain text | 400 `invalid_entity_name` |
| Id lookups | **60** per player per minute, on top of their requests | 429 `rate_limited` |

### Friends

| Limit | Value | Over it |
| --- | --- | --- |
| Friends plus requests sent | **200** per player | 403 `friend_limit` (with `limit`) |
| Requests waiting for one player | **100** | not an error: further requests wait on the senders' sides |
| Players followed | **500** | 403 `following_limit` (with `limit`) |
| Blocks, kept blocks included | **500** | 403 `blocked_limit` (with `limit`) |
| Followers page | **1 to 100** (50 by default) | 400 `invalid_limit` |
| Friend changes | **30** per player per minute | 429 `rate_limited` |
| Requests to the same player | **5** per hour | 429 `rate_limited` |
| Friend code lookups | **20** per player per minute | 429 `rate_limited` |
| Name checks and finds by name | **30** per player per minute together, where names are unique | 429 `rate_limited` |
| Friend code | 10 letters and digits, shown `XXXXX-XXXXX` | 400 `invalid_friend_code` |

### Lobbies

| Limit | Value | Over it |
| --- | --- | --- |
| Players per lobby | Up to **256** by default. Check your project dashboard for its configured capacity. | Larger `maxPlayers` values are clamped to capacity. Joining a full lobby returns 409. |
| Lobbies at once, per project, all scopes together | Unlimited under fair use unless the project has a specific override | 403 `lobby_limit_reached` if a configured limit is reached |
| Lobby metadata | **10** keys, key **64** characters, value **256** | 400 |
| Player metadata | **5** keys per player, key **64** characters, value **256** | 400 |
| Chat message | **512** bytes; the last **50** are kept | 400 |
| One lobby query | **10** string and number filters, **3** near-value sorts, **50** results | 400 |
| Seat without a connection or poll | removed after **30 seconds** | |
| Lobby without activity | destroyed after **30 minutes** | |
| Lobby changes (create, join, leave, kick, open or close, destroy, metadata) | **60** per player per minute | 429 `rate_limited` |
| Lists, chat | **60** each per player per minute | 429 `rate_limited` |
| `PollAsync` | **120** per player per minute | 429 `rate_limited` |

Every value and what each refusal says: [Lobbies](lobbies.md#limits).

### Matchmaking

| Limit | Value | Over it |
| --- | --- | --- |
| Queues per project | **32** live, **96** archived | 409 |
| Players in a match | **16**; competitive: 2 teams of 1 to **8** | the dashboard refuses the queue |
| Searches at once per player | **1** ticket or match per scope, across all queues | 409 |
| Players in one queue at once | **2048** | 429 |
| Regions in one ticket | **16**, each 0 to 10,000 ms | 400 |
| Claim of a match by your server | **20 seconds**, renewable up to the allocation timeout | 409 |
| Cooldown after a failed ready check | **30 seconds** | 429 |

Matchmaking calls share the player's lobby budget. Every value and what each refusal says: [Matchmaking](matchmaking.md#limits).

### Cloud code

| Limit | Value | Over it |
| --- | --- | --- |
| Answered calls a month | fair use: a line of **1,000,000** a project and **2,000,000** shared by an account's free projects; nothing is refused at the line, the safety limit is **10 times** it | 429 `function_quota_exceeded` until the UTC month turns, past the safety limit (see [Cloud code](cloud-code/README.md#fair-use)) |
| A function's calls per player | its `callsPerPlayerPerMinute`: **1 to 600** (60 by default) | 429 `rate_limited` |
| A function's arguments | its `argsMaxBytes`: up to **64 KiB** (16 KiB by default) | 413 `function_args_too_large` (with `limit`) |
| A function's result | its `resultMaxBytes`: up to **256 KiB** (64 KiB by default) | 502 `function_failed` |
| A function's time | its `timeoutMs`: **100 ms to 15 s** (5 s by default) | 504 `function_timeout` (it may still have run) |
| Functions per scope | **100**, one endpoint | 400 `invalid_functions`: the deploy is refused |
| Signing keys per scope | **5** | 409 `too_many_signing_keys` (with `limit`) |
| An endpoint failing every call | after **5** failures in a row it is left alone for **30 s** | 502 `function_failed` at once |

### Requests per minute

| Budget | Value | Counted per |
| --- | --- | --- |
| A player's requests | **120** | player, project and scope. Data, files, shared data, stats, leaderboards, export and deletion all count; several changes as one count one per change, and so does each stat of an update |
| From one network address | **600** | IP address, across every route and every player behind it |
| Sign-ins and session checks | **120** | network (an IPv4 address, or an IPv6 /64), before a player exists. Counted by the sign-in service; we may raise it for an event such as a game jam |
| Game server (secret key) | **1200** | project and scope, apart from every player's |
| Admin key and dashboard changes | **60** | project and scope |
| Dashboard support view | **60** | project and scope, apart from the admin budget |

Over a budget: 429 `rate_limited`, with `retry_after_seconds` and a `Retry-After` header. In Unity it is `result.retryAfterSeconds`: wait that long before trying again. Budgets are counted in one-minute windows.

### Requests at once

Budgets count requests a minute. Separately, at most **2** requests for one player run at the same time; up to **32** more wait their turn (up to 10 seconds). Your game's requests and your servers' requests for that player count together. Sending a few requests together, as a game does when it starts, is fine: they just queue. Past that the answer is 429 `too_many_concurrent_requests`, and when the service has no database connection free it is 503 `database_busy`. Both mean **nothing was done**, so PurrServices sends the request again by itself, up to 3 times after the wait the service asks for (`busyRetries` on the client's `ServiceHttp`, 0 to switch it off). Your code sees one of these codes only when every try was refused: send fewer requests for that player at once.

### Everything else

| Limit | Value |
| --- | --- |
| Scope | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit; upper case is read as lower case |
| Player id in a server route | `<provider>:<id>`, the id part 1 to 128 characters |
| Ways in per account (linked sign-ins) | **10** (403 `too_many_links`) |
| Server ticket | **2 minutes**, used **once**; at most **10** unused per player (403 `ticket_limit`) |
| Privacy log records | kept **3 years**, then removed |
| Change history | the newest **1000** changes per project and per account, per scope |
| Privacy log and change history pages | `limit` 1 to **200**, 50 by default |
| Export records in the privacy log | one per player per hour |
| Support view records | one per player per hour |

## Errors

Every error answer is JSON: `{ "error": "<for a person>", "code": "<for your code>", ... }`. Switch on `code`, never on the message: codes are stable, messages may change. In Unity, `HttpResult<T>.errorCode` is the code and `error` the message; `PlayerDataErrors` (and `PlayerAuthErrors` for account links) has constants for the codes a game handles. The extra fields (`limit`, `max_bytes`, `index`, `key`, `version`, `field`, `allowed`, `name`, `min`, `max`, `parameter`) are in `HttpResult<T>.errorDetail`.

A code never tells a caller more than they may know: a hidden value is `not_found` exactly like a missing one, and `server_only` is the same whether the value exists or not.

PurrServices checks names, player ids, `ifVersion`, stat values and leaderboard ranges before anything is sent, and throws an `ArgumentException` (or `ArgumentOutOfRangeException`) instead of making the request.

### Your request

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_json`, `invalid_body` | the body is not JSON, not an object, or misses a field | fix the request |
| 400 | `json_too_deep` | the body nests objects and arrays deeper than 100 levels (`limit`) | flatten it |
| 400 | `unknown_field` | the body has a field this request does not take (`field`, `allowed`) | check the spelling; it is refused so a typo never changes what a write means |
| 400 | `invalid_key`, `invalid_file_name` | the name breaks the naming rule | use 1 to 64 letters, digits, `.` `_` `-` |
| 400 | `invalid_if_version` | `ifVersion` is not a whole number from 0 (writes) or 1 (deletes) | pass the `version` you read, or 0 for "only if new" |
| 400 | `invalid_visibility` | a visibility that is not `owner` or `public` (`field`; `index`, `key` in a batch) | use `PlayerVisibility.Owner` or `PlayerVisibility.Public`; the Unity client checks it before sending |
| 400 | `invalid_operation`, `duplicate_key`, `too_many_operations` | a "several changes as one" request is malformed (`index`, `key`, `limit`) | each key once, at most 25 changes |
| 400 | `invalid_scope`, `invalid_player_id`, `invalid_url`, `invalid_limit`, `invalid_cursor`, `invalid_display_name` | that header, path part or parameter | fix the value |
| 400 | `invalid_policy` | the access policy does not validate (`problems` lists each with where and why) | fix what `problems` names; nothing was changed |
| 400 | `unknown_parameter`, `duplicate_parameter` | a query parameter the route does not take, or one given twice (`parameter`, `allowed`) | check the spelling; it is refused so a typo never reads something else |
| 404 | `no_such_route` | no such route | check the path |
| 405 | `method_not_allowed` | the route exists, the method does not (writing shared data from a game, for one) | |
| 413 | `body_too_large`, `value_too_large` | the body, or one value, is over its limit (`max_bytes`) | make it smaller, or split it |

### Keys and sessions

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 401 | `missing_api_key`, `invalid_api_key` | no key, or a key no project has | check the project's key in PurrServices |
| 401 | `session_required`, `session_invalid` | no player session, or one that is unknown or expired | sign the player in again |
| 401 | `missing_player_session`, `invalid_player_session` | the same, from [lobbies](lobbies.md) and [matchmaking](matchmaking.md) | sign the player in again |
| 403 | `lobby_limit_reached` | The project reached its configured concurrent lobby limit across all scopes. | Close unused lobbies and check the project’s capacity on the dashboard. |
| 403 | `public_key_required` | a secret or admin key on a route a game uses | **that key is in a game client: revoke it now.** Games use the public key only |
| 403 | `secret_key_required` | a public or admin key on a game server route | use the secret key, on the server |
| 403 | `admin_key_required` | another key on a configuration route | use the admin key, from your own tooling |
| 403 | `support_grant_required` | a key on a dashboard support route | those routes are for the dashboard only |
| 403 | `grant_other_player` | a dashboard support or erasure grant used for another player than the one it was made for | open the player again on the dashboard |
| 403 | `erasure_grant_used` | a dashboard erasure grant sent a second time: each is good for one deletion | start the deletion again on the dashboard |
| 401 | `credentials_changed` | an account deletion whose session (or your secret key) stopped being valid before anything was erased; nothing was deleted | sign the player in again, then delete |
| 403 | `backend_not_enabled`, `forbidden` | the project may not use the backend | check the project on the dashboard |

### The player's data

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 403 | `server_only` | the player tried to change a name only your server may change (`index`, `key` in a batch) | write it from your [game server](game-servers.md), or change the [access policy](access-policy.md) |
| 403 | `key_limit` | 100 keys per player (200 for shared data and project data) | delete keys you no longer need, or combine small values into one |
| 403 | `file_limit` | 20 files per player | delete old files |
| 403 | `byte_limit` | 50 MiB of files per player | delete or shrink files |
| 404 | `not_found` | no such value or file, or one hidden from this caller (for another player: anything not public) | for a game, usually "use the default" |
| 409 | `version_conflict` | the stored version is not your `ifVersion` (`version`: what is stored, 0 = nothing; `index`, `key` in a batch) | read again, merge, retry |
| 429 | `rate_limited` | over a request budget (`retry_after_seconds`) | wait that long, then retry; batch your changes |
| 429 | `too_many_concurrent_requests` | too many requests for this player at the same time; nothing was done (`limit`: how many run at once) | PurrServices already sent it again; send fewer at once (see [Requests at once](#requests-at-once)) |
| 409 | `account_being_deleted` | the player's account is being deleted right now; nothing was written | send it again in a moment (`Retry-After`): the old account's session is then refused, a new account under the same id goes through |

### Ours: send it again

| Status | `code` | Means |
| --- | --- | --- |
| 500 | `internal_error` | a failure on our side; nothing else is said |
| 503 | `identity_unavailable`, `unavailable` | a part of the service is unreachable for a moment |
| 503 | `database_busy` | the service was too busy to start the request; nothing was done. PurrServices sends it again by itself; you see it only when every try found it busy |
| 503 | `file_changing` | the file is being replaced right now: retry after a second |
| 503 | `export_busy` | another player's export is being built on this machine (one at a time): ask again after `Retry-After` |
| 503 | `not_recorded` | a record the request depends on could not be written. A deletion: send it again, it is safe. A change of configuration with the admin key: it was made and stands, only its history record is missing. A stats write from your server that would have created a stat: nothing was done (no stat, no value), so send it again; a `sum` never counts twice |
| 503 | `publisher_unknown` | the service can't tell which account owns the project, so shared data is unavailable |
| 503 | `storage_unavailable` | an account deletion could not yet remove every one of the player's files from storage; the account is kept. Send the same deletion again |
| 503 | `file_removal_pending` | an account deletion began while one of the player's uploads was still on its way; its bytes may land until its reservation runs out (at most 15 minutes), so the account is kept. Send the same deletion again after `Retry-After` |
| 502, 503 | `account_not_deleted` | the data is deleted, the account not yet: send the same deletion again |
| 503 | `deletion_interrupted` | an account deletion could not keep its record current and stopped before the account was deleted; some data may be gone, the account still works. Send the same deletion again |
| 500 | `deletion_incomplete` | the account is deleted, but something written while it was being deleted could not be removed: your game server finishes it by deleting the player |

### Stats & leaderboards

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_stats` | the stat definitions do not validate (`problems` lists each with where and why) | fix what `problems` names; nothing was changed |
| 400 | `invalid_stat_name`, `invalid_stat_value` | a stat name or value breaks its rule (`index`, `name`, `min`, `max`) | a whole number within ±(2^53 - 1), a name like a key |
| 400 | `invalid_update`, `duplicate_stat`, `too_many_updates` | an update is malformed, names a stat twice, or has more than 25 (`index`, `name`, `limit`) | each stat once, at most 25 per request |
| 400 | `stat_out_of_range` | a sum would leave ±(2^53 - 1) (`index`, `name`); nothing was changed | |
| 400 | `stat_out_of_bounds` | a write would leave the stat's own `min` or `max` (`index`, `name`, `min`, `max`; a bound not set is ±(2^53 - 1)): a sum by its new total, the others by the value sent; nothing was changed | stay within the bounds, or change them with the admin key |
| 400 | `invalid_offset`, `invalid_radius`, `invalid_period` | a leaderboard parameter out of range (`min`, `max`), or `previous` of a stat that never resets | |
| 403 | `server_only` | the player wrote a stat only your server may write (`index`, `name`) | write it from your [game server](game-servers.md) |
| 403 | `stat_limit` | your server's write would create a stat, and the project and scope already have 50 (`limit`, `index`, `name`); nothing was changed | remove stats you no longer use, or write one that exists |
| 404 | `unknown_stat` | no stat of that name is defined in this project and scope, or it was removed (a player's write or a leaderboard read; your server's write creates it) | check the [stat definitions](stats-and-leaderboards.md#defining-stats) |
| 409 | `definitions_changed` | the stat definitions kept changing while the update was written, or while the admin key replaced them; nothing was changed | send it again |
| 400 | `stat_wrong_entity` | a player stat written through an entity, or an entity stat through the player or another type (`index`, `name`, `entity`); nothing was changed | write it through the level its definition names |
| 400 | `entity_leaderboard` | around me or friends of a leaderboard that ranks entities (`name`, `entity`) | read the full board |

### Entities

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_entity_id` | not `ent_` and 22 letters, digits, `_` or `-`; nothing was read | pass the `id` the service gave |
| 400 | `invalid_id` | a lookup of something that is neither a player id nor an entity id | |
| 400 | `invalid_entity_name` | a name that is not 1 to 64 characters of plain text (`field`) | |
| 403 | `server_only` | a player's create, rename or delete of a type whose `player` is not `write` | do it from your [game server](game-servers.md), or change the type in the [access policy](access-policy.md#friends-and-entities) |
| 403 | `server_only` | a player renaming themselves when the access policy's `players.rename` is `server` | rename them from your [game server](game-servers.md) |
| 403 | `entity_limit`, `entity_total_limit` | the most of this type, or of all types together (`limit`, `type`) | delete one first |
| 409 | `name_taken` | the type keeps names unique and another entity of its pool holds this name, or the project keeps player names unique and another player holds this display name (`field`, `pool`) | pick another name |
| 409 | `rename_cooldown` | a player's own rename (or a server's with `charge: true`) sooner than the type's or `players`' `renameCooldown` allows (`until`) | wait until `until` |
| 403 | `find_by_name_off` | finding a player by name in a project without `players.findByName` | use a [friend code](friends.md), or turn it on in the [access policy](access-policy.md) |
| 409 | `name_in_use` | a server freeing a name its holder goes by now; only a name kept after a rename is freed | rename the holder instead |
| 402 | `rename_item_required` | the type's `renameCost` takes `amount` of `item`, and the player has fewer | grant or sell the item first |
| 409 | `rename_cost_unavailable` | the `renameCost` item is no longer one the catalog can take (`item`) | put the item back in the catalog, or change the policy |
| 400 | `invalid_charge` | a server rename's `charge` that is not `true` or `false` | |
| 404 | `unknown_entity_type` | the type is not declared, or is closed to players' clients: the same answer | check the policy's `entities` |
| 409 | `entity_retained` | a player deleting an entity that holds something the policy keeps past account deletion | your server deletes it |
| 503 | `entities_unavailable` | this deployment of the service has no entities | tell us |

### Friends

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `cannot_friend_self` | asking, accepting, following or blocking yourself | |
| 400 | `invalid_friend_code` | a friend code that is not 10 letters and digits once dashes and spaces are dropped | check what was typed; `FriendCodes.TryRead` says before sending |
| 403 | `friends_mode` | the project's friends are the other kind (`mode`): one-way refuses requests, two-way refuses follows | use the calls of the project's mode, or change it in the [access policy](access-policy.md#friends-and-entities) |
| 403 | `server_only` | the project's `friends.player` keeps this to your server | make the change from your [game server](game-servers.md) |
| 403 | `friend_limit`, `following_limit`, `blocked_limit` | the most friends plus requests sent, follows, or blocks (`limit`) | remove some first |
| 409 | `blocked` | the caller blocked this player. Never said to the one blocked | unblock first |
| 409 | `request_waiting` | following a player who asked the caller to be friends | accept or decline first |

### Cloud code

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 404 | `function_not_found` | no function of that name in this project and scope, or not one this caller may call (`callers`). Always the same answer | check the name, the scope it was deployed to and its `callers` |
| 413 | `function_args_too_large` | the arguments are larger than the function takes (`limit`) | send less |
| 422 | `function_error` | your function refused; its own code is `functionError` (`errorDetail.functionError` in Unity) | show the player what your code means |
| 429 | `function_quota_exceeded` | The project or account reached the cloud code safety limit. Check `scope`, `used`, `limit` and `resetsAt`. | Retry after `resetsAt` or [contact PurrNet](https://purrnet.dev/contact) if the game needs more capacity. [Cloud code](cloud-code/README.md#fair-use) is free. |
| 429 | `hosting_compute_exceeded` | Hosted functions reached the [compute safety limit](cloud-code/hosted.md#limits-and-fair-use). | Retry at the start of the next UTC month or contact PurrNet about capacity. |
| 502 | `function_failed` | your endpoint failed, could not be reached, or answered something that is not a result | look at your endpoint's logs |
| 503 | `functions_unavailable` | this deployment of the service has cloud code switched off | tell us |
| 503 | `functions_usage_unavailable` | the month's calls could not be read right now (Admin API) | try again |
| 504 | `function_timeout` | no answer in time; it may still have run | retry only what is safe twice |
| 403 | `function_grant_other_player`, `function_grant_not_accepted` | a function's call grant used for another player, or on a route it does not open | use the project's secret key on your host for that |
| 401 | `deploy_token_invalid` | the deploy's GitHub token is not GitHub's, not current, or not for this backend's audience (its public address, e.g. `https://backend.purrnet.dev`) | request that audience ([Deploying](cloud-code/deploying.md#the-deploy-tokens-audience)) |
| 403 | `deploy_endpoint_changed` | a deploy naming another endpoint than the one you set, or deploying to a scope with none set; nothing was changed | set the endpoint on the dashboard (Cloud code → Functions → Endpoint) first, then deploy ([Deploying](cloud-code/deploying.md#a-deploy-keeps-the-endpoint)) |

### Payments

Buying:

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 402 | `payment_pending` | the store has not confirmed the payment yet | finish again in a moment, or use `WaitForOrderAsync` |
| 404 | `unknown_product` | this store sells no such product here (`product`) | check the product's id and the stores ticked for it |
| 409 | `provider_unavailable` | the store is not switched on in this project and scope (`provider`) | switch it on, or offer only what `GetOptionsAsync` lists |
| 409 | `currency_unavailable` | the product has no price in the player's store currency | add a price in that currency |
| 409 | `product_limit` | the player bought this product as often as its `limit` allows (`product`, `limit`) | hide the product for this player |
| 409 | `too_many_pending_orders` | the player has 10 checkouts waiting | finish one, or wait: each ends after a day |
| 409 | `sandbox_payment` | a test payment in the `production` scope: it never grants there | test in another scope, or save the store's live settings |
| 409 | `payment_mismatch` | what was paid is not what the checkout asked for; the order stays `paid` | look at it in the store, then [accept or refund it](payments/README.md#a-paid-order-that-wasnt-granted) |
| 409 | `product_unavailable` | a paid order's product is no longer in the catalog; the order stays `paid` | put the product back with the same id |
| 502 | `store_unavailable` | the store could not be reached, or answered something unexpected; nothing was granted | try again in a moment |
| 502 | `store_auth_failed` | the store refused your credentials | **Test settings** on the dashboard |
| 503 | `payments_unavailable` | payments are off, or the store has no valid settings here | check the store's settings |
| 503 | `payments_closed`, `project_payments_closed` | PurrNet closed new purchases for now, everywhere or for this project. Nothing was charged, and purchases already started still finish | try again later, or [ask us](https://purrnet.dev/contact) |

Setting a store up:

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `settings_refused` | the store refused the key, or the key may not do what is needed; nothing was saved | copy the key again; for a Stripe restricted key see [its permissions](payments/stripe.md#setting-it-up) |
| 400 | `settings_incomplete` | a store switched on without its required settings (`missing`) | fill in what `missing` names |
| 400 | `unknown_setting`, `invalid_setting` | a setting the store does not have, or a value that breaks its rules (`setting`) | fix that setting |
| 409 | `provider_closed` | this store can't be switched on yet (`provider`) | use another store |
| 409 | `purchases_open` | the store's settings can't be removed while a purchase there is open (`provider`); nothing was removed | switch the store off and remove it a day later |
| 409 | `settings_changed` | somebody else saved these settings at the same moment; nothing was changed | save again |

Listing purchases (`GET /api/server/purchases`):

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_state` | `state` is not `pending`, `paid`, `granted`, `failed` or `refunded` | use one of them |
| 400 | `invalid_order_id`, `invalid_transaction_id` | `id` or `transactionId` is not one | check what was pasted |
| 400 | `invalid_before` | `before` is not the `next` of an earlier page | pass `next` as you got it |

Receipts and orders:

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `receipt_other_buyer` | the purchase carries another player's buyer token: it was bought for another account. Nothing was granted, the purchase stays its buyer's | don't confirm it; `PurchaseReceipt.NextStep` says `Refused` |
| 400 | `receipt_buyer_missing` | the purchase carries no buyer token, and the provider's `requireBuyerToken` setting is `"true"` | call `PrepareStoreAsync` right before every purchase ([Apple](payments/apple.md#the-buyer-token), [Google Play](payments/google-play.md#the-buyer-token)) |
| 400 | `receipt_family_shared` | an App Store purchase shared through Family Sharing: only the buyer's own is redeemed | don't confirm it |
| 409 | `receipt_used` | this store transaction already granted, to another player or in another scope of the project. The same player in the same scope gets their order back instead | don't confirm it |
| 409 | `order_closed` | the order is not in the state this needs: pending (or paid) to finish, granted or paid to refund or grant | read the order; `state` says where it is |
| 503 | `webhook_retry` | a store's notification could not be acted on right now (the store sends it again) | nothing: the store retries |

### Sign-in and account links

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_request` | the sign-in was malformed | check what the `SignIn` needs (`SignIn.Problem`) |
| 401 | `unauthorized` | the sign-in's credentials were refused | sign in again; see the page for that [way in](sign-in/README.md) |
| 409 | `identity_in_use` | that way in already has an account of its own, or is linked to another | accounts are never merged: sign in with it instead |
| 409 | `primary_identity` | the way in the account was created with can't be unlinked | |
| 403 | `too_many_links` | the account already has **10** ways in, the most it may have | remove one first |
| 404, 501 | `managed_by_website` | this is done at the PurrNet website, not here | |

In Unity, `PlayerAuthErrors` has constants for the three account-link codes.

### Server tickets

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_ticket` | what the server sent is not shaped like a ticket | pass on exactly the `ticket` the client got |
| 403 | `ticket_rejected` | the ticket does not prove this player: unknown, expired, already used or another player's. Always the same answer | refuse the connection; the player's client can ask for a new ticket |
| 403 | `ticket_limit` | the player already holds 10 unused tickets | ask for a ticket only right before connecting; unused ones expire after 2 minutes |
