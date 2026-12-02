# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories, used with the hosted Mend Renovate app.

## Tiers

| Preset | For | What Renovate does |
| --- | --- | --- |
| `tier-a` | Deployed, with CI | Weekly batch early on Monday (Europe/Warsaw). Minor and patch updates are grouped into one PR and merge themselves once CI passes. Weekly lock file maintenance, also automerged. Majors get their own PR and wait for a human. |
| `tier-b` | Deployed, little or no CI | Monthly batch on the 1st. Minor and patch updates grouped into one PR, majors separate. Nothing automerges. |
| `tier-c` | Alive but rarely touched | Security fixes only. No routine version updates. |

`default.json` points at `tier-c`, so a repository that extends this preset without naming a tier gets only security fixes.

All tiers share `base.json`:

- Dependency Dashboard issue in each repository.
- Security fixes (GitHub vulnerability alerts and OSV) are raised immediately, ignoring the schedule and the release-age wait. In `tier-a`, minor and patch security fixes automerge like any other non-major update.
- Routine updates wait 3 days after release before Renovate proposes them.
- GitHub Actions updates are grouped into their own PR, raised after everything else.
- At most 5 open Renovate PRs per repository (security fixes don't count), at most 4 new ones per hour.

## PR markers

- Branches start with `renovate/`.
- Every PR has the `dependencies` label.
- PRs that Renovate will automerge have the `automerge` label (only in `tier-a`).
- Major updates have the `major` label; security fixes have the `security` label and `[SECURITY]` in the title.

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
