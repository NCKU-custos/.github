<!--
  Title must be a Conventional Commit (feat:, fix:, docs:, refactor:, breaking with !).
  Title becomes the commit message on main (squash-merge).
-->

## Summary

<!-- One or two sentences on what changed and why. -->

## Motivation

<!-- What problem does this solve? Link to issue if applicable. -->
<!-- If this is a wire-format change in custos-interfaces, note whether it's
     a breaking change and which consumers need coordinated bumps. -->

## Test plan

<!-- Checklist of how this was tested. -->
- [ ] Unit tests pass (`colcon test`)
- [ ] Lint passes (`ruff`, `clang-format`)
- [ ] If touching custos-interfaces: pre-merge consumer build is green
- [ ] If touching launch/devcontainer: manually verified workspace builds and brings up

## ADR

<!-- If this change reflects a new architectural decision, link the ADR. If it
     contradicts an existing ADR, link the old ADR and the new one that supersedes it. -->

## Checklist

- [ ] Commits are signed (`git config commit.gpgsign true`)
- [ ] Commits are DCO-signed off (`git commit -s`)
- [ ] PR title is a Conventional Commit
- [ ] CHANGELOG.md will be updated automatically by release-please — do not edit manually
