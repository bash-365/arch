# bash-365.com: architecture

> BASH Consulting's website at bash-365.com — a content site the content atlas already tracks, now checked out in the hub too.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Visitor | A small business that looks for IT help. |
| Consultant | Writes content and approves what the agents draft. |
| AI client | An agent that asks the brain before it changes a repository of the organization. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| The site never calls the model itself. Keys live in the functions or in Azure settings (AGENTS.md, Conventions). | error |
| The site and the VS Code extension are independent projects (AGENTS.md, What this repo is). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub: shared workflows, standards and the registry of projects. |
| bamr87/zer0-CMS | The content platform. Its reusable workflows check the site and publish its posts. |
| bamr87/zer0-mistakes | The Jekyll theme the site is rendered with. |
| Azure Static Web Apps | Serves the site and runs its functions on the same host. |
| GitHub Pages | Second copy of the site, kept for a DNS rollback. |
| Anthropic API | Claude models behind the chat and the content lanes. |
| GitHub API | Holds the repository, its pull requests and its issues. The chat files a visitor's problem report there as an issue. |
| PostHog Cloud | Usage analytics for the site. |
| LinkedIn and X | Where the scheduled lanes publish posts. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| JavaScript, Azure Functions | bash-365-api |
| Jekyll | jekyll |
| Python | bash-brain |
| TypeScript, VS Code extension | prompt-orchestrator |

## 5. Building blocks

### Landscape

```mermaid
flowchart TB
  n_bash_365_com["bash-365.com"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_zer0_cms["bamr87/zer0-CMS"]
  n_bamr87_zer0_mistakes["bamr87/zer0-mistakes"]
  n_visitor(["Visitor"])
  n_consultant(["Consultant"])
  n_ai_client(["AI client"])
  n_azure_swa["Azure Static Web Apps"]
  n_github_pages["GitHub Pages"]
  n_anthropic_api["Anthropic API"]
  n_github["GitHub API"]
  n_posthog["PostHog Cloud"]
  n_social["LinkedIn and X"]
  n_bash_365_com -->|"theme"| n_bamr87_zer0_mistakes
  n_bash_365_com -->|"standard-ci.yml, fleet-conformance.yml +2"| n_bamr87_bamr87
  n_bash_365_com -->|"zer0-linkedin.yml, zer0-x.yml +1"| n_bamr87_zer0_cms
  n_visitor -->|"reads, asks the chat"| n_bash_365_com
  n_consultant -->|"runs prompts on a file, merges drafts +1"| n_bash_365_com
  n_ai_client -->|"asks for rules and a work order"| n_bash_365_com
  n_bash_365_com -->|"is served by, runs on +1"| n_azure_swa
  n_bash_365_com -->|"is also built by"| n_github_pages
  n_bash_365_com -->|"sends page events from the browser"| n_posthog
  n_bash_365_com -->|"asks for an answer, drafts articles"| n_anthropic_api
  n_bash_365_com -->|"files an issue, reads activity and directives +1"| n_github
  n_bash_365_com -->|"publishes posts"| n_social
  n_consultant -->|"reviews and merges pull requests"| n_github
  n_github -.->|"starts workflows on push and pull request"| n_bash_365_com
```

### Containers

```mermaid
flowchart LR
  subgraph n_bash_365_com["bash-365.com"]
    n_bash_365_api["bash-365-api<br/><small>JavaScript, Azure Functions</small>"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_jekyll["jekyll<br/><small>Jekyll</small>"]
    n_prompt_orchestrator["prompt-orchestrator<br/><small>TypeScript, VS Code extension</small>"]
    n_bash_brain["bash-brain<br/><small>Python</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_zer0_cms["bamr87/zer0-CMS"]
  n_bamr87_zer0_mistakes["bamr87/zer0-mistakes"]
  n_visitor(["Visitor"])
  n_consultant(["Consultant"])
  n_ai_client(["AI client"])
  n_azure_swa["Azure Static Web Apps"]
  n_github_pages["GitHub Pages"]
  n_anthropic_api["Anthropic API"]
  n_github["GitHub API"]
  n_posthog["PostHog Cloud"]
  n_social["LinkedIn and X"]
  n_jekyll -->|"theme"| n_bamr87_zer0_mistakes
  n_ci -->|"standard-ci.yml, fleet-conformance.yml +2"| n_bamr87_bamr87
  n_ci -->|"zer0-linkedin.yml, zer0-x.yml +1"| n_bamr87_zer0_cms
  n_visitor -->|"reads, asks the chat"| n_jekyll
  n_consultant -->|"runs prompts on a file"| n_prompt_orchestrator
  n_consultant -->|"merges drafts, sets switches"| n_ci
  n_ai_client -->|"asks for rules and a work order"| n_bash_brain
  n_jekyll -->|"sends chat and reports, in the Azure build"| n_bash_365_api
  n_jekyll -->|"is served by"| n_azure_swa
  n_jekyll -->|"is also built by"| n_github_pages
  n_jekyll -->|"sends page events from the browser"| n_posthog
  n_bash_365_api -->|"asks for an answer"| n_anthropic_api
  n_bash_365_api -->|"files an issue"| n_github
  n_bash_365_api -->|"runs on"| n_azure_swa
  n_ci -->|"deploys the site and the functions"| n_azure_swa
  n_ci -->|"drafts articles"| n_anthropic_api
  n_ci -->|"publishes posts"| n_social
  n_bash_brain -->|"reads the repository's rules and data"| n_jekyll
  n_ci -->|"reads activity and directives, opens pull requests"| n_github
  n_ci -->|"builds the site"| n_jekyll
  n_consultant -->|"reviews and merges pull requests"| n_github
  n_github -.->|"starts workflows on push and pull request"| n_ci
```

### bash-365-api components

```mermaid
flowchart TB
  subgraph n_bash_365_com["bash-365.com"]
    subgraph n_bash_365_api["bash-365-api"]
      n_bash_365_api_functions["functions<br/><small>JavaScript</small>"]
      n_bash_365_api_lib["lib<br/><small>JavaScript</small>"]
    end
    n_jekyll["jekyll<br/><small>Jekyll</small>"]
  end
  n_azure_swa["Azure Static Web Apps"]
  n_anthropic_api["Anthropic API"]
  n_github["GitHub API"]
  n_bash_365_api_functions --> n_bash_365_api_lib
  n_jekyll -->|"sends chat and reports, in the Azure build"| n_bash_365_api
  n_bash_365_api -->|"asks for an answer"| n_anthropic_api
  n_bash_365_api -->|"files an issue"| n_github
  n_bash_365_api -->|"runs on"| n_azure_swa
```

### CI components

```mermaid
flowchart TB
  subgraph n_bash_365_com["bash-365.com"]
    subgraph n_ci["CI"]
      n_wf_azure_swa["Azure Static Web Apps"]
      n_wf_brain_refresh["Brain refresh"]
      n_wf_build_validate["Build &amp; validate"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_conformance["Conformance"]
      n_wf_content_gardener["Content gardener"]
      n_wf_content_loop["Content loop"]
      n_wf_content_review["Content review (weekly)"]
      n_wf_linkedin_publish["LinkedIn publish"]
      n_wf_linkedin_revisit["LinkedIn revisit (weekly review)"]
      n_wf_linkedin_token_health["LinkedIn token health"]
      n_wf_linkedin_weekly["LinkedIn weekly feature"]
      n_wf_markdown_oneline["markdown-oneline"]
      n_wf_pr_to_upstream["PR to upstream (amr-bash)"]
      n_wf_preacher["Preacher (weekly doctrine)"]
      n_wf_release["Release"]
      n_wf_site_health["Site health"]
      n_wf_verify["Verify"]
      n_wf_x_publish["X publish"]
      n_wf_x_token_health["X token health"]
      n_wf_zer0_doctor["zer0 doctor"]
    end
    n_jekyll["jekyll<br/><small>Jekyll</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_zer0_cms["bamr87/zer0-CMS"]
  n_consultant(["Consultant"])
  n_azure_swa["Azure Static Web Apps"]
  n_anthropic_api["Anthropic API"]
  n_github["GitHub API"]
  n_social["LinkedIn and X"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_conformance -->|"fleet-conformance.yml"| n_bamr87_bamr87
  n_wf_linkedin_publish -->|"zer0-linkedin.yml"| n_bamr87_zer0_cms
  n_wf_linkedin_token_health -->|"zer0-linkedin.yml"| n_bamr87_zer0_cms
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_verify -->|"fleet-verify.yml"| n_bamr87_bamr87
  n_wf_x_publish -->|"zer0-x.yml"| n_bamr87_zer0_cms
  n_wf_x_token_health -->|"zer0-x.yml"| n_bamr87_zer0_cms
  n_wf_zer0_doctor -->|"zer0-doctor.yml"| n_bamr87_zer0_cms
  n_consultant -->|"merges drafts, sets switches"| n_ci
  n_ci -->|"deploys the site and the functions"| n_azure_swa
  n_ci -->|"drafts articles"| n_anthropic_api
  n_ci -->|"publishes posts"| n_social
  n_ci -->|"reads activity and directives, opens pull requests"| n_github
  n_ci -->|"builds the site"| n_jekyll
  n_github -.->|"starts workflows on push and pull request"| n_ci
```

### jekyll components

```mermaid
flowchart TB
  subgraph n_bash_365_com["bash-365.com"]
    n_bash_365_api["bash-365-api<br/><small>JavaScript, Azure Functions</small>"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    subgraph n_jekyll["jekyll"]
      n_jekyll_case_studies["case-studies<br/><small>Jekyll collection</small>"]
      n_jekyll_posts["posts<br/><small>Jekyll collection</small>"]
      n_jekyll_services["services<br/><small>Jekyll collection</small>"]
      n_jekyll_toolkit["toolkit<br/><small>Jekyll collection</small>"]
    end
    n_bash_brain["bash-brain<br/><small>Python</small>"]
  end
  n_bamr87_zer0_mistakes["bamr87/zer0-mistakes"]
  n_visitor(["Visitor"])
  n_azure_swa["Azure Static Web Apps"]
  n_github_pages["GitHub Pages"]
  n_posthog["PostHog Cloud"]
  n_jekyll -->|"theme"| n_bamr87_zer0_mistakes
  n_visitor -->|"reads, asks the chat"| n_jekyll
  n_jekyll -->|"sends chat and reports, in the Azure build"| n_bash_365_api
  n_jekyll -->|"is served by"| n_azure_swa
  n_jekyll -->|"is also built by"| n_github_pages
  n_jekyll -->|"sends page events from the browser"| n_posthog
  n_bash_brain -->|"reads the repository's rules and data"| n_jekyll
  n_ci -->|"builds the site"| n_jekyll
```

### prompt-orchestrator components

```mermaid
flowchart TB
  subgraph n_bash_365_com["bash-365.com"]
    subgraph n_prompt_orchestrator["prompt-orchestrator"]
      n_prompt_orchestrator_chatintegration["chatIntegration<br/><small>TypeScript</small>"]
      n_prompt_orchestrator_extension["extension<br/><small>TypeScript</small>"]
      n_prompt_orchestrator_promptexplorer["promptExplorer<br/><small>TypeScript</small>"]
      n_prompt_orchestrator_promptmanager["promptManager<br/><small>TypeScript</small>"]
    end
  end
  n_consultant(["Consultant"])
  n_prompt_orchestrator_extension --> n_prompt_orchestrator_chatintegration
  n_prompt_orchestrator_extension --> n_prompt_orchestrator_promptexplorer
  n_prompt_orchestrator_extension --> n_prompt_orchestrator_promptmanager
  n_prompt_orchestrator_promptexplorer --> n_prompt_orchestrator_promptmanager
  n_consultant -->|"runs prompts on a file"| n_prompt_orchestrator
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| bash-365-api | JavaScript, Azure Functions | Functions beside the site: they pass chat to Claude and file a visitor's report as an issue. They hold the keys and limit each address. | BASH Consulting |
| CI | GitHub Actions | GitHub Actions: checks, both deploys, and the lanes that draft articles and publish to LinkedIn and X. | BASH Consulting |
| jekyll | Jekyll | The public site of BASH Consulting: services, articles and tools. The container is for local work. | BASH Consulting |
| prompt-orchestrator | TypeScript, VS Code extension | VS Code extension that runs the prompts in .github/prompts/ on a file, through Copilot Chat or the editor's language models. | BASH Consulting |
| bash-brain | Python | The organization's knowledge and rules as a searchable vault, for a person on the command line or an agent over MCP. Read-only over MCP. | BASH Consulting |

## 6. Runtime

### A visitor asks the chat and reports a problem

The functions hold the keys, so the browser never sees one. Files: api/src/functions/chat.js, api/src/functions/github.js, api/src/lib/gate.js.

```mermaid
sequenceDiagram
  autonumber
  actor n_visitor as Visitor
  participant n_jekyll as jekyll
  participant n_bash_365_api as bash-365-api
  participant n_bash_365_api_functions as functions
  participant n_bash_365_api_lib as lib
  participant n_anthropic_api as Anthropic API
  participant n_github as GitHub API
  n_visitor->>n_jekyll: types a question in the chat
  n_jekyll->>n_bash_365_api: POST /api/chat with the messages
  n_bash_365_api_functions->>n_bash_365_api_lib: checks the origin, the rate and the size
  n_bash_365_api->>n_anthropic_api: sends the messages with a fixed model and a token limit
  n_anthropic_api-->>n_bash_365_api: streams the answer
  n_bash_365_api-->>n_jekyll: passes the stream on
  n_jekyll->>n_bash_365_api: POST /api/github/issue, after the visitor confirms a report
  n_bash_365_api->>n_github: files the issue with the label from-chat
  n_bash_365_api-->>n_jekyll: the address and number of the issue
```

### The content loop writes an article and it goes live

A script decides what to write, a model writes it and a person merges it. Files: .github/workflows/content-loop.yml, scripts/loop/plan.py, docs/content-loop.md, .github/workflows/azure-swa.yml.

```mermaid
sequenceDiagram
  autonumber
  participant n_wf_content_loop as Content loop
  participant n_github as GitHub API
  participant n_anthropic_api as Anthropic API
  actor n_consultant as Consultant
  participant n_wf_azure_swa as Azure Static Web Apps
  participant n_jekyll as jekyll
  participant n_azure_swa as Azure Static Web Apps
  n_wf_content_loop->>n_github: every day: counts open loop pull requests, reads recent work and editorial directives
  n_wf_content_loop->>n_anthropic_api: asks for one new article or one improvement
  n_anthropic_api-->>n_wf_content_loop: the text, which the content checks then judge
  n_wf_content_loop->>n_github: opens one pull request, with a record of the run
  n_consultant->>n_github: reviews and merges
  n_github-)n_wf_azure_swa: push to main
  n_wf_azure_swa->>n_jekyll: builds the site with the Azure settings
  n_wf_azure_swa->>n_azure_swa: deploys the pages and the functions
```

### A merged draft goes to LinkedIn

Merging a draft is the approval. It then waits for a slot. Files: .github/workflows/linkedin-publish.yml, zer0.json (distribution.linkedin).

```mermaid
sequenceDiagram
  autonumber
  actor n_consultant as Consultant
  participant n_github as GitHub API
  participant n_wf_linkedin_publish as LinkedIn publish
  participant n_bamr87_zer0_cms as bamr87/zer0-CMS
  participant n_social as LinkedIn and X
  n_consultant->>n_github: merges a draft under drafts/linkedin/
  n_github-)n_wf_linkedin_publish: push to main, and again at the hours of the slots
  n_wf_linkedin_publish->>n_bamr87_zer0_cms: runs the shared publishing workflow on this repository's drafts
  n_wf_linkedin_publish->>n_social: posts one draft when a slot is open
  n_wf_linkedin_publish->>n_github: commits the ledger and the draft's new status
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | jekyll → bamr87/zer0-mistakes: a caller pretends to be jekyll | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | jekyll → bamr87/zer0-mistakes: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | jekyll → bamr87/zer0-mistakes: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bamr87/zer0-mistakes is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | CI → bamr87/bamr87: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | CI → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | CI → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Conformance → bamr87/bamr87: a caller pretends to be Conformance | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Conformance → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Conformance → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | LinkedIn publish → bamr87/zer0-CMS: a caller pretends to be LinkedIn publish | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | LinkedIn publish → bamr87/zer0-CMS: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | LinkedIn publish → bamr87/zer0-CMS: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | LinkedIn token health → bamr87/zer0-CMS: a caller pretends to be LinkedIn token health | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | LinkedIn token health → bamr87/zer0-CMS: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | LinkedIn token health → bamr87/zer0-CMS: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Release → bamr87/bamr87: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Verify → bamr87/bamr87: a caller pretends to be Verify | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Verify → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Verify → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | X publish → bamr87/zer0-CMS: a caller pretends to be X publish | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | X publish → bamr87/zer0-CMS: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | X publish → bamr87/zer0-CMS: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | X token health → bamr87/zer0-CMS: a caller pretends to be X token health | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | X token health → bamr87/zer0-CMS: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | X token health → bamr87/zer0-CMS: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | zer0 doctor → bamr87/zer0-CMS: a caller pretends to be zer0 doctor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | zer0 doctor → bamr87/zer0-CMS: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | zer0 doctor → bamr87/zer0-CMS: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Visitor → jekyll: a caller pretends to be Visitor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | jekyll is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Consultant → prompt-orchestrator: a caller pretends to be Consultant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Consultant → prompt-orchestrator: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Consultant → prompt-orchestrator: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | prompt-orchestrator is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Consultant → CI: a caller pretends to be Consultant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Consultant → CI: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Consultant → CI: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | CI is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | AI client → bash-brain: a caller pretends to be AI client | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | AI client → bash-brain: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | AI client → bash-brain: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bash-brain is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | jekyll → bash-365-api: a caller pretends to be jekyll | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | bash-365-api is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | jekyll → Azure Static Web Apps: a caller pretends to be jekyll | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | jekyll → Azure Static Web Apps: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | jekyll → Azure Static Web Apps: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Azure Static Web Apps is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | jekyll → GitHub Pages: a caller pretends to be jekyll | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | jekyll → GitHub Pages: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | jekyll → GitHub Pages: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | GitHub Pages is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | jekyll → PostHog Cloud: a caller pretends to be jekyll | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | PostHog Cloud is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | bash-365-api → Azure Static Web Apps: a caller pretends to be bash-365-api | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-365-api → Azure Static Web Apps: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-365-api → Azure Static Web Apps: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bash-brain → jekyll: a caller pretends to be bash-brain | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bash-brain → jekyll: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bash-brain → jekyll: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | CI → jekyll: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | CI → jekyll: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | CI → jekyll: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Consultant → GitHub API: a caller pretends to be Consultant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | GitHub API is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | GitHub API → CI: a caller pretends to be GitHub API | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | GitHub API → CI: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | GitHub API → CI: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | CI is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Visitor → jekyll: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Visitor → jekyll: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | jekyll → bash-365-api: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | jekyll → bash-365-api: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | jekyll → PostHog Cloud: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | jekyll → PostHog Cloud: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | bash-365-api → Anthropic API: a caller pretends to be bash-365-api | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | bash-365-api → Anthropic API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | bash-365-api → Anthropic API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | bash-365-api → GitHub API: a caller pretends to be bash-365-api | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | bash-365-api → GitHub API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | bash-365-api → GitHub API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | CI → Azure Static Web Apps: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | CI → Azure Static Web Apps: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | CI → Azure Static Web Apps: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | CI → Anthropic API: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | CI → Anthropic API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | CI → Anthropic API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | CI → LinkedIn and X: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | CI → LinkedIn and X: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | CI → LinkedIn and X: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | CI → GitHub API: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | CI → GitHub API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | CI → GitHub API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | Consultant → GitHub API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Consultant → GitHub API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Record architecture decisions](adr/0001-record-architecture-decisions.md) | accepted | – |
| [The org brain lives in the site repository, read in place](adr/0002-org-brain-in-the-site-repository.md) | proposed | 2026-11-27 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| cost | One address sends chat request after chat request. | It is refused after 20 requests in 60 seconds, and after 3 reports in 10 minutes (api/src/functions/chat.js:51, api/src/functions/github.js:43). |
| cost | The content loop writes one piece. | At most 10 US dollars and 60 turns for each run (.github/workflows/content-loop.yml:266). |
| interaction | Pull requests of the content loop wait for the person who reviews them. | The loop opens no more while 2 are open (_data/loop/config.yml:33). |

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| bash-365.com | BASH Consulting's website at bash-365.com — a content site the content atlas already tracks, now checked out in the hub too. |
| bamr87/bamr87 | The fleet's hub: shared workflows, standards and the registry of projects. |
| bamr87/zer0-CMS | The content platform. Its reusable workflows check the site and publish its posts. |
| bamr87/zer0-mistakes | The Jekyll theme the site is rendered with. |
| bash-365-api | Functions beside the site: they pass chat to Claude and file a visitor's report as an issue. They hold the keys and limit each address. |
| CI | GitHub Actions: checks, both deploys, and the lanes that draft articles and publish to LinkedIn and X. |
| jekyll | The public site of BASH Consulting: services, articles and tools. The container is for local work. |
| prompt-orchestrator | VS Code extension that runs the prompts in .github/prompts/ on a file, through Copilot Chat or the editor's language models. |
| Visitor | A small business that looks for IT help. |
| Consultant | Writes content and approves what the agents draft. |
| AI client | An agent that asks the brain before it changes a repository of the organization. |
| Azure Static Web Apps | Serves the site and runs its functions on the same host. |
| GitHub Pages | Second copy of the site, kept for a DNS rollback. |
| Anthropic API | Claude models behind the chat and the content lanes. |
| GitHub API | Holds the repository, its pull requests and its issues. The chat files a visitor's problem report there as an issue. |
| PostHog Cloud | Usage analytics for the site. |
| LinkedIn and X | Where the scheduled lanes publish posts. |
| bash-brain | The organization's knowledge and rules as a searchable vault, for a person on the command line or an agent over MCP. Read-only over MCP. |
