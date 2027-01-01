---
icon: rocket
description: Run your cloud functions on your own host, such as Fly.io, and deploy them from GitHub on every push.
---

# Deploy to your own host

Your functions can run on any host with a public HTTPS address. The templates for [C#](csharp/own-host.md) and [TypeScript](typescript.md) use Fly.io and deploy from GitHub on every push to `main`. If you'd rather not run a host, let [PurrNet host them](hosted.md).

## Set it up once

You do all of this on the dashboard, under **Cloud code**, and on your host:

1. On the **Signing keys** tab, create a key. You get an id (`fk_…`) and a secret (`fks_…`), which is shown once.
2. Give your host the key, then deploy the app there once:

   ```bash
   fly secrets set PURR_FUNCTION_KEYS=fk_...=fks_...
   ```

3. On the **Functions** tab, enter your **Endpoint**, such as `https://my-functions.fly.dev/purr`, and choose the key. Saving works once your host answers.
4. On the **Deploy from GitHub** tab, add your repository: its `owner/name`, its number (`gh api repos/<owner>/<name> --jq .id`) and the branch, such as `refs/heads/main`.
5. In your GitHub repository, add the variables `PURR_PROJECT_ID`, `PURR_SIGNING_KEY_ID` and `PURR_ENDPOINT_URL`, and the secret `FLY_API_TOKEN`.

## Deploy

Push to `main`. The template's workflow runs the tests, deploys your app and then tells PurrNet which functions it has:

```yaml
permissions:
  contents: read
  id-token: write

# …after the step that deploys your app
- uses: PurrNet/PurrServices/dotnet/deploy-functions@v1.6.0
  with:
    project-id: ${{ vars.PURR_PROJECT_ID }}
    endpoint-url: ${{ vars.PURR_ENDPOINT_URL }}
    signing-key-id: ${{ vars.PURR_SIGNING_KEY_ID }}
    # Only for TypeScript and JavaScript
    manifest-command: node src/main.ts --purr-manifest "$PURR_MANIFEST"
```

The template's workflow still names this action `PurrNet/deploy-functions@v1`. Change it to the line above.

If your app doesn't answer, the deploy fails and your players keep the old function list. Add `scope: staging` to deploy to another [scope](../README.md#scopes) than `production`.

## Good to know

* **You don't store a PurrNet key in GitHub.** GitHub proves to PurrNet which repository and branch the deploy comes from.
* **A pull request can't deploy.** Only jobs started by `push`, `workflow_dispatch`, `release` or `schedule` can.
* **Your host needs** a public address with HTTPS, on port 443 or one above 1024.

## Next

* [More about deploying](deploying/details.md): replace a signing key, move your endpoint and write your own deploy step.
* [Functions in C#](csharp.md) or [in TypeScript](typescript.md): what a function can do.
