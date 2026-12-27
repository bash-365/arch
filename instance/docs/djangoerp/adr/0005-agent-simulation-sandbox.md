# 0005. An agent simulation sandbox that drives the ERP through its services

- **Status:** proposed
- **Date:** 2026-11-20
- **Affects:** simulation

## Context

The request was an ERP that simulates a time-scaled, non-deterministic economy driven by small, low-cost AI agents acting as resources at every level (direct and indirect labor, overhead, management, machines, maintenance), with the financial reporting backbone as the guardrail, a console that shows everything live, and controls for what-ifs such as adding a production line. Four forces shape it: the books must stay true (the constitution's invariants are non-negotiable), an AI agent must never be able to corrupt them, runs must be explainable and comparable, and the system must work offline and for free when no model is available.

## Options

- **A separate simulator posting raw ORM rows or journal entries** — rejected: it would bypass the invariants this repo exists to keep.
- **LLM agents emitting free-form tool calls against the API** — rejected for now: costlier, slower and harder to bound; bounded policy reviews give the model the economically meaningful choices at a fraction of the calls.
- **Multiple scenarios per database with tagged postings** — rejected: the report generators aggregate the whole ledger, so tagging would mean forking every generator.
- **Raw HTTP to the Messages API** — rejected in favor of the official SDK (typed errors, retries, credential resolution).
- **A React/Vite console** — deferred: the README roadmap ports `amrs-django`'s React frontend; the console stays a plain client until then.

## Decision

- **A new `simulation` app, writing only through services.** Agents call the same service functions as the API, each as its own Django user, so every existing invariant, idempotency key and audit event applies to them unchanged. The app owns agent configuration, decisions, capacity (`ProductionLine`, `ProductionJob`), the payables subledger and analytics snapshots; it adds one optional parameter to the core (ADR 0002).
- **Sandbox-only.** `settings.SIMULATION_SANDBOX` (on in dev, off in prod) gates every write path. One scenario per database, because the books are shared.

## Consequences

- An AI agent can only choose bounded numbers and options; what reaches the ledger is a service call with the ERP's own validation, so a model's mistake is a bad business decision, never a broken book.
- Every number in the console traces from a decision to a document to journal lines.
- Experiments are reproducible and isolate the effect of a change.
- The heuristic driver needs no key or network, so tests and CI exercise the whole economy.

- `anthropic` becomes a runtime dependency (imported only when a Claude brain runs).
