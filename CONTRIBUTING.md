# Contributing to Custos

Thanks for your interest. This document covers what every contributor needs to know before opening a PR. The conventions here apply to every repo in the `custos` org.

## Quick reference

| Rule | Where it's enforced |
|---|---|
| PR title is a Conventional Commit (e.g. `feat: add X`, `fix: do Y`, `feat!: breaking Z`) | CI lint check |
| DCO sign-off on every commit (`git commit -s`) | DCO check on each PR |
| Signed commits (SSH or GPG) | Required by branch protection on `main` |
| Squash-merge only, linear history | Required by branch protection on `main` |
| CODEOWNERS approval | Required by branch protection on `main` |
| All CI checks pass | Required by branch protection on `main` |

## Setting up your environment

The recommended path is the devcontainer in [`custos-bringup`](https://github.com/NCKU-custos/custos-bringup/tree/main/.devcontainer).

```bash
git clone https://github.com/NCKU-custos/custos-bringup.git
cd custos-bringup
# Open in VS Code: "Reopen in Container"
# Or with the devcontainer CLI:
devcontainer up --workspace-folder .
```

For local-only setup without the devcontainer, target **Ubuntu 26.04** and **ROS2 Lyrical**. See [ADR 0011](https://github.com/NCKU-custos/custos-bringup/blob/main/docs/adr/0011-ros2-lyrical.md).

## Signing commits

Required on `main` for every repo. Set up SSH signing (recommended):

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Then upload your SSH key to GitHub as a **signing key** (separate from auth keys): https://github.com/settings/ssh/new.

## Sign-off (DCO)

Every commit needs a `Signed-off-by:` trailer asserting the [Developer Certificate of Origin](https://developercertificate.org/). Use the `-s` flag:

```bash
git commit -s -m "feat: add custom detector"
```

This appends:

```
Signed-off-by: Your Name <your.email@example.com>
```

The email must match a verified email on your GitHub account.

## Conventional Commits

The PR title is the commit message that lands on `main` (squash-merge). It must follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>[optional scope][!]: <description>

[optional body]
```

Types we use: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`.

Use `!` for breaking changes (`feat!: rename Detection.confidence to score`).

## Branch naming

```
<your-username>/<short-description>
```

e.g. `alice/add-imu-calibration`. Keeps `git log --all` readable and supports filtering by author.

## What to test

- Run `colcon test` locally before opening the PR.
- If your change touches `custos-interfaces`, expect the pre-merge consumer build to rebuild every consumer against your branch. Allow extra CI time.
- For sim/hardware changes, document manual test steps in the PR body.

## License of contributions

By submitting a PR, you agree your contribution is licensed under the Apache 2.0 license (the repo's outbound license) and you attest to the DCO. See [ADR 0007](https://github.com/NCKU-custos/custos-bringup/blob/main/docs/adr/0007-conventional-commits-dco.md).

## Where to ask questions

- **Open a GitHub Discussion** in the relevant repo for design questions.
- **Open an issue** for a concrete bug or feature request.
- **Read the ADRs** in [`custos-bringup/docs/adr`](https://github.com/NCKU-custos/custos-bringup/tree/main/docs/adr) for "why is the project set up this way?" questions.

## Issue triage

Issues opened through a template start with the **`triage`** label automatically, and blank issues are disabled — so new issues land *unsorted*, not unlabeled. `triage` is the backlog: things nobody has sorted yet, not a status.

To triage an issue, do one of:

- **Convert it** — replace `triage` with the labels that fit (`bug`, `enhancement`, …) and an assignee; `gh issue transfer` it if it belongs in another repo.
- **Close it** — duplicate, won't-fix, or already answered (point to the duplicate or an ADR).

Either way, **remove the `triage` label**: that is what takes the issue out of the backlog. An issue still carrying `triage` is still waiting to be sorted.
