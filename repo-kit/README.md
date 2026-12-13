# Repository kit

Files that are **not** inherited from this `.github` repository. Copy them into the
repositories that need them.

| File | Copy to | Purpose |
|---|---|---|
| `contributing/` | repository root | `CONTRIBUTING.md` template and modules, see [contributing/README.md](contributing/README.md) |
| `.github/workflows/on-develop.yml` | `.github/workflows/` | `on develop` label for issues whose closing commit is on `develop` |
| `.github/workflows/on-develop-with-project.yml` | `.github/workflows/` | Same, plus project Status (use instead of the previous one) |
| `.github/workflows/project-auto-add.yml` | `.github/workflows/` | Adds new issues and pull requests to a project |
| `.github/dependabot.yml` | `.github/` | Weekly updates of the actions used by the workflows. ⚠️ Needs the `dependencies` label (tier `advanced`). |
| `.github/release.yml` | `.github/` | Categories for generated release notes. ⚠️ Needs the `breaking change` and `dependencies` labels (tier `advanced`). |
| `kicad.gitignore`, `rtl.gitignore` | append to `.gitignore` | Files that must not be committed. A starting point: adapt it to the repository (remove rules it already has, or that hide folders it commits). |

Workflows that use a project need the `PROJECT_TOKEN` secret (classic PAT with the `project`
scope, plus `repo` for private repositories).
