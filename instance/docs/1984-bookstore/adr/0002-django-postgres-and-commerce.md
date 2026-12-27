# 0002. Django and Postgres under the shop, and one order model for every channel

- **Status:** proposed
- **Date:** 2026-12-15

## Context

1984 Bookstore was a single-shop tool: one Python package on FastAPI, a plain-DOM web app, and SQLite with hand-written migrations, run on a machine in the shop. It declared deviations from the fleet's database standard on the grounds that there was one writer and no server to run, and said to revisit them "if multi-store or concurrent-writer use arrives".

## Options

- **Keep FastAPI and move to SQLAlchemy and Alembic on Postgres.** Less churn in the API layer, but accounts, sessions, CSRF, an admin, server-rendered pages and email would all be bespoke code to write and secure. Rejected by the maintainer in favour of Django.
- **Build the shop inside the fleet's Django ERP (djangoerp).** Its inventory, sales and double-entry books are close to what a shop needs, but a used-book shop's unit is a unique copy with a provenance, not a quantity of a product, and coupling the two would tie both to each other's release cycle.
- **Shopify as the whole store, this repo as a sync tool.** Fewer parts, but the marketplaces, the till, the cards' history and the library would still need this system of record, and Shopify would own the customer relationship. Shopify stays one channel among several.

## Decision

1. **Django 6.1 on Postgres 18.** The package becomes a Django project (`src/bookstore`, apps `core accounts catalog inventory sales intake enrich market library analytics staff`, later `storefront channels`). Postgres replaces SQLite with generated migrations (UPS-OPS-30/31); `pgvector` holds embeddings, `pg_trgm` serves typo-tolerant search, and full-text search uses weighted `tsvector`s (books, kept by `catalog.services.reindex`; book pages, a generated column). Redis is the cache, the rate-limit store and Celery's broker. The read-only Open Library mirror stays a SQLite file: it is a 29 GB lookup table built from dumps, not the shop's data.

## Consequences

- The database refuses a double sale, whichever channels race for a copy.
- The fleet's database deviations (UPS-OPS-30/31) are retired; the remaining ones (the search cursor, CSV exports, the mono font stack) are unchanged.
- Accounts, sessions, CSRF, an admin back office, sitemaps and email come from Django rather than bespoke code.
- Search improves: weighted ranking, stemming, accent-insensitivity and trigram typo matching in the database.

- The shop needs a Postgres and a Redis to run, where one file used to do. On a laptop, `docker compose up` starts both. The tests need a Postgres too, which `tools/test.sh` starts in Docker.
