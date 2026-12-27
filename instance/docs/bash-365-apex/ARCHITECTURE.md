# bash-365-apex: architecture

> Client-side redirect from the bash-365.com apex domain to www, served by GitHub Pages for BASH Consulting.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Visitor | Types bash-365.com without www. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| The pages are served as they are committed. No pipeline builds or changes them (AGENTS.md, Conventions). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub: shared workflows, standards and the registry of projects. |
| GitHub Pages | Serves the redirect pages for the bare domain. |
| bash-365/bash-365.com | The site at www.bash-365.com. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| HTML, JavaScript | redirect |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_bash_365_apex["bash-365-apex"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_visitor(["Visitor"])
  n_github_pages["GitHub Pages"]
  n_bash_365_bash_365_com["bash-365/bash-365.com"]
  n_bash_365_apex -->|"standard-ci.yml, fleet-conformance.yml +2"| n_bamr87_bamr87
  n_visitor -->|"opens the bare domain"| n_bash_365_apex
  n_bash_365_apex -->|"sends the browser on"| n_bash_365_bash_365_com
  n_bash_365_apex -->|"is served by"| n_github_pages
```

### Containers

```mermaid
flowchart TB
  subgraph n_bash_365_apex["bash-365-apex"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_redirect["redirect<br/><small>HTML, JavaScript</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_visitor(["Visitor"])
  n_github_pages["GitHub Pages"]
  n_bash_365_bash_365_com["bash-365/bash-365.com"]
  n_ci -->|"standard-ci.yml, fleet-conformance.yml +2"| n_bamr87_bamr87
  n_visitor -->|"opens the bare domain"| n_redirect
  n_redirect -->|"sends the browser on"| n_bash_365_bash_365_com
  n_redirect -->|"is served by"| n_github_pages
```

### CI components

```mermaid
flowchart TB
  subgraph n_bash_365_apex["bash-365-apex"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_conformance["Conformance"]
      n_wf_release["Release"]
      n_wf_verify["Verify"]
    end
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_conformance -->|"fleet-conformance.yml"| n_bamr87_bamr87
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_verify -->|"fleet-verify.yml"| n_bamr87_bamr87
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | GitHub Actions: the fleet's checks. There is nothing to build. | BASH Consulting |
| redirect | HTML, JavaScript | Two static pages that send every path on bash-365.com to the same path on www.bash-365.com. | BASH Consulting |

## 6. Runtime

### A visitor without www ends up on the site

GitHub Pages serves main as it is, without a build. Files: index.html, 404.html, CNAME.

```mermaid
sequenceDiagram
  autonumber
  actor n_visitor as Visitor
  participant n_redirect as redirect
  participant n_bash_365_bash_365_com as bash-365/bash-365.com
  n_visitor->>n_redirect: opens bash-365.com/some/page
  n_redirect-->>n_visitor: 404.html, with a script that replaces the address
  n_redirect->>n_bash_365_bash_365_com: the same page on www.bash-365.com
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | CI → bamr87/bamr87: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | CI → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | CI → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Conformance → bamr87/bamr87: a caller pretends to be Conformance | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Conformance → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Conformance → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Release → bamr87/bamr87: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Verify → bamr87/bamr87: a caller pretends to be Verify | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Verify → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Verify → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Visitor → redirect: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Visitor → redirect: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Visitor → redirect: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | redirect is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | redirect → bash-365/bash-365.com: a caller pretends to be redirect | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | bash-365/bash-365.com is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | redirect → GitHub Pages: a caller pretends to be redirect | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | redirect → GitHub Pages: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | redirect → GitHub Pages: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | GitHub Pages is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | redirect → bash-365/bash-365.com: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | redirect → bash-365/bash-365.com: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Record architecture decisions](adr/0001-record-architecture-decisions.md) | accepted | – |

## 10. Quality

_Add quality scenarios with a measure._

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| bash-365-apex | Client-side redirect from the bash-365.com apex domain to www, served by GitHub Pages for BASH Consulting. |
| bamr87/bamr87 | The fleet's hub: shared workflows, standards and the registry of projects. |
| CI | GitHub Actions: the fleet's checks. There is nothing to build. |
| Visitor | Types bash-365.com without www. |
| GitHub Pages | Serves the redirect pages for the bare domain. |
| bash-365/bash-365.com | The site at www.bash-365.com. |
| redirect | Two static pages that send every path on bash-365.com to the same path on www.bash-365.com. |
