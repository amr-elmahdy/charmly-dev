# Development Environment Setup

This guide documents the current Charmly development environment so it can be recreated if the setup is lost or moved to another device.

It describes the setup that is currently in use, not a proposed local-development workflow.

## 1. Repository and deployment model

- GitHub repository: `amr-elmahdy/charmly-dev`
- Production branch: `main`
- Development preview branch: `preview-test` (the current name; it may be renamed to `preview`)
- Cloudflare Worker: `charmly`
- Cloudflare Workers Builds is connected to the `charmly-dev` repository.

The `main` branch is the production branch. Development work must happen on the preview branch. Do not push experimental changes directly to `main`.

## 2. Cloudflare Workers Builds configuration

In the Cloudflare dashboard, open **Workers & Pages**, select the `charmly` Worker, and review its build configuration.

The current commands are:

| Setting | Command / value |
|---|---|
| Build command | `npm run build` |
| Production branch | `main` |
| Production deploy command | `npx wrangler deploy` |
| Preview deploy command | `npx wrangler preview` |

The Git integration builds the production branch for production deployments and non-production branches as previews. A push to the preview branch starts a new preview build automatically.

Do not run a manual production deployment while working on development changes.

## 3. Worker configuration

The repository's `wrangler.toml` contains:

```toml
name = "charmly"
main = "src/worker.js"
compatibility_date = "2024-01-01"

preview_urls = true

[previews]
```

The `preview_urls` setting enables Worker preview URLs. The `[previews]` section enables the current Workers Preview configuration.

Keep this configuration committed to the development branch and review it before changing the production branch.

## 4. Development preview URL

Cloudflare provides two different kinds of URLs:

- **Preview URL:** the stable URL for a branch preview. It always serves the latest successful deployment for that preview.
- **Deployment URL:** a unique URL for one specific deployment. It stays tied to that deployment and does not move to later builds.

Use the branch's **Preview URL** for day-to-day testing, and bookmark it. Do not use a per-deployment URL as the permanent development link.

After pushing a change, wait for the Cloudflare preview build to complete, then refresh the same Preview URL.

## 5. Working from Acode on Android

The current development workflow uses Acode and its terminal on Android.

The project build step is:

```sh
npm run build
```

This runs `scripts/build-icons.js`, which reads the source SVG files in `icons/` and generates `dist/icons.json`. The generated `dist/` directory is ignored by Git and is recreated during the Cloudflare build.

The current device environment has been observed as a 32-bit ARM Android/Linux environment. Cloudflare's `wrangler dev` local runtime depends on Workerd, which is not supported by this device environment. Therefore, local Worker execution with Wrangler is not part of the current workflow. Use Cloudflare's remote branch preview to test Worker behavior instead.

Do not treat a failed `wrangler dev` or local preview-runtime installation on this device as a project build failure.

## 6. Git workflow

Work on the development branch:

```sh
git switch preview-test
git status
```

After editing files in Acode, review the changes and commit them:

```sh
git status
git add <files-to-include>
git commit -m "type: describe the change"
git push
```

Use focused commits and the commit prefixes documented in `CONTRIBUTING.md` (for example, `feat`, `fix`, `docs`, `refactor`, and `chore`).

After the push:

1. Wait for the Cloudflare preview build to finish successfully.
2. Open the bookmarked branch Preview URL.
3. Test the changed behavior in the browser.

Never merge the development branch into `main` until the changes have been reviewed and are intentionally approved for production.

## 7. Recreating the setup

If the development environment needs to be recreated:

1. Clone or open `amr-elmahdy/charmly-dev`.
2. Confirm that `main` is the production branch and check out the current development preview branch.
3. Confirm that the Cloudflare `charmly` Worker is connected to the `charmly-dev` repository.
4. Reapply the Workers Builds commands and production-branch setting listed in Section 2.
5. Confirm that `wrangler.toml` contains the preview configuration shown in Section 3.
6. Push a harmless documentation change to the development branch to trigger a preview build.
7. Copy and bookmark the branch's stable **Preview URL** from the Cloudflare dashboard.
8. Confirm that the preview URL serves the latest successful build.

Cloudflare account-level settings, permissions, environment variables, secrets, and any bindings are managed in the Cloudflare dashboard. They are not recreated by this document alone; review the Worker settings and configure any required values for previews separately.

## Notes

- This document reflects the setup verified during the initial development-environment configuration.
- The development branch is currently named `preview-test`; update the branch name and commands in this guide if it is renamed.
- The production branch must remain separate from day-to-day development.
