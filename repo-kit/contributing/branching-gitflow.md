## Branches

This repository keeps a `develop` branch for integration; `main` holds released versions.

| Branch | Purpose | From | Merged into |
|---|---|---|---|
| `main` | Released versions, default branch. No direct pushes. | - | - |
| `develop` | Finished work waiting for the next release. Changes only through pull requests. | `main` | `main` at release |
| `feature/<issue>-<slug>` | A feature | `develop` | `develop` |
| `fix/<issue>-<slug>` | A bug fix | `develop` | `develop` |
| `task/<issue>-<slug>` | A task (refactor, docs, CI ...) | `develop` | `develop` |
| `hotfix/<issue>-<slug>` | Urgent fix to a released version | `main` | `main`, then `main` into `develop` |

- Branch names are lowercase with `-`. Branches linked to an issue start with its number:
  `fix/42-uart-overrun`. Other branches use a short name that says what they do:
  `task/template-update`.
- Pull requests target `develop`; only hotfixes target `main`.
- When the closing commit of an issue reaches `develop`, the issue gets the `on develop` label;
  it is closed when `develop` is merged into `main`.
- A release is a merge of `develop` into `main` (merge commit, not squash), followed by a tag
  `vX.Y.Z` on `main` and a GitHub Release with generated notes.
