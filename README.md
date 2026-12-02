# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories, used with the hosted Mend Renovate app.

## Tiers

| Preset | For | What Renovate does |
| --- | --- | --- |
| `tier-a` | Deployed, with CI | Weekly batch early on Monday (UTC). Minor and patch updates are grouped into one PR and merge themselves once CI passes. Weekly lock file maintenance, also automerged. |
| `tier-b` | Deployed, little or no CI | Monthly batch on the 1st (UTC). Minor and patch updates grouped into one PR. Nothing automerges. |
| `tier-c` | Alive but rarely touched | Security fixes only. No routine version updates. |

`default.json` points at `tier-c`, so a repository that extends this preset without naming a tier gets only security fixes.

All tiers share `base.json`, which builds on Renovate's `config:recommended`:

- Dependency Dashboard issue in each repository.
- Routine updates wait 3 days after release before Renovate proposes them.
- Major updates need approval: Renovate lists them on the Dependency Dashboard and opens a PR only once its checkbox is ticked. They never automerge.
- Security fixes, from GitHub's vulnerability alerts (Dependabot alerts must be enabled), are raised immediately: no schedule, no release-age wait, no dashboard approval, even for majors. In `tier-a`, minor and patch security fixes automerge like any other non-major update. `tier-c` turns off the OSV source that `security:only-security-updates` would add, so GitHub's alerts stay the only source.

`tier-a` and `tier-b` treat minor updates of packages still on 0.x (where a minor may break) like majors: dashboard approval first, then a PR of their own outside the non-major group, never automerged. Patch updates of 0.x packages are routine.

Anything not listed here is Renovate's default.

## Recognising Renovate PRs

- Branches start with `renovate/`.
- The PR body's table shows the update type of each dependency; group PRs are titled after the group (`all non-major dependencies`), majors usually as `Update <dependency> to v<major>`.
- Security fixes have `[SECURITY]` in the title.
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
