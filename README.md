# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for KloudLabs
repositories.

## Usage

Extend it from a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>kloudlabs-io/renovate-config"]
}
```

## What belongs here

Only policy shared by every repository: base presets, labels, vulnerability
alerts, lock file maintenance and the automerge rule for dev-only minor and
patch updates. Also, for supply-chain safety (KL-18):

- **Action digests:** `helpers:pinGitHubActionDigests` pins every GitHub
  Action to a commit SHA, with the tag in a comment, and keeps both current
- **Frozen pre-commit hooks:** the pre-commit manager, off by default in
  Renovate, is on, so hooks frozen with `pre-commit autoupdate --freeze` get
  update PRs
- **Cooldown:** a release must be 3 days old before Renovate proposes it,
  so a compromised release has time to be found and pulled. Vulnerability
  fixes skip the wait, and so do KloudLabs' own modules and workflows.

Rules specific to one repository, such as base branches, grouping or version
pins that must stay in step with another repo, stay in that repository.

## This repository is public

Public repositories extend this preset, so it is public too. Never add
credentials, `hostRules` with tokens or private registry details here.

## Validating

```shell
npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json .github/renovate.json5
```

`--no-global` matters: without it, named files are validated as self-hosted
global config and repo-config mistakes can pass.

CI runs this check, along with markdownlint, actionlint and zizmor, on every
pull request and push to `main` (`.github/workflows/lint.yml`).
