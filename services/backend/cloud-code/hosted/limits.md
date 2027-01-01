---
description: Limits of cloud functions hosted by PurrNet, fair use of compute, and what each deploy and call error means.
---

# Hosting limits & errors

Hosting your functions with PurrNet is free, in development and in the live game. These limits hold for [hosted functions](../hosted.md), on top of the [calls per month](../README.md#fair-use).

## Limits

| | |
| --- | --- |
| Source | **200** files and **1 MB** in a deploy, with **100** functions |
| File names | Letters, digits, `_`, `.` and `-` |
| Deploys | **10** an hour, **50** a day and **500** a month per scope |
| One call | **256 MB** of memory and at most **15 seconds** |
| Calls running together | **5** per scope and **2** per player |
| Hosted scopes | **3** per project |
| Hosted projects | **5** free projects per account |
| Logs of a call | **200** lines and **16 KB** |
| Logs kept | **7 days**, with the last **200** calls of a player and **5,000** of a scope |

## Fair use

A free project has about 20 hours of compute a month. Nothing is refused when you pass that. At ten times as much, calls fail with `hosting_compute_exceeded` until the next month (UTC). [Contact us](https://purrnet.dev/contact) if your game needs more.

## Errors when you deploy

| Code | What to do |
| --- | --- |
| `build_failed` | Fix the problems listed under the button |
| `hosted_check_failed` | The new version didn't start. Look at what runs when your code loads |
| `hosting_preparing` | Wait. PurrNet prepares the scope for its first deploy, or the first after 14 days, and the window tries again |
| `hosting_not_enabled` | Turn hosting on for this scope under **Cloud code → Hosted versions** |
| `deploy_source_not_allowed` | Allow deploys from the Unity editor in the same place |
| `deploy_replaced` | Someone deployed or rolled back in the meantime. Check the versions and deploy again |
| `rate_limited`, `hosting_deploy_limit` | Too many deploys. The message says how long to wait |
| `below_rollback_floor` | The version is older than the [rollback floor](versions.md#block-old-versions) |
| `rollback_check_failed`, `below_baseline` | This old version can't run any more. Deploy instead |
| `hosting_limit_reached` | The project or account has its most hosted scopes or projects |
| `hosting_account_too_new` | The owner's account has to be 24 hours old |
| `hosting_suspended` | Contact us |

## Errors when you call a function

| `errorCode` | What to do |
| --- | --- |
| `function_busy`, `function_player_busy` | Too many calls run together. Try again after `retryAfterSeconds` |
| `function_waking`, `hosting_busy` | Try again after a few seconds |
| `hosting_compute_exceeded` | See [Fair use](#fair-use) |
| `functions_paused` | PurrNet paused your functions. Contact us |
| `hosted_grant_not_accepted` | Your code asked for more than the calling player's data, files, stats and inventory |
| `function_grant_invalid` | Your code used `ctx` after the call was over |

The other errors of a call are on [Functions in C#](../csharp.md#errors-in-the-game).

## Next

* [Hosted by PurrNet](../hosted.md): deploy and read the logs.
* [Versions & rollback](versions.md): go back to an older version.
