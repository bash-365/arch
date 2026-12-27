# 0006. Boot review and the boot screen are a standard-library bashOS package that runs before the virtualenv

- **Status:** proposed
- **Date:** 2026-12-13
- **Affects:** boot

## Context

bashOS's machine, the X870E desktop, runs SteamOS today. A SteamOS update dropped the MT7927's firmware, its Bluetooth retried the missing file about 49,000 times and wedged until a power drain, the kernel phase of every boot grew from 4 to 68 seconds, and SteamOS's 50 MB journal rotated most of it away before anyone looked. Two scripts written on the box (a boot review and a boot screen) found and showed all of it: they captured each boot before rotation, checked it, alerted once, and after each boot opened the machine's monitors and a one-screen report on its display.

## Options

- **Keep it as scripts on the machine** — what existed; no review, no tests, no other machine benefits, and nothing survives a reinstall.
- **Plain bash in `os/`** — the layer's own style, but parsing journal JSON, medians and TOML in bash means `jq` and much more code; and it would still need the layer, which SteamOS can't take.
- **A module in the Typer CLI on the full virtualenv** — the natural home for a command, but the timer would then depend on the very environment it should be able to report broken.
- **A Textual desktop app** — the desktop is a view of the kernel and only runs where bashOS's desktop runs; a "Boot" app reading the same captures can come later.

## Decision

- **A standard-library package.** `src/bashos/boot/` imports nothing outside Python's standard library (dbus-python is an optional extra on KDE, imported where needed). A test enforces it.
- **It runs before the virtualenv.** `bin/bashos` dispatches `boot` the way it dispatches `chui`, `os` and `one-os`: `python3 -m bashos.boot` with the source tree on `PYTHONPATH`. The Typer `bashos boot` command forwards to the same `main()`. Units call `/usr/local/bin/bashos boot …`, which reaches that path.

## Consequences

- Every bashOS machine gets a record of each boot that survives journal rotation, one alert per bad boot, and a report on its screen; a machine's specifics are a settings file, diffable and portable.
- It keeps working when the virtualenv is broken, the network is down, or only the system Python exists.
- SteamOS machines get it today, from a checkout, with the same units a bashOS install uses.
- The startup inventory (`bashos boot doc`) is generated, and every capture keeps a copy, so a startup change shows up as a diff between boots.

- A second Python entry point besides the Typer CLI, with its own argument parsing (argparse), kept in step by the passthrough test.
