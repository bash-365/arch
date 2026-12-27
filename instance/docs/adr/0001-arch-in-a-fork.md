# 0001. Install arch as a fork that only adds a folder

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** arch, .github

## Context

The maintainer asked for arch in this organization, with the organization's own designs. Rule 10 of the org's operating rules says that shared things are used by reference, and that a deliberate fork is declared. The hub's ADR 0011 prefers instances without a copy of the code too.

## Options

- A fork that adds the folder `instance/` and changes nothing else.
- The designs in `bash-365/.github`, and arch used by reference from there.
- The designs in `bamr87/arch`, with those of the rest of the fleet.

## Decision

Take the first option, and declare it here. The studio, the command line, the checks and the site work without any setting, because the folder is in the place where they look.

## Consequences

The fork has to be synced to get what is new, which cannot conflict as long as only `instance/` is changed here. A change to arch itself goes to bamr87/arch. If a copy of the code turns out to be one repository too many, `instance/` can move to `bash-365/.github` as it is.
