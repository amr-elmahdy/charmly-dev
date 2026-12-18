# Charmly Development Environment

This document records the development workflow used by the primary maintainer and explains how to reproduce or adapt it. It is intentionally split into maintainer-specific details and general setup instructions.

> **Scope:** The Android/Acode/Alpine instructions below describe one particular maintainer environment. They are not requirements of Charmly itself. Contributors using a desktop or another supported environment can use their normal editor and terminal, while keeping the same Git branch and Cloudflare deployment rules.

## 1. Project and branch model

| Item | Value |
|---|---|
| GitHub repository | `amr-elmahdy/charmly-dev` |
| Production branch | `main` |
| Development branch | `preview` |
| Cloudflare Worker | `charmly` |
| Build tool | Cloudflare Workers Builds |
| Build command | `npm run build` |

The `main` branch is reserved for production. All normal development and experiments belong on `preview`. Do not push development work directly to `main`, and do not run a production deployment from the development environment.

The public-facing Charmly project/repository and its production Worker are separate from this development repository. Keep development changes inside `charmly-dev`.

## 2. Maintainer-specific environment

The current primary maintainer works from an Android tablet rather than a conventional desktop development workstation.

| Component | Current maintainer setup |
|---|---|
| Editor | Acode on Android |
| Terminal environment | Alpine Linux shell used alongside Acode |
| Alpine version observed | 3.21.10 |
| Kernel/device architecture reported | `armv8l` |
| Node process architecture | `arm` |
| Userspace word size | 32-bit |
| Node.js observed | `v22.23.5` |
| npm observed | `10.9.1` |
| Wrangler resolved by the lockfile | `4.164.0` |

These are observations of the maintainer's current setup, not pinned project-wide requirements. The checked-in `package-lock.json` specifies Wrangler's Node.js engine requirement as `>=22.12.0`. The observed Node.js version satisfies it.

Acode is the code editor. The Alpine shell is the command-line environment used for Git and Node.js commands. Installing Acode itself and creating/provisioning the terminal environment are separate Android setup steps; the commands in this guide prepare an already-running Alpine shell.

## 3. Why this device uses Cloudflare Preview instead of local Worker execution

The maintainer's shell is a 32-bit ARM Linux userspace. The Workerd runtime packages represented in the current dependency lockfile include Linux x64 and Linux ARM64 binaries, but not a Linux ARM 32-bit binary.

As a result, the current device can run the project's Node-based build script, but it cannot run the Workerd runtime required by the normal local `wrangler dev` workflow. This is an environment limitation, not evidence that the application build is broken.

The maintainer workflow is therefore:

1. Edit files in Acode.
2. Run the local build check with `npm run build`.
3. Commit and push to `preview`.
4. Let Cloudflare Workers Builds build and deploy the branch preview.
5. Test the running Worker through its Cloudflare Preview URL.

Do not attempt to solve this limitation by repeatedly reinstalling Workerd or deleting `node_modules`. Use a supported 64-bit development machine if local Worker emulation is required.

## 4. Prepare a fresh Alpine terminal environment

The following commands assume an Alpine Linux shell is already available. They do not install the Acode Android app or create the Alpine environment itself.

### 4.1 Install command-line tools

Run inside the Alpine shell:

```sh
apk update
apk add --no-cache git nodejs npm ca-certificates curl
```

Check the installed tools:

```sh
git --version
node --version
npm --version
node -p "process.arch"
getconf LONG_BIT
```

Use Node.js `22.12.0` or later. The maintainer's previously tested versions were Node.js `22.23.5` and npm `10.9.1`. If the Alpine repository for a newly created environment provides an older Node.js release, update the runtime before installing the project dependencies.

The reported architecture is useful when diagnosing native-package compatibility. A 64-bit ARM kernel does not necessarily mean the installed Linux userspace or Node process is 64-bit.

### 4.2 Configure Git identity

Only needed once per terminal environment. Replace the sample values with the contributor's own Git identity:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

GitHub authentication is also required for private repository access and pushing commits. Use an authenticated Git client or HTTPS credential flow. Never put a personal access token directly into a remote URL, a committed file, or a shell command that may be saved in terminal history.

### 4.3 Clone the development branch

The maintainer's Acode-accessible working directory has been `/public`. Use another directory if the local terminal is configured differently.

```sh
cd /public
git clone --branch preview --single-branch https://github.com/amr-elmahdy/charmly-dev.git
cd charmly-dev
```

If `/public/charmly-dev` already exists, do not clone over it. Inspect the existing directory and its Git status first, or choose a separate destination.

### 4.4 Install dependencies and run the build check

The repository includes `package-lock.json`, so use `npm ci` for a clean, lockfile-based installation:

```sh
npm ci
npm run build
ls -lh dist/icons.json
git status --short --branch
```

The `build` script runs `scripts/build-icons.js`. It reads the source SVG files from `icons/` and generates `dist/icons.json`. The generated `dist/` directory is ignored by Git and is recreated during deployment.

A successful `npm run build` verifies the icon-generation step. It does **not** execute the Worker or replace browser testing against the remote Preview deployment.

## 5. Cloudflare Workers Builds configuration

The Cloudflare `charmly` Worker is connected to the `amr-elmahdy/charmly-dev` GitHub repository.

The current Workers Builds settings are:

| Setting | Value |
|---|---|
| Production branch | `main` |
| Build command | `npm run build` |
| Production deploy command | `npx wrangler deploy` |
| Preview deploy command | `npx wrangler preview` |

The Git integration handles deployments. A push to `main` follows the production deployment path. A push to `preview` triggers a branch Preview build.

Do not run `npx wrangler deploy` from the development workflow. That is the production deployment command. The maintainer should push to `preview` and let the configured Git integration deploy the branch preview.

### Worker configuration

The development branch currently contains:

```toml
name = "charmly"
main = "src/worker.js"
compatibility_date = "2024-01-01"

preview_urls = true

[previews]
```

Keep the preview URL configuration on the development branch. Review any proposed changes to `wrangler.toml` before they are copied to production.

### Preview URL versus Deployment URL

Cloudflare exposes two different URL types:

- **Branch Preview URL:** the stable URL associated with a branch preview. It serves the latest successful deployment for that branch and is the normal link to bookmark for ongoing testing.
- **Deployment URL:** a unique URL for one specific deployment. It remains tied to that individual deployment and does not automatically move to later builds.

Use the `preview` branch's **Preview URL** for regular testing. Do not treat a one-off Deployment URL as the permanent development address.

After each push, check the Cloudflare build result. Once the Preview deployment succeeds, refresh the same branch Preview URL to test the latest version. The exact URL is account/deployment-specific and should be copied from the Cloudflare dashboard rather than hard-coded in this document.

## 6. Day-to-day development workflow

Start each session by confirming the repository, branch, and working tree:

```sh
cd /public/charmly-dev
git fetch origin
git switch preview
git status --short --branch
```

Before committing, run the build and inspect the changes:

```sh
npm run build
git diff --check
git status --short
git diff
```

Stage only the files that belong to the change. Replace the example paths with the actual files you edited:

```sh
git add path/to/file
git commit -m "type: describe the change"
git push origin preview
```

Use focused commits with the prefixes described in `CONTRIBUTING.md`, such as `feat`, `fix`, `docs`, `refactor`, and `chore`.

After pushing:

1. Open the Cloudflare Workers Builds page for the `charmly` Worker.
2. Confirm that the `preview` branch build completed successfully.
3. Open the branch's stable Preview URL.
4. Test the changed behavior in a browser.
5. Check the build logs if the deployment failed. A successful local icon build alone does not prove that the remote Worker deployment succeeded.

### Commands not used in this maintainer workflow

- `npx wrangler dev`: requires the local Workerd runtime, which is not available for the maintainer's current 32-bit ARM Linux environment.
- `npm run dev`: invokes `wrangler dev --live-reload` and has the same local runtime limitation.
- `npm run preview`: the current package script uploads a Wrangler version using a preview alias. It is not the same as the branch-based Preview deployment configured in Cloudflare Workers Builds. Do not use it as a substitute for pushing to `preview`.

These commands may be useful in a different supported development environment, but they are not part of the maintainer's current Android workflow.

## 7. Moving an existing local checkout from `preview-test` to `preview`

The remote `preview` branch is the new development branch. If an existing local clone still has `preview-test`, first check for uncommitted work:

```sh
cd /public/charmly-dev
git status --short --branch
git fetch origin
```

Do not switch branches or delete anything while uncommitted changes are present unless those changes have been safely committed or backed up. Once the working tree is clean, create a local tracking branch for the new remote branch:

```sh
git switch --track -c preview origin/preview
```

Confirm that the new branch contains the expected files and that pushes go to `origin/preview`. The old remote branch `preview-test` can then be removed:

```sh
git push origin --delete preview-test
```

Delete the old local branch only after confirming that it has no unmerged work you need:

```sh
git branch -d preview-test
```

After the old branch is removed, use only `preview` for development and update any saved branch-specific Preview URL. The branch Preview URL for `preview-test` and the new `preview` branch may be different.

## 8. Recreating the Cloudflare side

To reproduce the remote deployment setup:

1. Connect the Cloudflare `charmly` Worker to `amr-elmahdy/charmly-dev` using Workers Builds.
2. Set `main` as the production branch.
3. Set the build command to `npm run build`.
4. Set the production deploy command to `npx wrangler deploy`.
5. Set the preview deploy command to `npx wrangler preview`.
6. Confirm that `wrangler.toml` on the development branch contains the preview URL settings shown above.
7. Push a harmless documentation change to `preview` and confirm that a branch Preview build is triggered.
8. Copy and bookmark the stable Preview URL shown by Cloudflare for the `preview` branch.

Cloudflare account-level variables, secrets, bindings, permissions, and other dashboard settings are not stored in this file or recreated by Git. Review the Worker configuration and add any required values for the Preview environment separately. Never commit secrets to the repository.

## 9. Adapting this guide for another developer

The Android/Acode/Alpine details are specific to the current maintainer. Another contributor can use VS Code, another editor, Windows, macOS, or a supported Linux environment instead.

The portable requirements are:

- Git and authenticated access to the repository.
- Node.js `22.12.0` or newer, matching the Wrangler version in the lockfile.
- npm, with `npm ci` used to install the locked dependencies.
- Access to the Cloudflare dashboard if the contributor needs to inspect deployment configuration or Preview URLs.

On a system with a supported Workerd binary, a contributor may also test the Worker locally with Wrangler. That is an optional capability of the contributor's machine, not a prerequisite for the maintainer's remote Preview workflow.

When the project dependencies, deployment commands, branch names, or maintainer device environment change, update this document so it remains a reliable record of the actual setup.
