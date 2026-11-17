---
icon: gauge
---

# Limits & errors

Every limit PurrNet Services holds a game to, with its value, and every error code with what to do about it. Every refusal names the limit it hit: there are no hidden ones. If you hit a limit that is not on this page, tell us: that is a bug in this page.

Today every project has the same limits. In Unity they are constants on `PlayerDataLimits`, and a refusal carries the limit it hit in `result.errorDetail` (`limit`, `maxBytes`), so you never have to find one by trial.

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

### Access policy

| Limit | Value | Over it |
| --- | --- | --- |
| Rules per section (data, files) | **50** | 400 `invalid_policy` |
| Rule description | **200** characters | 400 `invalid_policy` |
| Time for a change to reach every server | up to **10 seconds** | |

### Requests per minute

| Budget | Value | Counted per |
| --- | --- | --- |
| A player's requests | **120** | player, project and scope. Data, files, shared data, export and deletion all count; several changes as one count one per change |
| From one network address | **600** | IP address, across every route and every player behind it |
| Sign-ins and session checks | **120** | network (an IPv4 address, or an IPv6 /64), before a player exists. Counted by the sign-in service; we may raise it for an event such as a game jam |
| Game server (secret key) | **1200** | project and scope, apart from every player's |
| Admin key and dashboard changes | **60** | project and scope |
| Dashboard support view | **60** | project and scope, apart from the admin budget |

Over a budget: 429 `rate_limited`, with `retry_after_seconds` and a `Retry-After` header. In Unity it is `result.retryAfterSeconds`: wait that long before trying again. Budgets are counted in one-minute windows.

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

Every error answer is JSON: `{ "error": "<for a person>", "code": "<for your code>", ... }`. Switch on `code`, never on the message: codes are stable, messages may change. In Unity, `HttpResult<T>.errorCode` is the code and `error` the message; `PlayerDataErrors` (and `PlayerAuthErrors` for account links) has a constant for every code below. The extra fields (`limit`, `max_bytes`, `index`, `key`, `version`, `field`, `allowed`) are in `HttpResult<T>.errorDetail`.

A code never tells a caller more than they may know: a hidden value is `not_found` exactly like a missing one, and `server_only` is the same whether the value exists or not.

PurrServices checks names, player ids and `ifVersion` before anything is sent, and throws an `ArgumentException` (or `ArgumentOutOfRangeException`) instead of making the request.

### Your request

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_json`, `invalid_body` | the body is not JSON, not an object, or misses a field | fix the request |
| 400 | `unknown_field` | the body has a field this request does not take (`field`, `allowed`) | check the spelling; it is refused so a typo never changes what a write means |
| 400 | `invalid_key`, `invalid_file_name` | the name breaks the naming rule | use 1 to 64 letters, digits, `.` `_` `-` |
| 400 | `invalid_if_version` | `ifVersion` is not a whole number from 0 (writes) or 1 (deletes) | pass the `version` you read, or 0 for "only if new" |
| 400 | `invalid_operation`, `duplicate_key`, `too_many_operations` | a "several changes as one" request is malformed (`index`, `key`, `limit`) | each key once, at most 25 changes |
| 400 | `invalid_scope`, `invalid_player_id`, `invalid_url`, `invalid_limit`, `invalid_cursor`, `invalid_display_name` | that header, path part or parameter | fix the value |
| 400 | `invalid_policy` | the access policy does not validate (`problems` lists each with where and why) | fix what `problems` names; nothing was changed |
| 404 | `no_such_route` | no such route | check the path |
| 405 | `method_not_allowed` | the route exists, the method does not (writing shared data from a game, for one) | |
| 413 | `body_too_large`, `value_too_large` | the body, or one value, is over its limit (`max_bytes`) | make it smaller, or split it |

### Keys and sessions

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 401 | `missing_api_key`, `invalid_api_key` | no key, or a key no project has | check the project's key in PurrServices |
| 401 | `session_required`, `session_invalid` | no player session, or one that is unknown or expired | sign the player in again |
| 403 | `public_key_required` | a secret or admin key on a route a game uses | **that key is in a game client: revoke it now.** Games use the public key only |
| 403 | `secret_key_required` | a public or admin key on a game server route | use the secret key, on the server |
| 403 | `admin_key_required` | another key on a configuration route | use the admin key, from your own tooling |
| 403 | `support_grant_required` | a key on a dashboard support route | those routes are for the dashboard only |
| 403 | `backend_not_enabled`, `forbidden` | the project may not use the backend | check the project on the dashboard |

### The player's data

| Status | `code` | Means | What to do |
| --- | --- | --- | --- |
| 403 | `server_only` | the player tried to change a name only your server may change (`index`, `key` in a batch) | write it from your [game server](game-servers.md), or change the [access policy](access-policy.md) |
| 403 | `key_limit` | 100 keys per player (200 for shared data) | delete keys you no longer need, or combine small values into one |
| 403 | `file_limit` | 20 files per player | delete old files |
| 403 | `byte_limit` | 50 MiB of files per player | delete or shrink files |
| 404 | `not_found` | no such value or file, or one hidden from this caller | for a game, usually "use the default" |
| 409 | `version_conflict` | the stored version is not your `ifVersion` (`version`: what is stored, 0 = nothing; `index`, `key` in a batch) | read again, merge, retry |
| 429 | `rate_limited` | over a request budget (`retry_after_seconds`) | wait that long, then retry; batch your changes |

### Ours: send it again

| Status | `code` | Means |
| --- | --- | --- |
| 500 | `internal_error` | a failure on our side; nothing else is said |
| 503 | `identity_unavailable`, `unavailable` | a part of the service is unreachable for a moment |
| 503 | `file_changing` | the file is being replaced right now: retry after a second |
| 503 | `not_recorded` | the change was made but its record could not be written; sending it again is safe |
| 503 | `publisher_unknown` | the service can't tell which account owns the project, so shared data is unavailable |
| 502, 503 | `account_not_deleted` | the data is deleted, the account not yet: send the same deletion again |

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
