# bash-365 fleet: architecture

> Every public repository of the bash-365 organization, and what each takes from the others and from outside.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Visitor | A small business that looks for IT help, or somebody who uses one of the tools. |
| Maintainer | Looks after the repositories, and approves what agents propose. |
| AI agent | Works on a repository after it has read what the rules and the design are. |

## 2. Constraints

_Add constraints to the model. They are also checked on every change._

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub, bamr87/bamr87: the framework this organization's control plane is built with, and the shared workflows that its repositories call. |
| Extension marketplaces | The Visual Studio Marketplace and Open VSX, where people install the two extensions from. |
| Microsoft Azure | Where the website, the review copy of the bookstore and the coming platform run. |
| bamr87/zer0-mistakes | The Jekyll theme of the website. |

## 4. Solution strategy

_Set `technology` on the containers._

## 5. Building blocks

### Who uses what

```mermaid
flowchart LR
  n_1984_bookstore["1984-bookstore<br/><small>django, python</small>"]
  n_bash_365_apex["bash-365-apex<br/><small>html, github-pages</small>"]
  n_bash_365_com["bash-365.com<br/><small>python, jekyll</small>"]
  n_bashos["bashos<br/><small>python, langgraph, opencode, ai</small>"]
  n_csv_vscoode["csv-vscoode<br/><small>typescript, vscode</small>"]
  n_djangoerp["djangoerp<br/><small>django, python</small>"]
  n_hub[".github"]
  n_label_studio["label-studio<br/><small>typescript, vscode</small>"]
  n_infra["infra<br/><small>opentofu, azure</small>"]
  n_posthog_xe["posthog-xe<br/><small>docker-compose, posthog, clickhouse, postgresql</small>"]
  n_arch["arch<br/><small>python, fastapi, react, typescript</small>"]
  n_visitor(["Visitor"])
  n_maintainer(["Maintainer"])
  n_agent(["AI agent"])
  n_marketplaces["Extension marketplaces"]
  n_azure["Microsoft Azure"]
  n_theme["bamr87/zer0-mistakes"]
  n_visitor -->|"types the address without www"| n_bash_365_apex
  n_visitor -->|"reads the website"| n_bash_365_com
  n_visitor -->|"installs an extension"| n_marketplaces
  n_bash_365_apex -->|"sends visitors on to it"| n_bash_365_com
  n_bash_365_com -->|"theme"| n_theme
  n_bash_365_com -->|"is hosted there"| n_azure
  n_1984_bookstore -->|"review copy"| n_azure
  n_infra -->|"describes the platform"| n_azure
  n_csv_vscoode -->|"publishes the extension"| n_marketplaces
  n_label_studio -->|"publishes the extension"| n_marketplaces
  n_maintainer -->|"lists repositories"| n_hub
  n_maintainer -->|"reviews designs and decisions"| n_arch
  n_agent -->|"asks the org brain for rules and notes"| n_bash_365_com
  n_agent -->|"asks how a repository is built"| n_arch
  n_arch -->|"which repositories there are"| n_hub
```

### What the repositories share

```mermaid
flowchart TB
  n_1984_bookstore["1984-bookstore<br/><small>django, python</small>"]
  n_bash_365_apex["bash-365-apex<br/><small>html, github-pages</small>"]
  n_bash_365_com["bash-365.com<br/><small>python, jekyll</small>"]
  n_bashos["bashos<br/><small>python, langgraph, opencode, ai</small>"]
  n_csv_vscoode["csv-vscoode<br/><small>typescript, vscode</small>"]
  n_djangoerp["djangoerp<br/><small>django, python</small>"]
  n_framework["bamr87/bamr87"]
  n_hub[".github"]
  n_label_studio["label-studio<br/><small>typescript, vscode</small>"]
  n_infra["infra<br/><small>opentofu, azure</small>"]
  n_posthog_xe["posthog-xe<br/><small>docker-compose, posthog, clickhouse, postgresql</small>"]
  n_theme["bamr87/zer0-mistakes"]
  n_1984_bookstore -->|"shared CI"| n_framework
  n_bash_365_apex -->|"shared CI"| n_framework
  n_bash_365_com -->|"shared CI"| n_framework
  n_bashos -->|"shared CI"| n_framework
  n_csv_vscoode -->|"shared CI"| n_framework
  n_djangoerp -->|"shared CI"| n_framework
  n_hub -->|"framework"| n_framework
  n_label_studio -->|"shared CI"| n_framework
  n_bash_365_apex -->|"sends visitors on to it"| n_bash_365_com
  n_bash_365_com -->|"theme"| n_theme
```

## 6. Runtime

_Add flows to the model to show how the parts work together._

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | 1984-bookstore → bamr87/bamr87: a caller pretends to be 1984-bookstore | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | 1984-bookstore → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | 1984-bookstore → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bash-365-apex → bamr87/bamr87: a caller pretends to be bash-365-apex | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-365-apex → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-365-apex → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bash-365.com → bamr87/bamr87: a caller pretends to be bash-365.com | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-365.com → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-365.com → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bashos → bamr87/bamr87: a caller pretends to be bashos | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bashos → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bashos → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | csv-vscoode → bamr87/bamr87: a caller pretends to be csv-vscoode | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | csv-vscoode → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | csv-vscoode → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | djangoerp → bamr87/bamr87: a caller pretends to be djangoerp | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | djangoerp → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | djangoerp → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | .github → bamr87/bamr87: a caller pretends to be .github | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | .github → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | .github → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | label-studio → bamr87/bamr87: a caller pretends to be label-studio | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | label-studio → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | label-studio → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Visitor → bash-365-apex: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Visitor → bash-365-apex: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Visitor → bash-365-apex: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bash-365-apex is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Visitor → bash-365.com: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Visitor → bash-365.com: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Visitor → bash-365.com: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bash-365.com is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Visitor → Extension marketplaces: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Visitor → Extension marketplaces: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Visitor → Extension marketplaces: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Extension marketplaces is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | bash-365.com → bamr87/zer0-mistakes: a caller pretends to be bash-365.com | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-365.com → bamr87/zer0-mistakes: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-365.com → bamr87/zer0-mistakes: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bash-365.com → Microsoft Azure: a caller pretends to be bash-365.com | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-365.com → Microsoft Azure: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-365.com → Microsoft Azure: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | 1984-bookstore → Microsoft Azure: a caller pretends to be 1984-bookstore | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | 1984-bookstore → Microsoft Azure: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | 1984-bookstore → Microsoft Azure: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | infra → Microsoft Azure: a caller pretends to be infra | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | infra → Microsoft Azure: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | infra → Microsoft Azure: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | csv-vscoode → Extension marketplaces: a caller pretends to be csv-vscoode | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | csv-vscoode → Extension marketplaces: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | csv-vscoode → Extension marketplaces: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | label-studio → Extension marketplaces: a caller pretends to be label-studio | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | label-studio → Extension marketplaces: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | label-studio → Extension marketplaces: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Maintainer → .github: a caller pretends to be Maintainer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Maintainer → .github: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Maintainer → .github: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | .github is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Maintainer → arch: a caller pretends to be Maintainer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Maintainer → arch: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Maintainer → arch: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | arch is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | AI agent → bash-365.com: a caller pretends to be AI agent | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | AI agent → bash-365.com: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | AI agent → bash-365.com: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bash-365.com is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | AI agent → arch: a caller pretends to be AI agent | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | AI agent → arch: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | AI agent → arch: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | arch is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Install arch as a fork that only adds a folder](adr/0001-arch-in-a-fork.md) | proposed | 2026-12-26 |
| [Keep one list of the organization's repositories](adr/0002-one-list-of-repositories.md) | proposed | 2026-12-26 |
| [Show the architecture of every repository in one site, here](adr/0003-one-architecture-site.md) | proposed | 2026-12-26 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| maintainability | A repository changes, and its design does not. | `tools/instance.sh refresh` names every difference, in all repositories. |
| security | Somebody registers a private repository. | Nothing of it gets here: the code is read without anybody's credentials (tools/instance.sh). |

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| 1984-bookstore | Scan, catalog, track, search, organize and analyze a bookstore's stock: barcode and inventory-card intake, Open Library matching with a review queue, a web app and an API. |
| bash-365-apex | Client-side redirect from the bash-365.com apex domain to www, served by GitHub Pages for BASH Consulting. |
| bash-365.com | BASH Consulting's website, the pipeline that drafts its content, and the org brain: what agents ask before they change a repository of the organization. |
| bashos | Terminal-first AI runtime that routes Claude slash commands through a LangGraph kernel onto the OpenCode engine. |
| csv-vscoode | CSV Grid Editor: a VS Code extension that edits CSV and TSV files in a spreadsheet grid, with Excel-style filters, SQL queries and re-runnable pipelines. |
| djangoerp | Modular Django REST ERP: double-entry accounting, inventory, purchasing, sales, manufacturing and MRP planning. |
| bamr87/bamr87 | The fleet's hub, bamr87/bamr87: the framework this organization's control plane is built with, and the shared workflows that its repositories call. |
| .github | BASH Consulting's control plane: the registry of the organization's repositories, its settings and its profile. |
| label-studio | Label Studio: offline VS Code extension to read, preview, create, merge and deploy ZPL II and EPL2 thermal labels. |
| infra | OpenTofu for BASH Consulting's IaaS platform, which is Azure today. |
| posthog-xe | Self-hosted PostHog on the XE node: the pinned hobby Compose stack, env templates, PostgreSQL and ClickHouse backups, monitoring notes and a rollback runbook. |
| arch | The organization's installation of arch, a fork that only adds these designs. It reads every repository and publishes one site about all of them. |
| Visitor | A small business that looks for IT help, or somebody who uses one of the tools. |
| Maintainer | Looks after the repositories, and approves what agents propose. |
| AI agent | Works on a repository after it has read what the rules and the design are. |
| Extension marketplaces | The Visual Studio Marketplace and Open VSX, where people install the two extensions from. |
| Microsoft Azure | Where the website, the review copy of the bookstore and the coming platform run. |
| bamr87/zer0-mistakes | The Jekyll theme of the website. |
