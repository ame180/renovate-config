# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories, used with the hosted Mend Renovate app.

## Tiers

| Preset | For | What Renovate does |
| --- | --- | --- |
| `tier-a` | Deployed, with CI | Weekly batch over the weekend (Saturday and Sunday, UTC), ready for merging on Monday. Minor and patch updates grouped into one PR. Weekly lock file maintenance in the same weekend window. Nothing automerges. |
| `tier-b` | Deployed, little or no CI | Monthly batch on the 1st (all day, UTC). Minor and patch updates grouped into one PR. Nothing automerges. |
| `tier-c` | Alive but rarely touched | Nothing: Renovate is disabled. |

`default.json` points at `tier-c`, so a repository that extends this preset without naming a tier stays off.

## Security fixes come from Dependabot

Renovate's own vulnerability PRs are turned off. Security fixes come from Dependabot security updates, enabled per repository in its settings, because Dependabot also fixes vulnerable transitive dependencies with a targeted lock file update, which Renovate does not. Renovate handles routine version updates only.

## Shared settings

`tier-a` and `tier-b` both extend `base.json`.

`base.json` builds on Renovate's `config:recommended`:

- Commit messages and PR titles always use Conventional Commits with type `chore` and scope `deps` (`chore(deps): update all non-major dependencies`), matching what Dependabot uses in repositories with conventional commits.
- Nothing automerges; every PR is merged by hand.
- No Dependency Dashboard issue. Detected dependencies and active updates are still listed in the Mend developer portal (developer.mend.io), per repository.
- Routine updates wait 3 days after release before Renovate proposes them.
- GitHub Actions are pinned to a full commit SHA, with the version in a comment, and kept up to date that way.
- Risky upgrades are disabled (`enabled: false`), so Renovate opens no PRs or branches for them; they are done manually when chosen:
  - Major updates.
  - Minor updates of packages still on 0.x, where a minor may break.
  - Minor updates of Docker images: for runtimes and databases (php 8.4 to 8.5, mariadb 11.4 to 11.8) these are upgrades to plan. Images on a floating tag such as `php:8.5-fpm` only get patches when they are rebuilt; Renovate does not track those.
  - Minor and major updates of language runtimes (php, python, go).

Anything not listed here is Renovate's default.

## Recognising Renovate PRs

- Branches start with `renovate/`.
- The PR body's table shows the update type of each dependency; group PRs are titled after the group (`all non-major dependencies`).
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

## Moving a repository to another tier

Change the tier name in that repository's `renovate.json`. Renovate picks it up on its next run and closes PRs that the new tier no longer wants.

## Changing a tier

Edit the preset here. Every repository that extends it uses the new version on its next run. Check changes with:

```sh
npx --yes --package renovate -- renovate-config-validator --strict
```

run from a directory where the preset is saved as `renovate.json`.
