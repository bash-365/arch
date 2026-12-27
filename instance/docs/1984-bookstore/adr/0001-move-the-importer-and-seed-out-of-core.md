# 0001. Move the importer and the demo data out of core

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** core, catalog, inventory

## Context

Eleven parts of the app import each other in one loop. Most of that loop comes from two files that sit in core, the part every other one builds on. The importer for the old SQLite database imports seven other apps (src/bookstore/core/sqlite_import.py:51-60), and the demo data imports three (src/bookstore/core/management/commands/seed.py:21-27). Without them and the commands, only catalog and inventory import each other when they load (src/bookstore/catalog/organize.py:14). The other loops are imports inside functions, such as merging two books, where catalog updates the tables of five other apps itself (src/bookstore/catalog/services.py:328-344). A new table that points to a book is easy to forget there.

## Options

- Move the importer and the demo data to an app of their own that nothing imports, and let each app register how it follows a merge.
- Move the two files only.
- Leave it, and accept the finding with this reason.

## Decision

Move the two files first. It is a small change without effect for users, and core can then be held to importing nothing above it. Do the merge hook when the next table that points to a book is added. inventory/services.py is the better home for the location helpers that organize.py imports, so that loop can wait.

## Consequences

Better: a change in sales or intake no longer touches core, and the loop shrinks to one real pair. Cost: a move of about two files with their tests, and the import paths in the documentation change. The commands keep their names.
