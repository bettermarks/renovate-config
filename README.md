# renovate-config

Renovate is a bot/app for ([not only](https://docs.renovatebot.com/modules/platform/)) github that can take care of tons of [languages and package/dependency managers](https://docs.renovatebot.com/modules/manager/#supported-managers) that point to external dependencies in your repository and keep them updated, while still being very flexible in how to exactly do that.

To not repeat all the same [configuration options](https://docs.renovatebot.com/configuration-options/) including [packageRules](https://docs.renovatebot.com/configuration-options/#packagerules) that we prefer to use in all our repositories, this repo provides a [shared config presets](https://docs.renovatebot.com/config-presets/).

## How to use

### TLDR; Use the workflow

- Head over to https://github.com/bettermarks/renovate-config/actions/workflows/init.yml
- click "Run workflow" and fill in the questions:
  - keep the `main` branch, it's for the files in this repository
  - enter the name of the repo you want to configure
  - pick the other options according to the needs of your repository
  - consider your [automerge](#regarding-automerge-options) strategy
  - click on the green "Run workflow" button (you might need to scroll)
- count to 5 and the new workflow run will appear on the screen
- wait for it to finish
- it will produce a summary that provides you a link to a PR with the config added
  - `renovate.json` the config file for the GitHub App
  - `renovate-config-validator.yml` a GitHub workflow that validates `renovate.json`
    whenever it is changed (like in the PR that was just created)
  - `.npmrc` in case the `javascript` option was selected, to [save exact versions in `package.json` files](https://docs.renovatebot.com/dependency-pinning/)
- you can now tweak the PR if you like
  (even by rerunning the workflow with different options, if you enable "override files")
- Once it has been approved and merged, renovate will
  - Create the dependency dashboard GitHub issue
    (where you can check a box to create any update PR right away)
  - start creating dependency PRs (only outside of office hours)
  - if these don't happen check the status in https://developer.mend.io/github/bettermarks and trigger a manual scan if the repo shows as `disabled`.

### as long as renovate is configured to only be available in selected repositories

1. Add the repo to be configured for the [renovate integration](https://github.com/organizations/bettermarks/settings/installations/314209) (That page contains helpful information,
   and you need to scroll to the bottom of the page to configure the repositories.)

2. Wait for the [onboarding PR](https://docs.renovatebot.com/configure-renovate/) to be created.  
   If your repository is part of the github bettermarks org, the [`default`](#default) config in this repo will be applied automatically. You can add any of the more language specific presets (e.g. by adding `:javascript` or `:python`).

   If you previously used a different bot or tool to update dependencies, you can also use this PR to drop related config files or documentation.

3. Using the onboarding PR to tweak your `renovate.json` config file in that branch by adding specific `packageRules` or configurations is very convenient, since it will update the PR description to give you a preview of what it will do.
   For more help [read the docs](https://docs.renovatebot.com/getting-started/installing-onboarding/)
4. Merge the onboarding pr once the provided preview matches your expectations.

5. (Optionally) Visit the dependency dashboard issue and check if there are any dependencies that you want to already update right away by clicking the related checkbox.

### when Renovate is already enabled

In the `renovate.json` of your repository add the preset you want to apply:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bettermarks/renovate-config:PRESET"]
}
```

where `PRESET` is the name of one of the [presets](#presets) (`.json` files without an extension) in this repository.

Remember that you can still customize your configuration when some defaults don't work for you by either adding more presets to `extends` or configuring/adding `packageRules` afterwards.

### when you need to validate config file(s)

To make sure config changes do not only fail when landing on the default branch, you have two options:

- By using [the init workflow](https://github.com/bettermarks/renovate-config/actions/workflows/init.yml),
  (even if you have already configured Renovate),
  it will copy [the renovate-config-validator workflow](`.github/workflows/renovate-config-validator.yml`)
  into you repository so every config change will be validated.

- Check out this repository and run the `validate.sh` script locally (requires nvm):
  - either from this repository: `./validate.sh path/to/renovate.json`
  - or from the repository you care about containing `renovate.json`: `../renovate-config/validate.sh`

### Regarding automerge options

For dependency updates that have `automerge` enabled, renovate will enable (GitHub) automerge for a PR.
**PRs that are created by renovate and are have automerge enabled [might be approved automatically](https://github.com/bettermarks/cloudflare-workers/tree/master/approve-dependency-pr-webhook#readme)!**

Which means that when all checks pass and there is a approving review, the PR will land right away.
(If it is outdated, Renovate will update it outside office hours, and it will be merged when the checks still pass.)
It is of course possible to manually enable automerge on any GitHub PR.

If a repository doesn't have enough checks in place to verify dependency updates,
you should not enable to automerge option.

## Presets

| Project type                       | Preset to extend                                    |
| ---------------------------------- | --------------------------------------------------- |
| JS/TS repo without a `k8s/` folder | `github>bettermarks/renovate-config:javascript`     |
| JS/TS repo with a `k8s/` folder    | `github>bettermarks/renovate-config:javascript-k8s` |
| Python repo with a `k8s/` folder   | `github>bettermarks/renovate-config:python-k8s`     |
| Any repo with only a `k8s/` folder | `github>bettermarks/renovate-config:k8s`            |

### default

It contains only language independent defaults that we want to apply to **all** repositories.

**To change this config coordinate and announce them with @bettermarks/dev!**

It is the only preset that doesn't need to be named when using it:

```json
{
  "extends": ["github>bettermarks/renovate-config"]
}
```

#### What it does:

It includes the following presets:

- [`config:recommended`](https://docs.renovatebot.com/presets-config/#configrecommended)  
  just making the defaults explicit:
  - [`:dependencyDashboard`](https://docs.renovatebot.com/key-concepts/dashboard/)
  - [`:semanticPrefixFixDepsChoreOthers`](https://docs.renovatebot.com/presets-default/#semanticprefixfixdepschoreothers)
  - [`:ignoreModulesAndTests`](https://docs.renovatebot.com/presets-default/#ignoremodulesandtests)
  - [`group:monorepos`](https://docs.renovatebot.com/presets-group/#groupmonorepos)
  - [`group:recommended`](https://docs.renovatebot.com/presets-group/#grouprecommended)
  - [`replacements:all`](https://docs.renovatebot.com/presets-replacements/#replacementsall)
  - [`workarounds:all`](https://docs.renovatebot.com/presets-workarounds/#workaroundsall)
- [`:automergeDisabled`](https://docs.renovatebot.com/presets-default/#automergedisabled)  
  it is only known in a repository, what to enable automerge for
- [`:ignoreUnstable`](https://docs.renovatebot.com/presets-default/#ignoreunstable)  
  only update unstable dependencies but do not update from stable to unstable
- [`:prImmediately`](https://docs.renovatebot.com/presets-default/#primmediately)  
  create branch and PR at the same time, we usually do not run any checks on a branch without a PR
- [`:separateMajorReleases`](https://docs.renovatebot.com/presets-default/#separatemajorreleases) (from minor releases)
- [`:separateMultipleMajorReleases`](https://docs.renovatebot.com/presets-default/#separatemultiplemajorreleases)
  when there are multiple, we can decide to go one by one or all at once
- [`timezone`](https://docs.renovatebot.com/key-concepts/scheduling/#setting-your-timezone)
  sets it to our Berlin timezone

and it configures the following:

##### Adds dependency dashboard

See [`dependencyDashboard` config](https://docs.renovatebot.com/configuration-options/#dependencydashboard).

```json
{
  "dependencyDashboard": {
    "enabled": true,
    "title": "Dependencies Dashboard (Renovate Bot)",
    "header": "points to the used shared config file documentation",
    "osvVulnerabilitySummary": "unresolved"
  }
}
```

##### Rules for [reducing noise](https://docs.renovatebot.com/noise-reduction/):

Only automatically create one PR per hour and only during office hours (8-20 Berlin time),
to make sure all checks should be able to pass.
Create the PR right away instead of only creating branches.
Create up to 3 security updates in parallel during working hours.
All major version bumps need to be triggered manually from the dependency dashboard.

```json
{
  "internalChecksFilter": "strict",
  "prConcurrentLimit": 1,
  "prHourlyLimit": 1,
  "updateNotScheduled": false,
  "vulnerabilityAlerts": {
    "labels": ["security"],
    "schedule": ["* 8-20 * * 1-5"],
    "prConcurrentLimit": 3
  },
  "packageRules": [
    {
      "matchUpdateTypes": ["major"],
      "dependencyDashboardApproval": true
    }
  ],
  "timezone": "Europe/Berlin",
  "schedule": ["* 8-20 * * 1-5"]
}
```

##### Allows edits after renovate while still keeping the PR up to date:

By default, committing to a branch created by renovate will mark the PR as "manually edited" which disables automatic updates by renovate.
In order to apply patches or do some other post-renovate updates we can push commits with `bmdevops@bettermarks.com` to the branch without entering this mode.

Example: Running `pnpm install --no-frozen-lockfile` in order to restore the `pnpmfileChecksum` in `pnpm-lock.yaml` which is stripped out by renovate updates.

```json
{
  "gitIgnoredAuthors": ["bmdevops@bettermarks.com"]
}
```

### npm-base

Shared foundation for any preset that deals with npm packages. You usually do
not extend this directly; use [javascript](#javascript), [k8s](#k8s) or one of the
combined presets instead.

```json
{
  "extends": ["github>bettermarks/renovate-config:npm-base"]
}
```

#### What it does

It includes the following presets:

- the [default config](#default) from this repository
- [`:pinAllExceptPeerDependencies`](https://docs.renovatebot.com/presets-default/#pinallexceptpeerdependencies)
- [`:maintainLockFilesMonthly`](https://docs.renovatebot.com/presets-default/#maintainlockfilesmonthly)

and it configures the following:

- `npmrc` entries for the `@bettermarks` and `@fortawesome` scopes.
- Group [`prettier`](https://github.com/prettier/prettier) updates into a single PR.

### javascript

Adds rules we generally apply in JavaScript/TypeScript repositories.

```json
{
  "extends": ["github>bettermarks/renovate-config:javascript"]
}
```

#### What it does

It includes the following presets:

- the [npm-base config](#npm-base) from this repository

and it configures the following:

- [PRs to pin versions](https://docs.renovatebot.com/dependency-pinning/) have the highest priority(10).
- Disable updates for major NodeJS versions and the `@types/node` package and prevent pinning to a specific NodeJS version
- configure `minimumReleaseAge` of 3 days for regular updates of npm packages,
  while still allowing immediate PR creation ([docs](https://docs.renovatebot.com/key-concepts/minimum-release-age/#internalchecksfilterstrict), [related discussion thread](https://github.com/renovatebot/renovate/discussions/39242#discussioncomment-14987608))
- keep semver ranges in the [`resolutions` field used by yarn](https://classic.yarnpkg.com/lang/en/docs/selective-version-resolutions/), `overrides` and `engines`.
- Update packages from the `@bettermarks/` scope or that start with `bm-` with higher priority(5) than other dependencies,
  without waiting for 3 days and on automerge and allow 3 of them per hour.
- Group related package releases into a single PR, including Bettermarks browser-support, formatter, and linter configs as well as Changesets, Effect, Elysia, i18next, OpenTelemetry, Oxc, React PDF, Redux Saga, ESLint React, and x18n.
- Update the `typescript` dependency with higher priority(2) than other dependencies.
  Create separate PRs for patch and minor and multiple minor version upgrades, since they introduce breaking changes in minor versions.
- Update packages from the `@types/*` scope with lower priority(-5) than other dependencies and disable `npm:unpublishSafe`.
- link to this section in the readme from the dependency dashboard,
  mentioning that PR might be merged automatically if configured that way.

#### Related options and presets

Be aware that there are the config presets for [`config:js-app`](https://docs.renovatebot.com/presets-config/#configjs-app) which you will not need, since it's already part of this one, but you might want to use [`config:js-lib`](https://docs.renovatebot.com/presets-config/#configjs-lib) or just apply [`:pinOnlyDevDependencies`](https://docs.renovatebot.com/presets-default/#pinonlydevdependencies) **after** this preset.

A very common thing is to add [`:autoMergePatch`](https://docs.renovatebot.com/presets-default/#automergepatch) to `extends`, but this needs to happen on the repository level, since we cannot be sure that test coverage is good enough in every repo. And since GitHub now offers the option to enable automerge per PR when it's ready, there might not even be a need for it.

### k8s

Adds rules for repositories that manage Kubernetes/CDK8s infrastructure in a `k8s/` directory.
Use this directly for Python projects with a `k8s/` folder, or use [javascript-k8s](#javascript-k8s)
for JavaScript/TypeScript projects that also have a `k8s/` folder.

```json
{
  "extends": ["github>bettermarks/renovate-config:k8s"]
}
```

#### What it does

It includes the following presets/configs:

- the [npm-base config](#npm-base) from this repository

and it configures the following:

- Group JavaScript infrastructure-as-code packages from AWS, CDK8s, CDKTF and HashiCorp into a single PR,
  schedule their updates on Monday mornings (8-12 Berlin time), enable automerge,
  and assign them a priority of 1.
- Label dependencies from `k8s/package.json` as `k8s`, use `chore` as the semantic commit type,
  and enable automerge for them.
- Allow major Node.js version updates in `k8s/.nvmrc` to be created without requiring
  manual approval from the dependency dashboard.
- Link to this section in the readme from the dependency dashboard,
  mentioning that PRs might be merged automatically.

### javascript-k8s

Convenience preset for JavaScript/TypeScript repositories that also manage
Kubernetes/CDK8s infrastructure in a `k8s/` directory. It simply combines the
[javascript](#javascript) and [k8s](#k8s) presets.

```json
{
  "extends": ["github>bettermarks/renovate-config:javascript-k8s"]
}
```

### python

**There is currently only [limited / "alpha level" support](https://github.com/renovatebot/renovate/blob/main/lib/modules/manager/pip-compile/readme.md) for python using `pip-compile`.
This configuration is currently only used in a small number of python projects, so it may need modifications. You can test it in [bettermarks/renovate-config-test-pip-compile](https://github.com/bettermarks/renovate-config-test-pip-compile) by modifying the dependency files and the renovate config in order to see what updates renovate produces.**

```json
{
  "extends": ["github>bettermarks/renovate-config:python"]
}
```

#### What it does:

It includes the following presets:

- the [default config](#default) from this repository

and it configures the following:

- Enables [pip-compile](https://docs.renovatebot.com/modules/manager/pip-compile/) manager (and disables [pip_requirements](https://docs.renovatebot.com/modules/manager/pip_requirements/) and [pip_setup](https://docs.renovatebot.com/modules/manager/pip_setup/) managers since we don't use those)

If you found a config that works for you, please consider updating this one after testing it in [bettermarks/renovate-config-test-pip-compile](https://github.com/bettermarks/renovate-config-test-pip-compile).

**you can override all of this per repo!**

It is very likely (especially for `uv pip compile`, which doesn't include the python version in the header) that you want to specify the python version in the config:

```
  "constraints": {
    "python": "==3.9"
  },
```

### python-k8s

Convenience preset for Python repositories that also manage Kubernetes/CDK8s
infrastructure in a `k8s/` directory. It combines the [python](#python) and
[k8s](#k8s) presets.

```json
{
  "extends": ["github>bettermarks/renovate-config:python-k8s"]
}
```
