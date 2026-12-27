# 0002. Keep one list of the organization's repositories

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** .github, bash-365.com, infra, posthog-xe, arch

## Context

The organization has 11 public repositories. The registry in `bash-365/.github` lists 7 of them: not `posthog-xe`, `infra` and `arch`, nor itself. `_data/org/repos.yml` in `bash-365/bash-365.com`, which the org brain reads, lists 6: not `1984-bookstore`, `djangoerp`, `infra`, `posthog-xe` and `arch`. An agent that asks about one of the missing ones gets no answer.

## Options

- The registry in `bash-365/.github` is the list. The brain reads it, and keeps only what is its own, such as the sources of a repository.
- Two lists, and a check that they name the same repositories.

## Decision

Take the first option. First add the missing rows: a pull request for `infra` is open already.

## Consequences

A new repository is registered once, and the brain, the console and this landscape all know it. The brain's reader has to learn the format of the registry.
