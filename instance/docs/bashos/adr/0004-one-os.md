# 0004. one-os lives in bashos: one tool to build, boot, manage and deploy machines

- **Status:** proposed
- **Date:** 2026-11-13
- **Affects:** oneos_harness

## Context

bashOS has two operating systems of its own: the Debian 13 mkosi image in `os/image/` (ADR 0002) and the Omarchy fork `bamr87/amrchy` (ADR 0003). Each has its own way onto a disk: `dd` by hand for the first, an ISO not yet built for the second.

## Options

- **Keep it a separate repository:** two places to change for every OS bashOS ships, and the image builders here could not use its harness without a submodule. Rejected.
- **Merge it into `os/`:** `os/` is one specific OS layer that ADR 0003 retires; one-os is the delivery method for any OS. Rejected.
- **Keep the `oneusb` identifiers and rename only the directory:** cheaper today, a permanent mismatch between the name people say and the commands they type. Rejected while the only media in existence are two cards.

## Decision

1. **`one-usb` moves into this repo as `one-os/`.** It is copied as it stood on 2026-11-13 (the one commit plus the uncommitted SteamOS, netboot and field-report work). There was no history worth a subtree merge.
2. **The name is one-os, everywhere.** Tools are `oneos-*` (`oneos-vm`, `oneos-install`, `oneos-restock`, `oneos-steamos`, …), the Python package is `oneos_harness`, environment variables are `ONEOS_*`, and the home-base ISO is `oneos-lightos.iso`.

## Consequences

**Negative / risks**
- The repo grows by about 130 files and 3 MB (mostly documentation screenshots).
- Media made before the rename still carry `oneusb` names: their home base has `oneusb-*` tools, and the SteamOS install of 2026-11-12 has a unit called `oneusb-nm-guard.service`. Sticks are rebuilt from code, so the fix is to reflash.
- The documentation screenshots under `one-os/docs/images/` still show the old name until `make -C one-os docs-screenshots` is run.
- one-os's imported documents are hard-wrapped, unlike the rest of this repo (recorded under **Standard deviations** in AGENTS.md).
