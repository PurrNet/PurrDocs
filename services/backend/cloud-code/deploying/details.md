---
description: Replace a signing key, move the address of your cloud functions and write your own deploy step without the GitHub Action.
---

# More about deploying

For functions on [your own host](../deploying.md), after the first setup.

## Replace a signing key

Your host can know two keys, so no call fails while you switch:

1. Create a new key on the **Signing keys** tab.
2. Give your host both: `PURR_FUNCTION_KEYS=fk_old=fks_...,fk_new=fks_...`
3. Change `PURR_SIGNING_KEY_ID` in GitHub to the new one and deploy.
4. Remove the old key. A key that is still in use can't be removed.

## Move your endpoint

Enter the new address on the **Functions** tab first, then change `PURR_ENDPOINT_URL` in GitHub and deploy.

A deploy only changes the list of functions, never where calls are sent. If it names another address than the one on the dashboard, or the scope has none, it is refused with `deploy_endpoint_changed`.

## Write your own deploy step

Without the Action, ask GitHub for an OIDC token yourself. Its audience has to be the address of the backend, `https://backend.purrnet.dev`:

```bash
curl -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
  "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://backend.purrnet.dev"
```

The job needs `permissions: id-token: write`. A token for another audience is refused with `deploy_token_invalid`. If you [host the backend yourself](../../self-hosting.md), use its address instead.

## When a deploy is refused

| Code | |
| --- | --- |
| `deploy_not_trusted` | The repository or branch isn't on the **Deploy from GitHub** tab, or the job was started by something that isn't allowed, such as `pull_request_target`, `workflow_run` or `issue_comment` |
| `deploy_token_invalid` | GitHub's token is for another audience, or too old |
| `deploy_endpoint_changed` | The address isn't the one on the dashboard |

## Set it up without the dashboard

Your admin key can do the same: `POST /api/admin/functions/signing-keys` for a key and `PUT /api/admin/functions` for the endpoint. An [AI assistant](../../ai-assistants.md) can set the endpoint with `set_functions`.
