# 0012. One public site on GitHub Pages, made from the documents in the repository

- **Status:** proposed
- **Date:** 2026-12-24
- **Affects:** Public site, site

## Context

The documents were readable only on GitHub, among the files for contributors. The hub's docs system gives a command-line project one site on GitHub Pages, made with MkDocs, whose home page is its front door. It also asks that every page has one home.

Material for MkDocs gets security fixes until 5 May 2027. Its authors now work on Zensical, which reads the same `mkdocs.yml` but has no support for MkDocs hooks and runs only some plugins.

## Options

- **Astro Starlight, as in label-studio**: a second toolchain (Node) for a Python repository, and not what the hub's docs system names for this kind. Rejected.
- **Zensical today**: still at version 0.1. Rejected for now.
- **Jekyll with the fleet's theme**: the hub keeps it for sites and articles, not for guides. Rejected.

## Decision

1. **The site is Material for MkDocs**, in `site/`, published by `.github/workflows/site.yml` through GitHub's Pages actions. The repository's Pages source is "GitHub Actions".
2. **The documents stay where they are.** `site/build.py` copies a fixed list of them, resolves their links, and makes the lists of commands and labs from their sources. It is a plain script, not a hook or a plugin, so that moving to Zensical is a change of one command.
3. **The list is a choice, not a mirror.** Drafts, decision records, plans and instructions for the maintainer's own machines stay on GitHub.

## Consequences

- A person who is not a contributor has a place to start, with search.
- A document is written once. The site and GitHub cannot disagree.

- MkDocs and GitHub read some Markdown differently. `build.py` evens out what the documents use today: nested lists, lists right under a paragraph, neighbouring quotes.
- The theme's end of life sets a date for the move to Zensical: before May 2027.
