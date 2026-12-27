# 0006. One registry-driven workspace shell for every module

- **Status:** proposed
- **Date:** 2026-11-21
- **Affects:** workspace

## Context

DjangoERP had a REST API for every module, the Django admin for staff, and one purpose-built page (the simulation console). There was no way for an accountant, buyer or planner to work in the modules: no common navigation, no list or detail screens, no way to follow a sales order to its shipment, invoice and journal entries, and nothing that showed what a document did to the ledger or the stock. The request was a common app shell with a consistent navigational framework in which the transactional details and business objects can be seen.

## Options

- **The Django admin, customised** — staff-only, model-centric rather than document-centric, and it writes through `ModelAdmin` rather than the services, so transitions and their postings would bypass the rules the API enforces.
- **A React or Vue single-page app with a bundler** — a Node toolchain in CI and the Docker image, a second dependency tree to pin and audit, and the same API underneath; nothing the screens need requires it.
- **Server-rendered Django templates per module** — a second set of views and permission checks beside the API, which is exactly the duplication the constitution's "inspectable API for everyone" argues against.
- **Hand-written screen definitions without introspection** — thirty-one resources of field lists, choices and permissions copied from the serializers would drift silently.

## Decision

- **A `workspace` app owns the shell.** `/app/` and every path under it serve one template (`workspace/templates/workspace/app.html`, extending `shell.html`); a History-API router in `workspace/static/workspace/js/app.js` renders the page. The shell (header, global search, user chip, role-filtered module navigation, breadcrumbs, toasts and the one JWT sign-in) is in `shell.js`, and the simulation console at `/console/` is now a page of the same shell: it waits for the `erp:ready` event and calls the API through `window.ERPShell`.

## Consequences

- One navigation, one sign-in and one look across every module, the console included; a new viewset shows up in the registry check until it is given a place.
- What a role sees matches the API by construction, because both come from the same permission classes; the tests compare them role by role.
- Any document can be followed end to end (order → shipment → invoice → payment, with each journal entry and stock move) without a new endpoint per document type.
- Nothing to install or build; the page works from `runserver`, Docker and CI alike.
