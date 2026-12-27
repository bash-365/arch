# 0008. A production-grade ERP in the bashOS ecosystem, reached only through its public contract

- **Status:** proposed
- **Date:** 2026-12-14
- **Affects:** accounts

## Context

DjangoERP is moving to the `bash-365` organization, beside bashOS, and the maintainer has asked for it to become a production-grade, open-source enterprise application within the bashOS ecosystem. Two questions are hard to reverse once code depends on the answers:

1. **What "production grade" commits the project to.** The plan lists seven bars (controlled books, secure defaults, operability, an enterprise data model, integrability, measured performance, adoptability) and measures the gap against each. Without a recorded bar, "production grade" drifts into whatever the next pull request happens to harden.

## Options

- **Embed DjangoERP in bashOS (shared process or database).** Rejected: it couples the books to the agent runtime's releases and widens what an agent can touch, the opposite of bashOS's own rule that the AI loops' reach must not grow unseen.
- **MCP only, no CLI.** Rejected: bashOS's broker prefers a local CLI, which costs far fewer tokens than an MCP round-trip, and a CLI is also what an operator scripts.
- **Postpone the boundary until P3.** Rejected: P0's API versioning and P1's approvals both depend on knowing that agents are clients with scoped keys.

## Decision

1. **The bar.** DjangoERP's releases are held to the seven bars in docs/plan/production-grade.md, carried in the PRD as NFR4 to NFR10. A phase of the plan is done only when its "done when" column holds on `main`.
2. **A separate service.** DjangoERP stays its own deployable: its own process, its own PostgreSQL database, and configuration only from the environment. bashOS, the workspace shell, BASH's other products and outside tools are all clients.
3. **One public contract, and nothing else.** Clients reach DjangoERP only through:
  - the versioned REST API (OpenAPI 3);
  - the event outbox and signed webhooks;
  - an `erp` CLI over the API;
  - an MCP server over the same services;

## Consequences

- A company's books are insulated from the release cycle of the agent runtime, and the reverse holds too. Either can be upgraded, replaced or run without the other.
- Every capability built for bashOS (CLI, MCP, specs) is available to any other tool, which serves the constitution's open-commons mission.
- The invariants have one enforcement point, the services behind the API, however many clients there are.
- The plan's phases have a shared definition of done.

- More surface to keep stable: a versioned API, an event catalog, a CLI and an MCP server each need compatibility rules and tests.
