# posthog-xe: architecture

> Self-hosted PostHog on the XE node: the pinned hobby Compose stack, env templates, PostgreSQL and ClickHouse backups, monitoring notes and a rollback runbook, as shared fleet infrastructure for the fleet's public web surfaces.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Owner | Approves the deployment, runs it and reads the analytics. |
| Site visitor | Someone who opens a public site of the fleet that has opted in. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| Sites and visitors reach the stack only through the proxy. | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub. This repository calls its shared workflows. |
| Public web surfaces | Public sites and browser apps of the fleet that send analytics with posthog-js. Gitorio is the first candidate. |
| PostHog upstream | The PostHog repository. scripts/fetch-upstream.sh checks out one pinned commit of it. |
| Let's Encrypt | Issues the certificate for the domain the stack is served on. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| Bash | Stack scripts |
| Caddy | Proxy |
| ClickHouse | ClickHouse |
| Files | Backups |
| GitHub Actions | CI |
| PostgreSQL | Postgres |
| Python, Django, Rust | PostHog |
| Redis | Redis |
| Redpanda | Event queue |
| SeaweedFS | Object storage |

## 5. Building blocks

### Landscape

```mermaid
flowchart TB
  n_posthog_xe["posthog-xe"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_owner(["Owner"])
  n_visitor(["Site visitor"])
  n_public_sites["Public web surfaces"]
  n_posthog_upstream["PostHog upstream"]
  n_lets_encrypt["Let's Encrypt"]
  n_posthog_xe -->|"release-please.yml"| n_bamr87_bamr87
  n_visitor -->|"opens"| n_public_sites
  n_public_sites -->|"page views, replays +1"| n_posthog_xe
  n_owner -->|"reads analytics, runs the stack"| n_posthog_xe
  n_posthog_xe -->|"gets a certificate"| n_lets_encrypt
  n_posthog_xe -->|"fetches the pinned commit"| n_posthog_upstream
```

### Containers

```mermaid
flowchart LR
  subgraph n_posthog_xe["posthog-xe"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_stack_tools["Stack scripts<br/><small>Bash</small>"]
    n_proxy["Proxy<br/><small>Caddy</small>"]
    n_posthog["PostHog<br/><small>Python, Django, Rust</small>"]
    n_queue{{"Event queue<br/><small>Redpanda</small>"}}
    n_clickhouse[("ClickHouse<br/><small>ClickHouse</small>")]
    n_db[("Postgres<br/><small>PostgreSQL</small>")]
    n_redis[("Redis<br/><small>Redis</small>")]
    n_object_store[("Object storage<br/><small>SeaweedFS</small>")]
    n_backup_files[("Backups<br/><small>Files</small>")]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_owner(["Owner"])
  n_visitor(["Site visitor"])
  n_public_sites["Public web surfaces"]
  n_posthog_upstream["PostHog upstream"]
  n_lets_encrypt["Let's Encrypt"]
  n_ci -->|"release-please.yml"| n_bamr87_bamr87
  n_visitor -->|"opens"| n_public_sites
  n_public_sites -->|"page views, replays +1"| n_proxy
  n_owner -->|"reads analytics"| n_proxy
  n_owner -->|"runs the stack"| n_stack_tools
  n_proxy -->|"passes requests on"| n_posthog
  n_proxy -->|"gets a certificate"| n_lets_encrypt
  n_posthog -.->|"events"| n_queue
  n_posthog -->|"stores and queries events"| n_clickhouse
  n_posthog -->|"accounts and settings"| n_db
  n_posthog -->|"cache"| n_redis
  n_posthog -->|"recordings"| n_object_store
  n_stack_tools -->|"fetches the pinned commit"| n_posthog_upstream
  n_stack_tools -->|"dumps for backup"| n_db
  n_stack_tools -->|"archives the volume"| n_clickhouse
  n_stack_tools -->|"backups"| n_backup_files
```

### CI components

```mermaid
flowchart LR
  subgraph n_posthog_xe["posthog-xe"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_release["Release"]
    end
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | Automation on GitHub, started by push, pull request, workflow dispatch. | BASH Consulting |
| Stack scripts | Bash | Fetches the pinned PostHog release, writes its settings, starts and stops the stack, checks its health and makes backups. | BASH Consulting |
| Proxy | Caddy | The one door to the stack: serves the PostHog page and takes in events over TLS. | BASH Consulting |
| PostHog | Python, Django, Rust | The analytics product, about 54 containers in all: event capture, processing, session replay and the web page. | BASH Consulting |
| Event queue | Redpanda | Holds events between capture and processing. | BASH Consulting |
| ClickHouse | ClickHouse | Stores events and what is computed from them. It grows with use. | BASH Consulting |
| Postgres | PostgreSQL | Stores PostHog's accounts, project and settings. It is the stack's own server, not the fleet's shared one. | BASH Consulting |
| Redis | Redis | Cache and short-lived state of the stack. | BASH Consulting |
| Object storage | SeaweedFS | Stores session recordings and uploads. | BASH Consulting |
| Backups | Files | Checksummed dumps of Postgres and archives of ClickHouse. The scripts have not run against a live stack yet. | BASH Consulting |

## 6. Runtime

### A visit is recorded

A public site that has opted in sends events to the stack through its one door. See README.md and docs/MONITORING.md. The stack itself is the pinned upstream one.

```mermaid
sequenceDiagram
  autonumber
  actor n_visitor as Site visitor
  participant n_public_sites as Public web surfaces
  participant n_proxy as Proxy
  participant n_posthog as PostHog
  participant n_queue as Event queue
  participant n_clickhouse as ClickHouse
  actor n_owner as Owner
  n_visitor->>n_public_sites: opens a page
  n_public_sites->>n_proxy: sends page views and errors over HTTPS
  n_proxy->>n_posthog: passes them to the capture service
  n_posthog-)n_queue: queues each event
  n_posthog->>n_clickhouse: stores what it has processed
  n_owner->>n_proxy: opens the analytics
  n_posthog->>n_clickhouse: asks for the numbers
```

### Back up the stores

The owner runs two scripts, before an upgrade for example. See scripts/backup-postgres.sh and scripts/backup-clickhouse.sh.

```mermaid
sequenceDiagram
  autonumber
  actor n_owner as Owner
  participant n_stack_tools as Stack scripts
  participant n_db as Postgres
  participant n_clickhouse as ClickHouse
  participant n_backup_files as Backups
  n_owner->>n_stack_tools: runs the two backup scripts
  n_stack_tools->>n_db: dumps every database
  n_stack_tools->>n_clickhouse: pauses the store, archives its volume and starts it again
  n_stack_tools->>n_backup_files: writes each archive under its final name only when it is complete
  n_stack_tools->>n_backup_files: adds a checksum
  n_stack_tools-->>n_owner: where the files are
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | Release → bamr87/bamr87: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Site visitor → Public web surfaces: a caller pretends to be Site visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | Public web surfaces is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Public web surfaces → Proxy: a caller pretends to be Public web surfaces | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | Proxy is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Owner → Proxy: a caller pretends to be Owner | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | Proxy is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Owner → Stack scripts: a caller pretends to be Owner | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Owner → Stack scripts: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Owner → Stack scripts: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Stack scripts is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Proxy → PostHog: a caller pretends to be Proxy | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Proxy → PostHog: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Proxy → PostHog: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Proxy → Let's Encrypt: a caller pretends to be Proxy | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Proxy → Let's Encrypt: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Proxy → Let's Encrypt: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Stack scripts → PostHog upstream: a caller pretends to be Stack scripts | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Stack scripts → PostHog upstream: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Stack scripts → PostHog upstream: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Postgres: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to Postgres cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| disclosure | Object storage: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to Object storage cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| disclosure | Backups: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to Backups cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| tampering | Site visitor → Public web surfaces: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Site visitor → Public web surfaces: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | Public web surfaces → Proxy: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Public web surfaces → Proxy: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | Owner → Proxy: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Owner → Proxy: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Decide how public browsers reach the stack before installing it](adr/0001-public-ingest-door.md) | proposed | 2026-12-26 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| reliability | The event store keeps growing. | The health check fails when less than 15 % of the disk is free (scripts/check-health.sh, DISK_MIN_PCT). |
| safety | Somebody wants to deploy, upgrade, restore or roll back the stack. | Nothing changes without explicit approval of the owner (NFR2, PRD.md:66). |

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| posthog-xe | Self-hosted PostHog on the XE node: the pinned hobby Compose stack, env templates, PostgreSQL and ClickHouse backups, monitoring notes and a rollback runbook, as shared fleet infrastructure for the fleet's public web surfaces. |
| bamr87/bamr87 | The fleet's hub. This repository calls its shared workflows. |
| CI | Automation on GitHub, started by push, pull request, workflow dispatch. |
| Owner | Approves the deployment, runs it and reads the analytics. |
| Site visitor | Someone who opens a public site of the fleet that has opted in. |
| Public web surfaces | Public sites and browser apps of the fleet that send analytics with posthog-js. Gitorio is the first candidate. |
| PostHog upstream | The PostHog repository. scripts/fetch-upstream.sh checks out one pinned commit of it. |
| Let's Encrypt | Issues the certificate for the domain the stack is served on. |
| Stack scripts | Fetches the pinned PostHog release, writes its settings, starts and stops the stack, checks its health and makes backups. |
| Proxy | The one door to the stack: serves the PostHog page and takes in events over TLS. |
| PostHog | The analytics product, about 54 containers in all: event capture, processing, session replay and the web page. |
| Event queue | Holds events between capture and processing. |
| ClickHouse | Stores events and what is computed from them. It grows with use. |
| Postgres | Stores PostHog's accounts, project and settings. It is the stack's own server, not the fleet's shared one. |
| Redis | Cache and short-lived state of the stack. |
| Object storage | Stores session recordings and uploads. |
| Backups | Checksummed dumps of Postgres and archives of ClickHouse. The scripts have not run against a live stack yet. |
