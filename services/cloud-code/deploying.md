---
icon: rocket
---

# Deploying

This page is for functions on your own host; to have PurrNet run them, deploy from the Unity editor instead ([hosted by PurrNet](hosted.md)). A deploy does two things: it puts your code there, and it tells PurrNet Services which functions exist and where they answer. The templates do both from GitHub Actions on every push to `main`, without storing any PurrNet key in GitHub.

## Once, before the first deploy

1. **Make a signing key** on the dashboard (**Backend → Cloud code → Signing keys**), or with the admin key: `POST /api/admin/functions/signing-keys`. You get an id (`fk_...`) and a secret (`fks_...`), shown **once**.
2. **Give your host the secret**: `fly secrets set PURR_FUNCTION_KEYS=fk_...=fks_...`. The endpoint refuses to start without one, and refuses every request not signed with it.
3. **Trust your repository** (**Cloud code → Deploy from GitHub**): its `owner/name`, its numeric id (`gh api repos/<owner>/<name> --jq .id`) and the exact branch, e.g. `refs/heads/main`. Only that repository and branch may deploy; a pull request never can. The deploy job must be started by `push`, `workflow_dispatch`, `release` or `schedule`: jobs started by `pull_request_target`, `workflow_run` or `issue_comment` run on your branch too, but act on what someone outside the repository sent, so they are refused (403 `deploy_not_trusted`).
4. **Set the endpoint's address** on the dashboard: **Cloud code → Functions**, the **Endpoint** form: `https://<app>.fly.dev/purr`, and your signing key. Saving pings your endpoint, signed with that key, and saves only when it answers; the functions already deployed stay as they are. (Your [AI assistant](../ai-assistants.md) can do the same with `set_functions`, or the admin key with `PUT /api/admin/functions`.) A deploy cannot set or change it (see below), so do this once your host answers, and again whenever the address moves.
5. **Set the repository's variables**: `PURR_PROJECT_ID`, `PURR_SIGNING_KEY_ID`, `PURR_ENDPOINT_URL` (the same address as in step 4), and the secret `FLY_API_TOKEN`.

## What the workflow does

1. Builds and tests (C#: `Shared.Check` and the tests; TypeScript: types and tests).
2. Deploys the endpoint to Fly.
3. Runs the **deploy Action**: it asks your code for its list of functions (`--purr-manifest`), proves itself with GitHub's own short-lived token, and sends the list. PurrNet Services first sends your endpoint a signed ping and saves only if it answers, so a wrong URL or key fails the deploy, never your players.

```yaml
- uses: PurrNet/deploy-functions@v1
  with:
    project-id: ${{ vars.PURR_PROJECT_ID }}
    endpoint-url: ${{ vars.PURR_ENDPOINT_URL }}
    signing-key-id: ${{ vars.PURR_SIGNING_KEY_ID }}
    # TypeScript / JavaScript: how to list the functions (C# needs nothing here)
    manifest-command: node src/main.ts --purr-manifest "$PURR_MANIFEST"
```

A deploy replaces the function list of one scope (`scope:`, `production` by default). Deploy to `editor` or `staging` to try something without touching live players.

### The deploy token's audience

The workflow proves itself with a GitHub OIDC token, which GitHub makes for one **audience**. It must be the backend's public address, `https://backend.purrnet.dev` (your own backend's address if you run one), so a token made for one deployment is never taken by another. A token for any other audience is refused (401 `deploy_token_invalid`). If you write your own deploy step instead of the Action, ask GitHub for that audience (`ACTIONS_ID_TOKEN_REQUEST_URL` with `&audience=https://backend.purrnet.dev`), and give the job `permissions: id-token: write`.

### A deploy keeps the endpoint

A deploy changes your function list, never where calls go. A deploy naming another `endpoint.url` than the one set on the dashboard (or with the AI assistant or the admin key), or one to a scope with no endpoint set yet, is refused (403 `deploy_endpoint_changed`) and changes nothing. Where calls go decides who receives each player's call grant, so it is configuration only you set, not something a push to a branch can move. To move your endpoint: set the new address first (step 4), then deploy.

## Replacing a signing key

Make a new key, set both secrets on your host (`PURR_FUNCTION_KEYS=fk_old=fks_...,fk_new=fks_...`), deploy naming the new key, then remove the old one. A key in use cannot be removed.

## Hosting

The templates use Fly.io (`fly.toml`, a machine that sleeps when idle), but any host works: the endpoint needs https, a public address, and port 443 or one above 1024. PurrNet Services never follows a redirect from it and never calls a private address.
