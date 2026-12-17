# Shared GitHub Actions Workflows

Reusable GitHub Actions workflows for the OSS projects under [@scottoffen](https://github.com/scottoffen). The workflows are grouped by ecosystem: .NET, Docusaurus, PHP, and WordPress, plus a group for general repository hygiene.

GitHub requires a personal-account reusable workflow to be public if any caller repo is public, so this repository is public. Public visibility does not expose secrets. Secrets are referenced from the calling repo's settings, not from this one.

## Contents

- [Overview](#overview)
- [Using the Workflows](#using-the-workflows)
  - [Calling a Workflow](#calling-a-workflow)
  - [Responsibilities of the Caller](#responsibilities-of-the-caller)
  - [Required Status Checks](#required-status-checks)
- [.NET Workflows](#net-workflows)
  - [Build and Publish](#build-and-publish)
  - [Cleanup Packages](#cleanup-packages)
  - [.NET Secrets](#net-secrets)
  - [NuGet Push](#nuget-push)
  - [.NET Setup](#net-setup)
- [Docusaurus Workflows](#docusaurus-workflows)
  - [Docusaurus Deploy](#docusaurus-deploy)
- [PHP Workflows](#php-workflows)
  - [PHP Tests](#php-tests)
  - [PHP Release](#php-release)
- [WordPress Workflows](#wordpress-workflows)
  - [WordPress Packaging Script](#wordpress-packaging-script)
  - [WordPress Release](#wordpress-release)
  - [WordPress Validate](#wordpress-validate)
- [Repository Hygiene Workflows](#repository-hygiene-workflows)
  - [Stale](#stale)
- [License](#license)

---

## Overview

| Category | Name | File | Purpose |
|---|---|---|---|
| .NET | [Build and Publish](#build-and-publish) | `.github/workflows/dotnet-build-and-publish.yml` | Restore, build (which also packs), test, and optionally push to GitHub Packages. Can upload the packages as an artifact for the [NuGet Push](#nuget-push) action, which pushes to NuGet.org, tags, and creates a GitHub Release. |
| .NET | [Cleanup Packages](#cleanup-packages) | `.github/workflows/dotnet-cleanup-packages.yml` | Delete prerelease versions from GitHub Packages, either all of them or those older than N days. Does not delete release versions. |
| .NET | [NuGet Push](#nuget-push) | `.github/actions/nuget-push/action.yml` | Composite action that pushes the packages from Build and Publish to NuGet.org with trusted publishing, then creates a git tag and a GitHub Release. |
| Docusaurus | [Docusaurus Deploy](#docusaurus-deploy) | `.github/workflows/docusaurus-deploy-pages.yml` | Build a Docusaurus site and deploy it to GitHub Pages. |
| PHP | [PHP Tests](#php-tests) | `.github/workflows/php-tests.yml` | Run a PHP package's tests with Composer on a matrix of PHP versions. |
| PHP | [PHP Release](#php-release) | `.github/workflows/php-release.yml` | Check the version, run the PHP tests on the exact commit, then create the tag and the GitHub Release for a package published on Packagist. |
| WordPress | [WordPress Packaging Script](#wordpress-packaging-script) | `scripts/wordpress-package.ps1` | PowerShell script that validates every theme and plugin under `src/`, builds an installable zip for each one, and runs Composer first for a package that has a `composer.json`. It can write a given version into each package's `Version` header inside the zip. It runs the same way locally and in CI. |
| WordPress | [WordPress Release](#wordpress-release) | `.github/workflows/wordpress-release.yml` | Run the tests, package every theme and plugin under `src/` with a new version, and create a draft GitHub Release with the zips attached. The workflow is run by hand. The version is a major, minor, or patch bump of the highest stable version among the tags and releases, or a custom value. |
| WordPress | [WordPress Validate](#wordpress-validate) | `.github/workflows/wordpress-validate.yml` | Build every theme and plugin under `src/` with the packaging script, without creating a release, so the build is checked on pull requests before a change is merged. |
| Repository hygiene | [Stale](#stale) | `.github/workflows/stale.yml` | Mark and close stale issues and pull requests on a schedule. |

The `examples/` directory contains ready-to-copy caller templates for each workflow. The `scripts/` directory contains the scripts that the workflows rely on. When a workflow expects a script to exist in each consuming repo, the copy here is the template to start from. The section for each workflow describes the scripts it needs.

---

## Using the Workflows

### Calling a Workflow

Every workflow is called from a small caller workflow in the consuming repo. The general procedure is the same for all of them and consists of the following steps:

1. Copy the matching file from `examples/` to `.github/workflows/` in the consuming repo.
2. Edit the inputs that differ from the defaults.
3. Add any secrets the workflow requires.

Each category section below lists the specifics under its Setup heading.

A caller references a workflow by repository, path, and ref, as in the following example:

```yaml
jobs:
  example:
    uses: scottoffen/workflows/.github/workflows/<file>@main
```

A composite action is called as a step in a job of the caller's own workflow, not as a job. The path ends at the folder that contains `action.yml`, as in `uses: scottoffen/workflows/.github/actions/nuget-push@main`. See [NuGet Push](#nuget-push).

Callers track `main`, so a change merged to this repository applies to every consumer on its next run. The `lint.yml` workflow in this repository runs actionlint on every pull request to catch mistakes before they reach `main`.

### Responsibilities of the Caller

A reusable workflow cannot define everything about how it runs. The caller is responsible for the following:

- The caller defines the triggers. A reusable workflow has no triggers of its own, so the caller defines the events, schedules, and `workflow_dispatch` form fields, and passes the values in as inputs.
- The caller sets the concurrency. The Pages deployment model fixes `concurrency` for the Docusaurus deploy, so the caller sets it for every other workflow where it matters. See [Docusaurus Deploy](#docusaurus-deploy).
- The caller grants the permissions. A reusable workflow cannot grant itself more access than the job that calls it, so where a workflow requires specific permissions, the example caller grants them.
- The caller passes the secrets. The .NET examples use `secrets: inherit`.

### Required Status Checks

A required status check is a check that must pass before a pull request can be merged. A branch protection rule lists the checks it requires by name, and each name must match exactly.

When a workflow runs on a pull request, GitHub lists every job as a check named in the form `<caller job key> / <job name>`. The first part is the key of the job in the caller's workflow file. The second part is the `name` of the job inside the reusable workflow. For example, the `tests` job in a PHP package's caller runs the PHP tests workflow, and it produces checks named `tests / PHP 8.1`, `tests / PHP 8.2`, and so on. A branch protection rule must use these full names.

Renaming the key of the caller's job changes the names of its checks. The rule then requires a check name that never appears, so pull requests cannot be merged until the rule is updated.

A workflow trigger can include a path filter, such as running only when files under `src/` change. When a pull request does not touch those paths, the workflow does not run, so its checks never appear. If one of those checks is required, it stays pending indefinitely, and the pull request cannot be merged. For this reason, the callers for the build and test workflows have no path filter, and their checks run on every pull request. The .NET build workflow still avoids unnecessary builds by deciding inside the workflow whether to do the work. See [Preflight and Branch Protection](#preflight-and-branch-protection).

---

## .NET Workflows

Two workflows and one action cover the .NET build, publish, and cleanup cycle: [Build and Publish](#build-and-publish), [Cleanup Packages](#cleanup-packages), and the [NuGet Push](#nuget-push) action. The workflows use secrets, described in [.NET Secrets](#net-secrets). The [.NET Setup](#net-setup) section is the procedure for wiring up a new repo.

### Build and Publish

Restores, builds, and tests a solution. Packages are generated by the build, as described under [Requirements in the Consuming Repo](#requirements-in-the-consuming-repo). It can push the resulting packages to GitHub Packages, and it can upload them as an artifact for the [NuGet Push](#nuget-push) action. The workflow does not push to NuGet.org itself. The reason is described under [Caller Job Requirement](#caller-job-requirement).

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `solution-path` | string | (required) | Path to the `.sln` file. |
| `dotnet-version` | string | `10.0.x` | SDK version for `actions/setup-dotnet`. |
| `runs-on` | string | `ubuntu-latest` | Runner label for the build job. Override for `windows-latest`, `macos-latest`, or a self-hosted label. The job pins `shell: bash` for its run steps regardless, since the scripts use bash-only syntax. Both Windows and macOS GitHub-hosted images ship bash. |
| `check-paths` | boolean | `false` | Run the preflight gate and only build when relevant files changed. Set to `true` for PR builds. Leave `false` for push and manual runs. |
| `include-paths` | string | `src/**` | Multi-line glob list of paths that count as relevant changes. |
| `ignore-paths` | string | `**/*.md` | Multi-line glob list of paths to ignore even if they match `include-paths`. |
| `artifacts-search-root` | string | `src` | Directory under which to find produced `.nupkg` and `.snupkg` files. |
| `test-filter` | string | `Category!=Integration` | Value passed to `dotnet test --filter`. Leave empty to run all tests. |
| `push-github` | boolean | `false` | Push the built packages to GitHub Packages. |
| `upload-packages` | boolean | `false` | Upload the built packages as the `nuget-packages` artifact, which expires after one day. A later job in the caller uses the [NuGet Push](#nuget-push) action to push the artifact to NuGet.org. |
| `environment` | string | `''` | Name of the GitHub environment that the build job runs in. Any protection rules configured on the environment also apply, and the secrets stored in the environment are available to the job. For example, if the environment requires reviewers, the run waits for approval in the Actions UI before the job starts. Leave empty to run without an environment, in which case secrets are read from the repository secrets. See [.NET Secrets](#net-secrets). |
| `verify-format` | boolean | `false` | Run `dotnet format --verify-no-changes` as a gate before build. Opt-in: enabling it on a codebase that has never been formatted fails every PR until `dotnet format` is run locally and the result committed. |
| `upload-coverage` | boolean | `false` | Collect coverage during `dotnet test` and upload to Codecov. Requires a one-time Codecov signup for the consuming repo. Public repos can upload tokenless. Private repos require `CODECOV_TOKEN`. |

#### Requirements in the Consuming Repo

The consuming repo must meet the following requirements:

- The repo must have a solution file at the path given by the `solution-path` input.
- Each project that produces a package must set `GeneratePackageOnBuild` to `true`, either in the project file or in a `Directory.Build.props` file. The workflow does not run `dotnet pack`, so a project without this setting produces no package. When `push-github` or `upload-packages` is true and no package is found, the Stage packages step fails.
- [Nerdbank.GitVersioning](https://github.com/dotnet/Nerdbank.GitVersioning) must be set up so that package versions are computed during the build. The projects that produce packages must reference the Nerdbank.GitVersioning package, either in each project file or in a `Directory.Build.props` file, and a `version.json` file must exist in the repo. When the [NuGet Push](#nuget-push) action tags a release, it runs `nbgv get-version` from the directory given by its `artifacts-search-root` input. That command looks for `version.json` in that directory and in each directory above it, so the file can live at the solution root, in the source directory, or anywhere in between.
- A test discriminator is optional and is required only when some tests should be excluded from the CI run. The default `test-filter` is `Category!=Integration`. Leave `test-filter` empty to run all tests.

#### Preflight and Branch Protection

Branch protection on `main` requires a `build` status check. The build workflow has no path filter on its trigger, so it runs on every PR, which satisfies branch protection. Inside the workflow, a preflight job decides whether the build job actually runs. When the preflight reports that the build should not run, the build job is skipped, and a skipped job reports as success to branch protection. This allows documentation-only PRs to pass without rebuilding.

The following two details apply:

- The required status check name comes from the **caller's** job name, not from anything inside the reusable workflow. The example caller names the job `build`. Renaming it means updating the branch protection rule.
- The `include-paths` and `ignore-paths` inputs are passed to [scottoffen/should-run](https://github.com/scottoffen/should-run), which defines the glob syntax they accept.

### Cleanup Packages

Deletes prerelease versions of NuGet packages from GitHub Packages. Release versions (no `-` segment in the SemVer string) are never deleted, regardless of mode.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `package-names` | string | (required) | Multi-line list of NuGet package IDs to delete prerelease versions from, one per line. |
| `mode` | string | (required) | `prerelease-only` deletes every prerelease version. `older-than-days` deletes prereleases older than `days` days. |
| `days` | number | `30` | Only used when `mode` is `older-than-days`. Prerelease versions created more than this many days ago are deleted, and newer ones are kept. Ignored when `mode` is `prerelease-only`. |
| `dry-run` | boolean | `true` | List what would be deleted without actually deleting. |
| `environment` | string | `''` | Name of the GitHub environment that the cleanup job runs in, such as `package-cleanup`. The job reads `PACKAGES_DELETE_TOKEN` from the secrets stored in that environment. Any protection rules configured on the environment also apply. For example, if the environment requires reviewers, the run waits for approval in the Actions UI before the job starts. Leave empty to run without an environment, in which case the token is read from the repository secrets. See [.NET Secrets](#net-secrets). |

### .NET Secrets

The .NET workflows use the secrets below. `GITHUB_TOKEN` is provisioned automatically. The others are set on each consuming repo.

#### Secret Reference

| Secret | Required for | Setup needed |
|---|---|---|
| `GITHUB_TOKEN` | GitHub Packages push, tagging, releases | None. Auto-provisioned by Actions on every run. |
| `PACKAGES_DELETE_TOKEN` | Cleanup Packages | Set per repo. The default `GITHUB_TOKEN` cannot delete user-scoped package versions, so this must be a PAT with the `delete:packages` scope. |
| `CODECOV_TOKEN` | Coverage upload | Optional for public repos, since Codecov accepts tokenless uploads, but recommended to avoid rate limits. Required for private repos. Only relevant when `upload-coverage: true`. |

Pushing to NuGet.org does not use a secret. See [NuGet Push](#nuget-push).

The example callers use `secrets: inherit`, which forwards every secret defined on the calling repo. An explicit `secrets:` block scopes the forwarded secrets more tightly.

#### Where to Put Secrets

On a personal GitHub account, two storage locations are available for Actions secrets: **repository secrets** and **environment secrets**. There is no account-level shared store for Actions. That is an organization feature. Each consuming repo needs its own copy of each secret either way.

Environment secrets add gates designed for teams, such as approval reviewers, branch restrictions, and wait timers. A single maintainer gains nothing from those gates, and each publish takes extra steps, so repository secrets are the default for a solo maintainer. The team approach is documented below for repos where more than one person can trigger publishes. The `nuget-org` environment is separate from that choice. It stores no secret, and every repo that pushes to NuGet.org uses it, as described under [NuGet Environment](#nuget-environment).

#### Repository Secrets

Add the secrets to each consuming repo with the following steps:

1. Open the repo on GitHub and go to **Settings → Secrets and variables → Actions**.
2. Click **New repository secret**.
3. Enter the secret name (for example `PACKAGES_DELETE_TOKEN`) and its value, then click **Add secret**.
4. Repeat for each secret the repo needs.

> [!NOTE]
> The same secrets can be set with the GitHub CLI. The CLI prompts for each value, or the value can be piped in.
>
> ```bash
> gh secret set PACKAGES_DELETE_TOKEN --repo scottoffen/<repo>
> ```

#### NuGet Environment

The `nuget` job in `publish.yml` runs in the `nuget-org` environment. This applies to every repo that pushes to NuGet.org, including repos with a single maintainer. The environment stores no secret, because trusted publishing does not use one. Its deployment branches setting limits the job to `main`, so a branch that contains an edited copy of `publish.yml` cannot run the job and get a NuGet API key. The Environment value in the nuget.org policy must be `nuget-org`. See [NuGet Push](#nuget-push).

Set up the environment for each repo with the following steps:

1. In **Settings → Environments → New environment**, create `nuget-org`.
2. Set **Deployment branches and tags** to **Selected branches and tags**, and add `main`.
3. When more than one person can trigger publishes, also add required reviewers (at least one maintainer). The run then waits for approval in the Actions UI before the `nuget` job starts.

#### Environment Secrets

When more than one person can trigger publishes, environment-scoped secrets add approval and branch restrictions. The `package-cleanup` environment applies its protection rules to the job that deletes package versions, and the `PACKAGES_DELETE_TOKEN` secret is stored in it.

Setup for each repo consists of the following steps:

1. In **Settings → Environments → New environment**, create `package-cleanup`.
2. Configure protection rules: required reviewers (at least one maintainer) and "Deployment branches" set to `main` only.
3. Add the cleanup token to the `package-cleanup` environment rather than the repo: **Settings → Environments → package-cleanup → Add secret**, named `PACKAGES_DELETE_TOKEN`.

> [!NOTE]
> The secret in step 3 can also be added with the GitHub CLI.
>
> ```bash
> gh secret set PACKAGES_DELETE_TOKEN --repo scottoffen/<repo> --env package-cleanup
> ```

A job must declare which environment it deploys to for the environment's protection rules and secrets to apply. The cleanup workflow accepts an optional `environment` input for this, which is set in the caller. The NuGet push runs in a job in the caller, so that job sets `environment:` itself, as in the following example:

```yaml
# in publish.yml
jobs:
  nuget:
    needs: publish
    runs-on: ubuntu-latest
    environment: nuget-org
    permissions:
      contents: write
      id-token: write
    steps:
      - uses: scottoffen/workflows/.github/actions/nuget-push@main
        with:
          nuget-user: your-nuget-username
```

When the job is ready to start, GitHub pauses the run and waits for a reviewer to approve it in the Actions UI. The environment applies to the whole job, so approval is required before any step of that job runs. For the `nuget` job, that is before the login and the push. After approval, the job runs, and any secrets stored in the environment are available to it.

Leave `environment:` unset on the PR build caller. PR builds do not push to NuGet, so they do not require a gate.

#### Environment Secret Limits

Environment secrets have the following limits:

- They are not encrypted differently from repository secrets.
- They are not shared across repos. Each repo still needs its own copy.
- They are not invisible to the workflow once the gate passes. After approval, the secret is a normal environment variable.
- They do not protect against a malicious workflow change merged to `main`. Once a malicious workflow is on the allowed branch, an environment gate only delays it until someone approves.

An environment gate blocks workflow runs on unapproved branches, and runs triggered by unapproved users, from using the secret at all. It also creates a deliberate moment to notice something wrong before the push happens.

### NuGet Push

The NuGet Push composite action (`.github/actions/nuget-push/action.yml`) pushes the packages built by [Build and Publish](#build-and-publish) to NuGet.org, then creates a git tag and a GitHub Release. It uses [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing), so no NuGet API key is stored in the consuming repo.

The caller's `publish.yml` has two jobs. The first calls the build workflow with `upload-packages: true`, which uploads the packages as the `nuget-packages` artifact. The second job runs after the first and uses this action. The [example caller](examples/publish.yml) shows both jobs. The action performs the following steps in order:

1. Checks out the repo with full history and sets up the .NET SDK.
2. Downloads the `nuget-packages` artifact.
3. Runs `NuGet/login@v1`, which exchanges the job's GitHub OIDC token for a short-lived API key. Each key is valid for one hour and can be requested once per OIDC token.
4. Pushes each package with `dotnet nuget push --skip-duplicate`.
5. Installs `nbgv`, reads the package version, creates the `v<version>` tag, and creates a GitHub Release with generated notes.

When the push fails, the action stops, so no tag or release is created for a version that is not on NuGet.org.

#### Inputs

| Input | Default | Description |
|---|---|---|
| `nuget-user` | (required) | The nuget.org username of the person who created the trusted publishing policy. This is the username, not the email address, and not the organization that owns the policy. |
| `artifacts-search-root` | `src` | The directory that `nbgv get-version` runs in. Use the same value that the build workflow uses. |
| `dotnet-version` | `10.0.x` | SDK version for `actions/setup-dotnet`. |
| `github-token` | `github.token` | The token used to push the tag and create the release. |

#### Requirements

The job that uses the action has the following requirements:

- The job must grant `id-token: write` and `contents: write`. The OIDC token requires the first, and pushing the tag and creating the release require the second.
- The job must run after a job that called the build workflow with `upload-packages: true`. The action downloads the artifact that the earlier job uploaded in the same workflow run.
- A trusted publishing policy for the repo must exist on nuget.org. The action does not create it. See [Create the Policy](#create-the-policy).

#### Caller Job Requirement

nuget.org matches a trusted publishing policy against the `job_workflow_ref` claim in the job's OIDC token. The claim contains the path of the workflow file that the job runs, and nuget.org requires it to start with the repository named in the policy. A job in a reusable workflow in `scottoffen/workflows` has that repository in the claim, so nuget.org responds with 401 Unauthorized when the policy names the consuming repo.

The steps of a composite action run inside the job that uses it. The claim then contains the consuming repo's own workflow file, and a policy for the consuming repo matches. For this reason, the build workflow uploads the packages and does not push them.

#### Create the Policy

Create the policy on nuget.org with the following steps:

1. Sign in to nuget.org, click your username, and click **Trusted Publishing**.
2. Add a new policy for the account or organization that owns the packages.
3. Enter the values described in the following table, then save the policy.

| Field | Value |
|---|---|
| Repository Owner | The user or organization that owns the consuming GitHub repo. For `https://github.com/scottoffen/example`, this is `scottoffen`. |
| Repository | The name of the consuming GitHub repo, such as `example`. |
| Workflow File | The file name of the workflow that contains the job that uses the action, without the folder path, such as `publish.yml`. |
| Environment | The value of `environment:` on that job. The example caller sets `nuget-org`. Leave empty when the job does not set `environment:`. |

The field values are not case-sensitive.

For a private repo, a new policy is active for seven days. A successful publish within that window makes the policy permanently active. When no publish happens, the policy becomes inactive, and the seven-day window can be restarted from the Trusted Publishing page.

### .NET Setup

This procedure assumes the repo already exists on GitHub with source code and a solution file, and that it meets the requirements listed under [Requirements in the Consuming Repo](#requirements-in-the-consuming-repo). Substitute the new repo name for `<repo>` throughout. Repos that do not publish documentation or use the stale workflow can skip those setups. See [Docusaurus Deploy](#docusaurus-deploy) and [Stale](#stale).

#### 1. Copy the Caller Templates

Copy `pr-build.yml`, `publish.yml`, and `cleanup.yml` from the `examples/` directory of this repository into `.github/workflows/` in the consuming repo. Create the directory if it does not exist.

> [!NOTE]
> The same can be done from the command line, using a local clone of this repository.
>
> ```bash
> gh repo clone scottoffen/<repo>
> cd <repo>
> mkdir -p .github/workflows
>
> # from a local clone of scottoffen/workflows
> cp /path/to/workflows/examples/{pr-build,publish,cleanup}.yml .github/workflows/
> ```

#### 2. Edit the Inputs

Open each copied workflow and update the project-specific values. Most edits are in `pr-build.yml` and `publish.yml`. `cleanup.yml` usually needs one change.

- `pr-build.yml` and `publish.yml`: set `solution-path` (for example `src/<repo>.sln`). Adjust `include-paths`, `ignore-paths`, and `paths:` if the source tree differs from `src/`.
- `publish.yml`: replace `your-nuget-username` in `nuget-user` with the nuget.org username of the person who creates the trusted publishing policy.
- `cleanup.yml`: replace the `package-names` block with the NuGet IDs the repo ships.

#### 3. Configure Credentials

Create a `nuget-org` environment in the repo and limit its deployment branches to `main`, as described under [NuGet Environment](#nuget-environment). The `nuget` job in `publish.yml` runs in this environment. Then create a trusted publishing policy on nuget.org for the repo, as described under [Create the Policy](#create-the-policy), with `nuget-org` as the Environment value.

Add `PACKAGES_DELETE_TOKEN` as a repository secret. The steps, including the CLI command, are described under [Repository Secrets](#repository-secrets).

`GITHUB_TOKEN` is provisioned automatically, so it requires no setup. See [.NET Secrets](#net-secrets) for environment-scoped alternatives.

#### 4. Commit and Push

Commit the new workflow files and push them to `main`.

> [!NOTE]
> From a local clone, the commands are as follows.
>
> ```bash
> git add .github/workflows/
> git commit -m "Add CI workflows"
> git push
> ```

#### 5. Verify

1. Open a throwaway PR with any small change under `src/` and confirm the `build` check runs and passes.
2. Merge to `main` and confirm the publish workflow pushes the branch package to GitHub Packages.

The first NuGet.org publish is manual: **Actions → Publish → Run workflow → push to NuGet.org: true**.

#### 6. Set Branch Protection (Optional)

Branch protection is optional. Set it up only after the workflows have run at least once, so that the check names exist and can be selected exactly as they appear. Set up branch protection for `main` with the following steps:

1. In the consuming repo, go to **Settings → Branches** and add a branch protection rule for `main`.
2. Enable **Require status checks to pass before merging**, and enable **Require branches to be up to date before merging**.
3. Search for the check reported by the PR build workflow, which is `build` in the example caller, and add it as a required status check.
4. Leave the other options off and save the rule.

> [!NOTE]
> The same rule can be created with the GitHub CLI. Replace `build` with the check name exactly as it appears on a pull request.
>
> ```bash
> gh api -X PUT "repos/scottoffen/<repo>/branches/main/protection" \
>   --input - <<'EOF'
> {
>   "required_status_checks": {
>     "strict": true,
>     "contexts": ["build"]
>   },
>   "enforce_admins": false,
>   "required_pull_request_reviews": null,
>   "restrictions": null
> }
> EOF
> ```

The required check name must match the name shown on a pull request. See [Required Status Checks](#required-status-checks).

---

## Docusaurus Workflows

### Docusaurus Deploy

Builds a Docusaurus site and deploys it to GitHub Pages. The workflow deploys only from `main` and from manual `workflow_dispatch` runs, never from pull requests, so there is no preview deploy from forks.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `docs-path` | string | `docs` | Path to the Docusaurus project root, which is the directory containing `package.json`. |
| `build-output-subdir` | string | `build` | Subdirectory of `docs-path` containing the built site. The Docusaurus default is `build`. |
| `node-version` | string | `20` | Node.js version for `actions/setup-node`. |
| `install-command` | string | `npm ci` | Command to install dependencies. Override for Yarn or pnpm. |
| `build-command` | string | `npm run build` | Command to build the site. |

#### Fixed Concurrency and Permissions

The Pages deployment model fixes the following values:

- GitHub Pages accepts only one in-progress deployment at a time, so the `concurrency: pages` group is required to serialize Pages deploys within a repo.
- `pages: write` and `id-token: write` are exactly what `actions/deploy-pages` requires, the latter for OIDC. `contents: read` is required for checkout.
- The `environment: github-pages` name is mandatory. `actions/deploy-pages` rejects any other name.

#### Setup

1. Copy `examples/deploy-docs.yml` to `.github/workflows/deploy-docs.yml` in the consuming repo. No changes are usually needed. Set `docs-path` only if Docusaurus lives somewhere other than `docs/`.
2. If GitHub Pages has not been set up for the repo before, set it up now. The note below describes how.
3. Push to `main` and confirm the deploy succeeds.

> [!IMPORTANT]
> GitHub Pages must be set up to deploy from GitHub Actions before the first deploy runs. This is a one-time step for each repo, and the workflow does not change this setting. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.

The first deploy creates a `github-pages` environment automatically. It does not need to be created manually, and it appears under **Settings → Environments** after the first successful run.

---

## PHP Workflows

Two workflows cover PHP packages published on Packagist: [PHP Tests](#php-tests) and [PHP Release](#php-release). The release workflow calls the tests workflow, so a release is gated on the same matrix that pull requests get.

### PHP Tests

Runs a PHP package's test suite on a matrix of PHP versions. It does not publish or release anything. A repo's own tests workflow calls it for pushes and pull requests, and [PHP Release](#php-release) calls it to gate a release.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `php-versions` | string | `["8.1","8.2","8.3","8.4"]` | JSON array of PHP versions to test against. It is a JSON string because workflow inputs cannot be arrays. |
| `test-command` | string | `composer test` | Command that runs the tests. |
| `runs-on` | string | `ubuntu-latest` | Runner label for the jobs. The run steps pin `shell: bash`, which every GitHub-hosted image ships. |

#### How It Works

Each version in `php-versions` gets its own job, named `PHP <version>`. Every job runs the following steps in order:

1. Checks out the repo.
2. Sets up that PHP version, with coverage turned off.
3. Runs `composer install --no-interaction --no-progress --prefer-dist`.
4. Runs the test command.

`fail-fast` is off, so one failing PHP version does not hide the results for the others. The job requires only `contents: read`.

#### Requirements

- A test command is required. By default this is a `test` script in `composer.json`. Set `test-command` if the repo uses something else.
- A `composer.lock` file is not required. Without a committed `composer.lock`, every run installs the newest dependencies that `composer.json` allows, which is what users of the library get.

#### Setup

1. Copy `examples/php-tests.yml` to `.github/workflows/tests.yml` in the consuming repo.
2. Open a throwaway PR and confirm there is one check per PHP version.

The caller has no path filter, so the checks are safe to require. The check names are built from the **caller's** job key and the job name in this workflow, for example `tests / PHP 8.4`.

### PHP Release

Releases a PHP package that is published on Packagist. The workflow is run by hand from the Actions tab. It checks the version, runs the tests on the exact commit it will release, then creates the tag and the GitHub Release. Packagist picks up the new tag through its webhook, so nothing is pushed to Packagist directly.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `version` | string | (required) | Version to release, such as `0.1.0` or `1.0.0-beta.1`. A leading `v` is accepted. A suffix after a dash makes it a pre-release. |
| `dry-run` | boolean | `false` | Run every check, but do not create the release. |
| `php-version` | string | `8.4` | PHP version used to validate `composer.json`. |
| `php-versions` | string | `["8.1","8.2","8.3","8.4"]` | JSON array of PHP versions the tests run on. Passed to [PHP Tests](#php-tests), so keep it in step with the tests caller. |
| `test-command` | string | `composer test` | Command that runs the tests. Passed to [PHP Tests](#php-tests). |
| `runs-on` | string | `ubuntu-latest` | Runner label for every job. The run steps pin `shell: bash`. |

#### How It Works

The following three jobs run in order:

1. The first job checks the version. The run must be on the default branch. The version has its whitespace and leading `v` removed, then must be three numbers with an optional suffix. The tag must not already exist. A stable version lower than the latest stable tag produces a warning only, since that is normal for a backport. The job then verifies that `composer.json` has no `version` key and passes `composer validate --strict`.
2. The second job calls [PHP Tests](#php-tests) on the same commit.
3. The third job creates the release, and is skipped on a dry run. It creates the `v<version>` tag at that commit and a GitHub Release with generated notes, marked as a pre-release when the version has a suffix. The release link is written to the job summary.

#### Requirements

- The repository must be public, and the Packagist package must have a working webhook. Packagist only lists public repositories, and the webhook notifies it of new tags. If a new version does not appear on the package page after a couple of minutes, use the Update button there. See [PACKAGIST.md](PACKAGIST.md) for the one-time setup.
- The `composer.json` file must not have a `version` key. Packagist takes versions from Git tags, and the check fails the run if it finds one.
- A test command is required, as described for [PHP Tests](#php-tests).

#### Setup

1. Copy `examples/php-release.yml` to `.github/workflows/release.yml` in the consuming repo.
2. Go to **Actions → Release → Run workflow**, enter a version, and select the dry run option. Confirm the checks and tests pass and that no release is created.
3. Run the workflow again without the dry run to make the release.

---

## WordPress Workflows

WordPress packaging has three parts. The [WordPress Packaging Script](#wordpress-packaging-script) builds the zips and runs the same way on a developer machine and in CI. The [WordPress Release](#wordpress-release) workflow runs the tests, calls that script with a new version, and creates a draft GitHub Release with the zips attached. The [WordPress Validate](#wordpress-validate) workflow calls the same script on pull requests, so the build is checked before a change is merged.

All packages in a repo are released together with one version. A repo with one theme or plugin is the same case with one package.

### WordPress Packaging Script

The `scripts/wordpress-package.ps1` script packages every WordPress theme and plugin under `src/` into an installable zip. It uses .NET, plus Composer for a package that has a `composer.json`, and it runs the same on Windows PowerShell 5.1, PowerShell 7 on Windows, and PowerShell 7 on Linux or macOS. Repository owners run it locally to build the same zips that CI produces, and the [WordPress Release](#wordpress-release) and [WordPress Validate](#wordpress-validate) workflows call it.

The script is kept in each consuming repo, so the same file runs locally and in CI. The cost is one copy of the script per repo, and the copies can drift apart. The copy in this repository's `scripts/` folder is the template to start from.

#### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-SourcePath` | string | `src` at the repo root | The directory that contains one folder per package. |
| `-OutputPath` | string | `dist` at the repo root | The directory that the zips are written to. The script creates it when it does not exist, and deletes every `.zip` file in it before packaging. |
| `-Name` | string[] | (all folders) | Package only the named folders. The script still validates every folder under the source directory, and it fails when a named folder does not exist. |
| `-Version` | string | (none) | The version to write into the `Version` header of every package, such as `1.2.3` or `1.2.3-beta.1`. The zip names use this version. Without it, each package keeps the version from its own header. |
| `-ValidateOnly` | switch | off | Run the validation and stop. The script does not run Composer, delete anything from the output directory, or write a zip. |

The default paths are resolved relative to the folder that contains the script, so they point at the repo root when the script lives in `scripts/`.

#### Usage

The following commands show the common ways to run the script from a PowerShell prompt:

```powershell
# Package everything under src into dist
./scripts/wordpress-package.ps1

# Package only the theme
./scripts/wordpress-package.ps1 -Name example-theme

# Package everything with 0.2.0 as the version in every package
./scripts/wordpress-package.ps1 -Version 0.2.0

# Run the validation for 0.2.0 without packaging anything
./scripts/wordpress-package.ps1 -Version 0.2.0 -ValidateOnly
```

The commands above only work when the current shell is PowerShell. From the Windows Command Prompt, or from any other shell that is not PowerShell, start the script through PowerShell by prefixing the command with `pwsh`, as in the following example:

```bat
pwsh ./scripts/wordpress-package.ps1 -Name example-theme
```

The `pwsh` command starts PowerShell 7. The script also runs on Windows PowerShell 5.1, which is started with `powershell` instead of `pwsh`.

Run `Get-Help ./scripts/wordpress-package.ps1 -Full` in a PowerShell prompt for the complete reference.

#### Package Requirements

The script treats each folder directly under the source directory as one package. A theme is a folder with a `style.css` that has a `Theme Name` header. A plugin is a folder with a PHP file at its root that has a `Plugin Name` header. The script skips a folder that is neither, and writes a warning for it. When `-Name` is given, the script writes that warning only for the named folders.

#### Validation

Before the script writes anything, it validates every package folder under the source directory, whether or not `-Name` is given. The script reports every problem that it finds, and it stops when any of them is an error. The following table describes each check and how the script reports it.

| Check | Without `-Version` | With `-Version` |
|---|---|---|
| No theme or plugin folder is found. | Error | Error |
| Two folder names differ only by case. | Error | Error |
| Two packages have the same `Text Domain` header. | Error | Error |
| A package has a `Text Domain` header that differs from its folder name. | Warning | Error |
| A package has no `Version` header. | Warning | Error |

The `Text Domain` header of a package must match its folder name. The script reads the `Version` and `Text Domain` headers from the first 8192 characters of `style.css` or of the main plugin file.

The value of `-Version` must be three numbers with an optional suffix, such as `1.2.3` or `1.2.3-beta.1`. The script rejects a value with a leading `v`.

#### Version Header

When `-Version` is given, the script replaces the value of the first `Version` line in the `style.css` or main plugin file of each package. The replacement is made inside the zip. The file on disk is not changed, and the rest of the file is written byte for byte, including its line endings. The zip name uses the given version.

A `.distignore` pattern can leave the file that has the `Version` header out of the zip. There is then no header to replace, so the script fails.

#### Composer Dependencies

A theme or plugin that uses Composer packages keeps a `composer.json` in its package folder. When a package folder has one, the script runs the following command in that folder before it writes the zip, so the zip contains the `vendor` folder:

```bash
composer install --no-dev --no-interaction --no-progress --prefer-dist --optimize-autoloader
```

The script skips a folder that is not a theme or a plugin before any install runs, and it does not run Composer for a package that has no `composer.json`.

The script requires `composer` on the `PATH`. When Composer is missing or the install fails, the script stops with an error and does not write a zip for that package. The `--no-dev` flag means the zip does not contain development dependencies.

The following points apply to the package folder and its files:

- The script warns when the package has no `composer.lock`. Without a lock file, Composer resolves the newest versions that `composer.json` allows, so two builds of the same commit can differ. Commit `composer.lock` to make the build repeatable.
- The install runs in the package folder itself, so the `vendor` folder that it creates is in the working tree. Add `src/*/vendor/` to the repo's `.gitignore`.
- The `--no-dev` flag uninstalls development dependencies, so running the script removes them from the `vendor` folder of a package that has them installed. Run `composer install` in the folder again to restore them.
- `composer.json` and `composer.lock` are packaged like any other file. To leave them out, add `/composer.json` and `/composer.lock` to the package's `.distignore`.
- Composer runs the scripts in the package's own `composer.json`, such as `post-install-cmd`. A package can use them to prepare its dependencies, for example to rewrite namespaces. Composer sets `COMPOSER_DEV_MODE` to `0` for those scripts under `--no-dev`, so a script that calls a development-only tool can detect it.

#### Output

Each zip is named `<folder>-<version>.zip`, where `<folder>` is the name of the package folder, for example `example-theme-0.1.0.zip`. The version is the value of `-Version`, or the value of the package's `Version` header when `-Version` is omitted. When neither exists, the zip is named `<folder>.zip`.

Inside the zip, every file is under a single top-level folder named after the source folder, and WordPress installs the package into a folder with that name when the zip is uploaded in the admin. Entry names always use forward slashes, so the zips also unpack correctly on Linux hosts. The `Compress-Archive` command writes backslashes in Windows PowerShell 5.1, so the script does not use it.

When the script finishes, it prints a table of the packages it wrote. It exits with an error when it finds no package folders or creates no zips, so an empty build fails.

#### Excluding Files

Files are left out of a package by adding a `.distignore` file to that package's folder. The format follows these rules:

- Each line is one pattern. Blank lines and lines that start with `#` are ignored.
- Patterns use PowerShell wildcards (`*` and `?`).
- A pattern with no slash matches a file or folder of that name at any depth, for example `node_modules` or `*.map`.
- A pattern that starts with a slash matches from the package root only, for example `/composer.json`.
- A pattern that ends with a slash matches folders only, for example `tests/`.

A small set of files is always left out: operating system and editor files, version control files, `node_modules`, `.log` files, `.zip` files, and the `.distignore` file itself.

### WordPress Release

Runs the tests, packages every theme and plugin under `src/` with a new version, and creates a draft GitHub Release with the zips attached. The workflow is run by hand from the Actions tab. It does not change the `Version` headers in the repo and it commits nothing. The packaging script writes the new version into the headers inside each zip, so the headers in the repo can stay at a fixed value, such as `0.1.0`.

The workflow calls the [WordPress Packaging Script](#wordpress-packaging-script) from the consuming repo and the [PHP Tests](#php-tests) workflow from this repository.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `bump` | string | (required) | The part of the version to increase: `major`, `minor`, `patch`, or `custom`. See [Version Calculation](#version-calculation). |
| `custom-version` | string | `''` | The version to use when `bump` is `custom`, such as `1.0.0` or `1.0.0-beta.1`, without a leading `v`. It has no effect for the other `bump` values. |
| `dry-run` | boolean | `false` | Run every job except the draft release. The workflow still uploads the zips as an artifact. A dry run can be started from any branch, and every other run must be started from the default branch. |
| `skip-tests` | boolean | `false` | Skip the tests job. |
| `php-versions` | string | `["8.1","8.2","8.3","8.4"]` | JSON array of PHP versions that the tests run on. Workflow inputs cannot be arrays, so the value is a JSON string. Composer runs on the lowest version in the array. The default is the same as the default of [PHP Tests](#php-tests). |
| `runs-on` | string | `ubuntu-latest` | Runner label for every job. Every run step sets `shell: pwsh`, which is installed on GitHub-hosted runner images. |

Three values are fixed and have no input. The packaging script must be at `./scripts/wordpress-package.ps1`, the tests run `composer test` from the repo root, and the zips are uploaded as an artifact named `packages` that is kept for 14 days.

A reusable workflow cannot define form fields, so the caller defines the trigger and the fields. The [example caller](examples/wordpress-release.yml) uses `workflow_dispatch` with a `bump` dropdown, a `custom-version` field, and checkboxes for `dry-run` and `skip-tests`. The caller can instead set `skip-tests` to a fixed value in its `with:` block, so the form has no field for it. The example caller shows both.

#### Jobs

The workflow runs the following four jobs in order. When a job fails, the jobs after it do not run.

- The `check` job fails when a run that is not a dry run is on a branch other than the default branch. It calculates the version, fails when a tag or a release already exists for it, and runs the packaging script with `-Version` and `-ValidateOnly`. It also selects the PHP version for Composer, which is the lowest entry in `php-versions`.
- The `tests` job calls [PHP Tests](#php-tests) on the commit that is being released. The job is skipped when `skip-tests` is `true`.
- The `package` job sets up PHP and Composer when a package folder under `src/` has a `composer.json`, and then runs the packaging script with the new version. It writes a table of zip names and sizes to the job summary, and uploads `dist/*.zip` as the artifact. The job runs when the tests passed or were skipped.
- The `release` job creates the draft release. The job is skipped on a dry run.

Draft releases are returned only to a token with write access, so the `check` job requires `contents: write` to find them. The `release` job requires it to create the release. The `package` job requires only `contents: read`.

A reusable workflow cannot request more access than its caller grants, so the calling job must grant `contents: write`. GitHub checks the permissions before it evaluates any job condition, so the grant is required even for a dry run. A caller that grants only `contents: read` fails at startup with no jobs.

#### Version Calculation

The base version is the highest stable version among the repo's tags and releases, drafts included. A name matches when it is three numbers with an optional leading `v`, such as `v1.2.3` or `1.2.3`. A name with a suffix, such as `v1.3.0-beta.1`, is ignored. The following table shows the result for each `bump` value when the base version is `1.2.3`.

| `bump` | Result |
|---|---|
| `major` | `2.0.0` |
| `minor` | `1.3.0` |
| `patch` | `1.2.4` |
| `custom` | The value of `custom-version`, as given. |

When the repo has no stable version, `major`, `minor`, and `patch` all produce `0.1.0`.

A `custom-version` value must be three numbers with an optional suffix, without a leading `v`. Its three numbers must be greater than the base version, so the workflow rejects a value such as `1.2.3-beta.1` when the base version is `1.2.3`. A version with a suffix is marked as a pre-release on the draft release, and it is never used as a base version.

Drafts count toward the base version. When a draft release for `v1.2.4` has not been published, the next `patch` run produces `1.2.5` instead of colliding with the draft. To make the workflow produce `1.2.4` again, delete the draft release.

The `check` job fails when the `v<version>` tag exists, or when a release for that tag exists, drafts included. A draft release does not create its tag until it is published, so the job checks releases as well as tags. Another run can release the version while the tests and the build run, so the `release` job runs the same two checks again before it creates the draft.

#### Draft Release

The `release` job downloads the artifact and creates a draft release named `v<version>` with every zip attached and with generated release notes as a starting point. A version with a suffix is marked as a pre-release. The release is a draft, so the release notes can be edited before the release is public. Publishing the draft creates the tag, and the tag points at the commit that the workflow ran on, which is the commit that the tests ran against.

#### The Artifact

The zips are uploaded together as one artifact. An artifact that is downloaded from the run page is a zip of its files, so the download is a zip that contains the package zips. `actions/upload-artifact` skips the outer zip only when it uploads a single file with `archive: false`. The workflow uploads every zip in `dist` and does not set `archive`, so the download always has the outer zip.

The outer zip affects only manual downloads from the run page. The [draft release](#draft-release) attaches each package zip itself, so the release assets are the installable theme and plugin zips. On a dry run, the artifact is the only output.

If the outer zip becomes a problem, the alternative is to upload each package as its own artifact, using a matrix with one upload per package.

#### Requirements

The calling repo must meet the following requirements:

- The packaging script must be at `scripts/wordpress-package.ps1`. The copy in this repository's `scripts/` folder is the template to start from.
- The repo must have a `composer.json` at its root with a `test` script. The tests run `composer test` from the repo root. A repo with no tests must set `skip-tests` to `true`.
- Each package folder under `src/` must pass the checks that the script runs with `-Version`, which are described under [Validation](#validation).

#### Setup

1. Copy `scripts/wordpress-package.ps1` from this repository to `scripts/wordpress-package.ps1` in the consuming repo, and copy `examples/wordpress-release.yml` to `.github/workflows/release.yml`.
2. Run `./scripts/wordpress-package.ps1 -Version 0.1.0 -ValidateOnly` locally, as described under Usage in [WordPress Packaging Script](#wordpress-packaging-script), and fix every error that it reports.
3. If a package folder has a `composer.json`, add `src/*/vendor/` to the repo's `.gitignore` and commit the `composer.lock`. Run the script locally with Composer installed, and confirm that the zip contains the `vendor` folder.
4. Go to **Actions → Release → Run workflow**, select the branch to check, select the checkbox labeled **Run every job except the draft release**, and click **Run workflow**. Confirm that the job summary shows the version you expect, that the tests pass, and that the artifact downloads. No release is created.
5. Run the workflow again from the default branch without the dry run. Open the draft release under **Releases**, edit the release notes, and click **Publish release**.

> [!NOTE]
> The workflow can also be started with the GitHub CLI. Replace `<repo>` with the name of the repository. The first command starts a dry run, the second creates a draft release for a `patch` bump, and the third creates a draft release with a custom version.
>
> ```bash
> gh workflow run release.yml --repo scottoffen/<repo> -f dry-run=true
> gh workflow run release.yml --repo scottoffen/<repo> -f bump=patch
> gh workflow run release.yml --repo scottoffen/<repo> -f bump=custom -f custom-version=1.0.0
> ```

The example caller runs only when it is started by hand, so it produces no status checks for pull requests. Use [WordPress Validate](#wordpress-validate) for a check that runs on pull requests.

### WordPress Validate

Builds every theme and plugin under `src/` the way [WordPress Release](#wordpress-release) does, without creating a release. A repo's own validate workflow calls it on pull requests and pushes, so the build is checked before a change is merged. A `composer.json` that cannot be installed, a Composer script that exits with an error, or a header that is missing or does not match causes the check to fail here, before a release is started.

The workflow calls the [WordPress Packaging Script](#wordpress-packaging-script) with the fixed version `0.1.0`. A version turns the script's warnings about the `Version` and `Text Domain` headers into errors, as described under [Validation](#validation), so a package that could not be released also causes this workflow to fail. The script writes the zips to `dist` on the runner, and the workflow discards them. The workflow does not upload an artifact or commit anything.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `php-versions` | string | `["8.1","8.2","8.3","8.4"]` | JSON array of PHP versions. Workflow inputs cannot be arrays, so the value is a JSON string. Composer runs on the lowest version in the array. The default is the same as the default of [PHP Tests](#php-tests) and [WordPress Release](#wordpress-release). |
| `runs-on` | string | `ubuntu-latest` | Runner label for the job. Every run step sets `shell: pwsh`, which is installed on GitHub-hosted runner images. |

Two values are fixed and have no input. The packaging script must be at `./scripts/wordpress-package.ps1`, and the version that it is called with is `0.1.0`.

#### How It Works

The workflow has one job, named `Build`. The job runs the following steps in order:

1. Selects the PHP version for Composer, which is the lowest entry in `php-versions`.
2. Checks out the repo.
3. Sets up PHP and Composer when a package folder under `src/` has a `composer.json`.
4. Runs the packaging script with `-Version 0.1.0`. The script validates every package before it writes anything, and it exits with an error when a check fails, when Composer fails, or when it packages nothing.

The job requires only `contents: read`.

#### Requirements

The calling repo must meet the following requirements:

- The packaging script must be at `scripts/wordpress-package.ps1`. The copy in this repository's `scripts/` folder is the template to start from.
- Each package folder under `src/` must pass the checks that the script runs with `-Version`, which are described under [Validation](#validation).
- A package that has a `composer.json` must meet the requirements under [Composer Dependencies](#composer-dependencies).

#### Setup

1. Copy `examples/wordpress-validate.yml` to `.github/workflows/validate.yml` in the consuming repo.
2. Open a throwaway pull request and confirm that the `validate / Build` check appears and passes.
3. Add `validate / Build` to the required status checks of the branch protection rule for the default branch, as described under [Required Status Checks](#required-status-checks).

The example caller has no path filter, so the check is safe to require. The check name is built from the **caller's** job key and the job name in this workflow. Renaming the job key in the caller changes the name, and the branch protection rule must change with it.

---

## Repository Hygiene Workflows

### Stale

Marks and closes stale issues and pull requests on a schedule. The caller supplies the schedule, typically a daily cron.

#### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `days-before-issue-stale` | number | `60` | Days of inactivity before an issue is marked stale. |
| `days-before-issue-close` | number | `7` | Days after stale-marking before an issue is closed. |
| `days-before-pr-stale` | number | `30` | Days of inactivity before a PR is marked stale. PRs default to a shorter timeline than issues. |
| `days-before-pr-close` | number | `7` | Days after stale-marking before a PR is closed. |
| `exempt-issue-labels` | string | `pinned,security,help wanted,good first issue` | Comma-separated labels that exempt an issue from staling. |
| `exempt-pr-labels` | string | `pinned,security,work in progress` | Comma-separated labels that exempt a PR from staling. |
| `debug-only` | boolean | `false` | Log what would be marked stale or closed without changing any issue or PR. Passed to the `debug-only` input of `actions/stale`. |

The stale label applied to flagged items is fixed at `stale` for both issues and PRs, so there is one label to filter on. The stale and close messages are also fixed.

#### Setup

Copy `examples/stale.yml` to `.github/workflows/` in the consuming repo. The example runs daily at 06:00 UTC and can also be started manually. The schedule has no special meaning, so any hour works. A manual run has the **Log what would be marked stale or closed without changing any issue or PR** checkbox selected, so it changes nothing until the checkbox is cleared. A scheduled run makes changes. Add other inputs under `with:` only when the defaults do not fit.

---

## License

MIT. See [LICENSE](LICENSE).
