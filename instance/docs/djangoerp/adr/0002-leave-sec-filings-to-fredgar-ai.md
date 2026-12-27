# 0002. Leave SEC filings to fredgar-ai instead of porting the EDGAR module

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** web

## Context

The roadmap plans to port an EDGAR app into the ERP (README.md:114, docs/ARCHITECTURE.md:193), with two report types and account helpers waiting for it (reports/models.py:12-14, AGENTS.md:142). fredgar-ai already has the SEC client, the filings, the company facts and a map of accounting concepts, and it refreshes them every week. The port would be a second SEC client in the fleet with its own cache, contact and rate limit. It would also mix two kinds of data: other companies' published figures and the books of the company that runs the ERP.

## Options

- Drop the port. When a comparison with published figures is needed, import it from fredgar-ai's API or its weekly dataset.
- Port it as an optional module, as planned.
- Move the mapping from filings to a chart of accounts into fredgar-ai, as an export the ERP can import.

## Decision

Drop the port. The ERP's job is a company's own books. A comparison report can read fredgar-ai when somebody needs one, and it does not need filings in the ledger's database.

## Consequences

Better: one owner of SEC data in the fleet, and less code beside the ledger. Cost: the mapping work in the old edgar app is not carried over, and a later comparison depends on another service or file.
