---
description: Roll a hosted cloud function deploy back, what PurrNet does when a version breaks, and how to block old versions.
---

# Versions & rollback

Each deploy of your [hosted functions](../hosted.md) makes a new version, and a scope keeps the last 5. The **PurrBackend** window lists them under **Versions**.

## Go back yourself

Press **Roll back** on a version. PurrNet tries it once and makes it live if it answers. Otherwise the current version stays.

## When a new version breaks

PurrNet checks a new version for 10 minutes. If it is broken, PurrNet makes the last version that worked live again and emails the project's owner. Fix the code and deploy again.

After those 10 minutes, a version that fails two checks in a row only sends the owner an email. PurrNet doesn't roll it back.

A function that refuses a player or fails for some of them doesn't count as broken.

## Block old versions

After you fix an exploit, nobody should go back to the version that had it. On the dashboard, open **Cloud code → Hosted versions** and set the **rollback floor**. No version older than that goes live again, whether you or PurrNet roll back.

## When two people deploy

Your deploy is refused with `deploy_replaced` if someone else deployed or rolled back since you last looked. The window shows what is live now, and you can deploy again.

## Next

* [Hosted by PurrNet](../hosted.md): deploy and read the logs.
* [Hosting limits & errors](limits.md): what each error code means.
