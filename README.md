# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories, used with the hosted Mend Renovate app.

## Tiers

| Preset | For | What Renovate does |
| --- | --- | --- |
| `tier-a` | Deployed, with CI | Weekly batch early on Monday (UTC). Minor and patch updates are grouped into one PR and merge themselves once CI passes. Weekly lock file maintenance, also automerged. |
| `tier-b` | Deployed, little or no CI | Monthly batch on the 1st (UTC). Minor and patch updates grouped into one PR. Nothing automerges. |
| `tier-c` | Alive but rarely touched | Nothing: Renovate is disabled. |

`default.json` points at `tier-c`, so a repository that extends this preset without naming a tier stays off.

## Security fixes come from Dependabot

Renovate's own vulnerability PRs are turned off. Security fixes come from Dependabot security updates, enabled per repository in its settings, because Dependabot also fixes vulnerable transitive dependencies with a targeted lock file update, which Renovate does not. Renovate handles routine version updates only.

## Shared settings

`tier-a` and `tier-b` extend `base.json` first and `approval.json` last.

`base.json` builds on Renovate's `config:recommended`:

- No Dependency Dashboard issue. The same lists are in the Mend developer portal (developer.mend.io), per repository.
- Routine updates wait 3 days after release before Renovate proposes them.
- GitHub Actions are pinned to a full commit SHA, with the version in a comment, and kept up to date that way.

`approval.json` lists updates that Renovate holds back: they appear under Pending Approval in the Mend developer portal, and a PR opens only once one is selected there with Create/Rebase. That PR sits outside the non-major group and never automerges:

- Major updates.
- Minor updates of packages still on 0.x, where a minor may break.
- Minor updates of Docker images: for runtimes and databases (php 8.4 to 8.5, mariadb 11.4 to 11.8) these are upgrades to plan. Images on a floating tag such as `php:8.5-fpm` only get patches when they are rebuilt; Renovate does not track those.
- Minor and major updates of language runtimes (php, python, go). All files that pin the same runtime move together in one PR. Renovate does not read the `php-version` input of `shivammathur/setup-php`, so CI needs a manual bump alongside.

It comes last so its rules win over grouping and automerge.

Anything not listed here is Renovate's default.

## Recognising Renovate PRs

- Branches start with `renovate/`.
- The PR body's table shows the update type of each dependency; group PRs are titled after the group (`all non-major dependencies`), majors usually as `Update <dependency> to v<major>`.
- No labels are set.

## Opting in

Add `renovate.json` to the repository root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>ame180/renovate-config:tier-a"]
}
```

Replace `tier-a` with the tier you want. The Mend Renovate app must be installed on the repository.

Automerge in `tier-a` relies on CI: the default branch should require the CI status checks, and "Allow auto-merge" should be enabled in the repository settings so GitHub merges the PR as soon as checks pass. Without "Allow auto-merge", Renovate merges the PR itself on its next run after checks pass.

## Moving a repository to another tier

Change the tier name in that repository's `renovate.json`. Renovate picks it up on its next run and closes PRs that the new tier no longer wants.

## Changing a tier

Edit the preset here. Every repository that extends it uses the new version on its next run. Check changes with:

```sh
npx --yes --package renovate -- renovate-config-validator --strict
```

run from a directory where the preset is saved as `renovate.json`.
