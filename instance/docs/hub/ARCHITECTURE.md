# .github: architecture

> BASH Consulting's control plane: the registry of the organization's repositories, its settings and its profile, as an instance of the bamr87 framework.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Maintainer | Registers repositories, and runs the console on their own computer. |
| Visitor | Opens the organization's page on GitHub. |

## 2. Constraints

_Add constraints to the model. They are also checked on every change._

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The framework this instance is built with: its console, checks and shared workflows. |
| Console | The framework's console, started with this repository as its data (`FLEET_HOME`). |
| arch | The architecture studio of the organization. It reads the registry to know which repositories there are. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| Markdown | Organization profile |
| YAML | Registry, Settings overlay |

## 5. Building blocks

### Landscape

```mermaid
flowchart TB
  n_github[".github"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_maintainer(["Maintainer"])
  n_visitor(["Visitor"])
  n_console["Console"]
  n_arch["arch"]
  n_github -->|"instance-check.yml"| n_bamr87_bamr87
  n_maintainer -->|"lists a repository"| n_github
  n_maintainer -->|"looks after the repositories"| n_console
  n_visitor -->|"sees who this is and what there is"| n_github
  n_console -->|"which repositories to show, what is different here"| n_github
  n_console -->|"is a part of it"| n_bamr87_bamr87
  n_arch -->|"which repositories to describe"| n_github
```

### Containers

```mermaid
flowchart TB
  subgraph n_github[".github"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_registry[("Registry<br/><small>YAML</small>")]
    n_overlay[("Settings overlay<br/><small>YAML</small>")]
    n_profile["Organization profile<br/><small>Markdown</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_maintainer(["Maintainer"])
  n_visitor(["Visitor"])
  n_console["Console"]
  n_arch["arch"]
  n_ci -->|"instance-check.yml"| n_bamr87_bamr87
  n_maintainer -->|"lists a repository"| n_registry
  n_maintainer -->|"looks after the repositories"| n_console
  n_visitor -->|"sees who this is and what there is"| n_profile
  n_profile -->|"its list of projects"| n_registry
  n_console -->|"which repositories to show"| n_registry
  n_console -->|"what is different here"| n_overlay
  n_console -->|"is a part of it"| n_bamr87_bamr87
  n_ci -->|"compares it with the framework"| n_registry
  n_ci -->|"looks for settings that are not known"| n_overlay
  n_arch -->|"which repositories to describe"| n_registry
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | Automation on GitHub, started by schedule, pull request, workflow dispatch. | BASH Consulting |
| Registry | YAML | Every repository this fleet lists: _data/projects.yml. | BASH Consulting |
| Settings overlay | YAML | What differs from the framework's defaults: who owns the repositories, and which version of the framework is used: _data/fleet.yml. | BASH Consulting |
| Organization profile | Markdown | The front page of the organization on GitHub: profile/README.md. Its list of projects is generated from the registry. | BASH Consulting |

## 6. Runtime

### Register a repository

The registry is the one list. What others show is made from it. Files: _data/projects.yml, .github/workflows/instance-check.yml, README.md.

```mermaid
sequenceDiagram
  autonumber
  actor n_maintainer as Maintainer
  participant n_registry as Registry
  participant n_wf_instance_check as instance-check
  participant n_profile as Organization profile
  participant n_arch as arch
  n_maintainer->>n_registry: adds a row in a pull request
  n_wf_instance_check->>n_registry: checks that the row is well formed and agrees with the framework
  n_maintainer->>n_profile: generates the list of projects again
  n_arch-)n_registry: makes a design for the new repository at the next refresh
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | instance-check → bamr87/bamr87: a caller pretends to be instance-check | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | instance-check → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | instance-check → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Maintainer → Registry: a caller pretends to be Maintainer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Maintainer → Registry: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Maintainer → Registry: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Registry is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Maintainer → Console: a caller pretends to be Maintainer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Maintainer → Console: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Maintainer → Console: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Console is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Visitor → Organization profile: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Visitor → Organization profile: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Visitor → Organization profile: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Organization profile is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Organization profile → Registry: a caller pretends to be Organization profile | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Organization profile → Registry: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Organization profile → Registry: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Registry is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Console → Registry: a caller pretends to be Console | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Console → Registry: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Console → Registry: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Registry is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Console → Settings overlay: a caller pretends to be Console | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Console → Settings overlay: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Console → Settings overlay: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Settings overlay is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Console → bamr87/bamr87: a caller pretends to be Console | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Console → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Console → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bamr87/bamr87 is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | arch → Registry: a caller pretends to be arch | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | arch → Registry: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | arch → Registry: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Registry is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |

## 9. Decisions

_No decision is recorded._

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| maintainability | The framework or this instance changes. | A check says within a week, and on every pull request, what has drifted apart (.github/workflows/instance-check.yml). |

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| .github | BASH Consulting's control plane: the registry of the organization's repositories, its settings and its profile, as an instance of the bamr87 framework. |
| bamr87/bamr87 | The framework this instance is built with: its console, checks and shared workflows. |
| CI | Automation on GitHub, started by schedule, pull request, workflow dispatch. |
| Maintainer | Registers repositories, and runs the console on their own computer. |
| Visitor | Opens the organization's page on GitHub. |
| Registry | Every repository this fleet lists: _data/projects.yml. |
| Settings overlay | What differs from the framework's defaults: who owns the repositories, and which version of the framework is used: _data/fleet.yml. |
| Organization profile | The front page of the organization on GitHub: profile/README.md. Its list of projects is generated from the registry. |
| Console | The framework's console, started with this repository as its data (`FLEET_HOME`). |
| arch | The architecture studio of the organization. It reads the registry to know which repositories there are. |
