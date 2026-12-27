# 0003. Show the architecture of every repository in one site, here

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** arch, csv-vscoode, label-studio, bashos

## Context

Three repositories have a GitHub Pages site already: `csv-vscoode`, `label-studio` and `bashos`. Seven have none. The architecture, the documents and the decisions of each should be public in one form.

## Options

- One site here with a part for each repository, and a link from each README to its part.
- Arch's workflow in the repositories without a site, and its action in the build of the other three.

## Decision

Start with the first option, because it needs no change in ten repositories. A repository that wants its architecture at its own address, or a report on its pull requests, adds the workflow or the action from this fork.

## Consequences

There is one build and one setting to look after. The site is as current as its last run, so it runs once a week besides every change here. A repository gets no report on its pull requests until it adds the workflow.
