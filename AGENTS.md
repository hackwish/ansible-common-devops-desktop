# AGENTS.md

Single Ansible Galaxy role (`hackwish.ansible-common-devops-desktop`) that provisions a DevOps desktop (Ubuntu/Mint, some Debian; RHEL is only handled in `tasks/upgrade.yml`). No app code, no test framework — YAML only.

## Verification

- The only safe check is a syntax check (from `.travis.yml`), run from the repo root:
  `ansible-playbook tests/test.yml -i tests/inventory --syntax-check`
- Do NOT run `tests/test.yml` for real — it targets `localhost` and mutates the machine (apt/snap installs).
- No molecule, no pytest, no pre-commit. No lint/CI test besides the syntax check.

## Execution flow

`tasks/main.yml` include-tasks in order: `repos.yml` → `packages.yml` → `upgrade.yml`. Each is tagged, so partial runs work:
- `--tags repos` / `--tags packages` / `--tags upgrade`
- Extra tags exist on individual tasks: `common` (main apt install block), `glab`.

## Gotchas

- **`codename` comes from the environment, not facts.** `defaults/main.yml` sets `codename` via `lookup('env','DISTRIB_CODENAME')`, and `repos.yml` uses `{{ codename }}` in the HashiCorp/Vagrant repo string (and the Exa PPA removal). Without `DISTRIB_CODENAME` exported (e.g. `export DISTRIB_CODENAME=$(lsb_release -sc)`), those repo tasks fail at runtime. `--syntax-check` will NOT catch this.
- The role is Ubuntu/Debian-centric. `packages.yml` and `repos.yml` assume `apt`/`snap`/`gem` and shell curl installers; only `upgrade.yml` branches to `yum` for RedHat.
- Many tasks remove/deprecate things by setting `state: absent` (e.g. Sublime repo, Exa PPA) or by commenting the package out in the list.

## Conventions

- Disabled tools/repos are left as commented-out lines inside the YAML (that is the repo's change mechanism), not deleted — check git history for examples.
- Releases are automated with semantic-release on push to `master`/`main` (`.github/workflows/actions.yml`, `.releaserc.yml`). Commit messages MUST be conventional commits (`fix(...)`, `feat(...)`, etc.) or CI skips/fails the release. `master` is the default branch.
- Commit scope style: `fix(packages): ...`, `fix(repos): ...`, `fix(tasks): ...`.
