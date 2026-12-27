# 0003. bashOS by BASH Consulting is a fork of Omarchy, kept current by an AI-assisted upstream sync

- **Status:** proposed
- **Date:** 2026-11-01

## Context

ADR 0002 built bashOS as an Omarchy-*style* layer on Debian 13 with its own mkosi image. That layer works: forge ran it in place, then booted its image from USB on real hardware. The first run as an everyday machine showed where the effort was going, though. The human side (a desktop worth sitting at, settings reachable everywhere, monitor rotation, remote keyboard and mouse) was all being rebuilt from parts (`cage`, `foot`, `wlr-randr`, `wayvnc`), and every one of those parts already exists, finished, in Omarchy.

What Omarchy is today (4.0.6, MIT):

## Options

- **Extension layer on unmodified Omarchy** (this ADR's first draft, the same day): least upkeep, but bashOS could only change what Omarchy's themes, hooks and plugins expose. The maintainer chose to diverge technically. Rejected.
- **A fork synced by hand:** the same freedom, but nobody can read 100+ upstream commits a fortnight per repo. Rejected in favour of the AI layer.
- **Keep Debian, borrow the UX:** most work, least reuse. Rejected.
- **Keep both** (Omarchy desktop, Debian server edition): double the OS maintenance. Rejected in favour of retiring Debian now.

## Decision

1. **bashOS forks Omarchy.** The fork is the maintainer's existing `bamr87/amrchy`, extended for bashOS. It may diverge technically anywhere bashOS needs it to: the runtime, the managed OpenCode engine and its policy contract, the Harness Console service, the shared tmux console, the desktop's menus and settings.
2. **An AI layer keeps it current with upstream** (amrchy#1). Sync is *merge, then diverge*: upstream is merged onto a sync branch, so git keeps it as an ancestor and each sync brings only what's new.
  - `bin/upstream-sync` does the mechanical half (`status`, `plan`, `merge`, `decline`, `check`, `finish`).

## Consequences

**Negative / risks**
- **Hardware:** Omarchy targets modern laptops and desktops. forge's GTX 660 runs Hyprland on nouveau, which can't reclock that card. The spike (#74) is the gate.
- **Rolling release:** Arch updates can break things on a dev box that also serves the harness. Omarchy's btrfs + snapper snapshots are the rollback; `omarchy update` is the controlled path.
- **Full-disk install:** encrypted by default and takes the disk (or its free space). Moving forge's internal disk to Omarchy needs an off-box backup first, as ADR 0002 already required.
