# 0005. The bootable bashOS is Amrchy plus the bashOS layer, and amrchy lives in this repo

- **Status:** proposed
- **Date:** 2026-11-13
- **Affects:** bashos

## Context

ADR 0003 made bashOS a fork of Omarchy (`bamr87/amrchy`) and named its ISO the image, but left two things open. The one-os epic asked the first outright: is bashOS the Debian image of ADR 0002, the branded Amrchy build, or both? The second was how the fork and this repo fit together: until now they were two repositories with no shared build.

What was found when the two were put together:

- amrchy's `main` never received its first upstream sync. PR #2 merged the sync (Omarchy quattro@175e63b6, 625 changes) into the `upstream-sync-tool` branch seconds after PR #1 had merged that branch into `main`.

## Options

- **A submodule** (`amrchy/` as a pinned pointer): no size cost and the sync untouched, but two pull requests for every cross-cutting change, and `--recursive` clones. Offered; the maintainer chose the subtree.
- **A full history merge:** bashos takes in all 6,640 commits (1.2 GB, which the hub would carry too), `bamr87/amrchy` is archived and the sync moves here. The most complete merge, and rejected as the heaviest.
- **Fold `main` as it stood:** the September tree, which the November builder rejects. Rejected once the missing sync was found.
- **bashOS as packages in Omarchy's repository** (a `bashos` PKGBUILD in `omarchy-pkgs`): the stock builder only builds the framework's own three packages from local source. It stays a later option for updates through pacman.

## Decision

1. **amrchy is folded into this repo as `amrchy/`, a squashed git subtree of `bamr87/amrchy`.** It is one commit, with none of Omarchy's 6,640. `bamr87/amrchy` stays the fork of record, and its daily AI upstream sync keeps running there. `bashos os amrchy pull` brings it in, and `bashos os amrchy push BRANCH` sends changes made here back as a pull request there. The tree folded is amrchy's `main` merged with its sync branch, conflict-free: Omarchy 175e63b6 plus the fork's own files. Landing that same merge on `bamr87/amrchy` is a pull request there.

## Consequences

**Negative / risks**
- **Size:** `amrchy/` is 212 MB, 86 MB of it theme intro videos. Every later pull that changes media adds to this repo's history, and to the hub's, which vendors bashos.
- **Two places to change the framework:** a change made here must go back to `bamr87/amrchy` (`bashos os amrchy push`), or the next pull conflicts with it.
- **Builder drift:** the ISO builder is pinned to the framework's upstream base. Each amrchy upstream sync must move `os/iso/iso.conf` with it, or the builder rejects the tree.
