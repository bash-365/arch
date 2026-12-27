# label-studio: architecture

> Label Studio: offline VS Code extension to read, preview, create, merge and deploy ZPL II and EPL2 thermal labels.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Label author | Writes, previews and prints labels in VS Code, for a warehouse, a shop or a product. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| The pure layer is compiled into the webview, so it never imports VS Code, files or the network. So it uses no module that does (AGENTS.md:72-73). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| Thermal printer | Prints ZPL or EPL2 labels, or a device or spool folder that stands for it. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| TypeScript, Astro | label-studio-site |
| TypeScript, VS Code extension | label-studio |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_label_studio_system["label-studio"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_label_author(["Label author"])
  n_thermal_printer["Thermal printer"]
  n_label_studio_system -->|"fleet-conformance.yml, pr-review.yml +2"| n_bamr87_bamr87
  n_label_author -->|"edits, checks and prints labels +2"| n_label_studio_system
  n_label_studio_system -->|"sends print jobs"| n_thermal_printer
```

### Containers

```mermaid
flowchart LR
  subgraph n_label_studio_system["label-studio"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_label_studio["label-studio<br/><small>TypeScript, VS Code extension</small>"]
    n_label_studio_site["label-studio-site<br/><small>TypeScript, Astro</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_label_author(["Label author"])
  n_thermal_printer["Thermal printer"]
  n_ci -->|"fleet-conformance.yml, pr-review.yml +2"| n_bamr87_bamr87
  n_label_author -->|"edits, checks and prints labels"| n_label_studio
  n_label_author -->|"reads the guides, tries the demo"| n_label_studio_site
  n_label_studio -->|"sends print jobs"| n_thermal_printer
  n_label_studio_site -->|"runs its parser and renderer in the demo"| n_label_studio
```

### CI components

```mermaid
flowchart TB
  subgraph n_label_studio_system["label-studio"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_conformance["Conformance"]
      n_wf_docs["docs"]
      n_wf_markdown_oneline["markdown-oneline"]
      n_wf_pr_review["PR review"]
      n_wf_release["Release"]
      n_wf_verify["Verify"]
    end
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_wf_conformance -->|"fleet-conformance.yml"| n_bamr87_bamr87
  n_wf_pr_review -->|"pr-review.yml"| n_bamr87_bamr87
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_verify -->|"fleet-verify.yml"| n_bamr87_bamr87
```

### label-studio components

```mermaid
flowchart TB
  subgraph n_label_studio_system["label-studio"]
    subgraph n_label_studio["label-studio"]
      n_label_studio_analysis["analysis<br/><small>TypeScript</small>"]
      n_label_studio_barcode["barcode<br/><small>TypeScript</small>"]
      n_label_studio_config["config<br/><small>TypeScript</small>"]
      n_label_studio_core["core<br/><small>TypeScript</small>"]
      n_label_studio_data["data<br/><small>TypeScript</small>"]
      n_label_studio_deploy["deploy<br/><small>TypeScript</small>"]
      n_label_studio_diagnostics["diagnostics<br/><small>TypeScript</small>"]
      n_label_studio_emit["emit<br/><small>TypeScript</small>"]
      n_label_studio_extension["extension<br/><small>TypeScript</small>"]
      n_label_studio_formats["formats<br/><small>TypeScript</small>"]
      n_label_studio_formatting["formatting<br/><small>TypeScript</small>"]
      n_label_studio_image["image<br/><small>TypeScript</small>"]
      n_label_studio_importers["importers<br/><small>TypeScript</small>"]
      n_label_studio_previewpanel["previewPanel<br/><small>TypeScript</small>"]
      n_label_studio_providers["providers<br/><small>TypeScript</small>"]
      n_label_studio_renderer["renderer<br/><small>TypeScript</small>"]
      n_label_studio_ui["ui<br/><small>TypeScript</small>"]
      n_label_studio_validation["validation<br/><small>TypeScript</small>"]
      n_label_studio_zplcommands["zplCommands<br/><small>TypeScript</small>"]
      n_label_studio_zplparser["zplParser<br/><small>TypeScript</small>"]
    end
    n_label_studio_site["label-studio-site<br/><small>TypeScript, Astro</small>"]
  end
  n_label_author(["Label author"])
  n_thermal_printer["Thermal printer"]
  n_label_studio_analysis --> n_label_studio_barcode
  n_label_studio_analysis --> n_label_studio_core
  n_label_studio_analysis --> n_label_studio_renderer
  n_label_studio_barcode --> n_label_studio_emit
  n_label_studio_barcode --> n_label_studio_renderer
  n_label_studio_config --> n_label_studio_core
  n_label_studio_config --> n_label_studio_deploy
  n_label_studio_core --> n_label_studio_analysis
  n_label_studio_core --> n_label_studio_emit
  n_label_studio_core --> n_label_studio_formats
  n_label_studio_core --> n_label_studio_formatting
  n_label_studio_core --> n_label_studio_renderer
  n_label_studio_core --> n_label_studio_validation
  n_label_studio_data --> n_label_studio_core
  n_label_studio_deploy --> n_label_studio_core
  n_label_studio_diagnostics --> n_label_studio_config
  n_label_studio_diagnostics --> n_label_studio_core
  n_label_studio_diagnostics --> n_label_studio_validation
  n_label_studio_emit --> n_label_studio_barcode
  n_label_studio_emit --> n_label_studio_data
  n_label_studio_emit --> n_label_studio_renderer
  n_label_studio_extension --> n_label_studio_config
  n_label_studio_extension --> n_label_studio_core
  n_label_studio_extension --> n_label_studio_diagnostics
  n_label_studio_extension --> n_label_studio_previewpanel
  n_label_studio_extension --> n_label_studio_providers
  n_label_studio_extension --> n_label_studio_ui
  n_label_studio_formats --> n_label_studio_barcode
  n_label_studio_formats --> n_label_studio_core
  n_label_studio_formats --> n_label_studio_renderer
  n_label_studio_formatting --> n_label_studio_zplparser
  n_label_studio_image --> n_label_studio_core
  n_label_studio_importers --> n_label_studio_core
  n_label_studio_importers --> n_label_studio_image
  n_label_studio_importers --> n_label_studio_renderer
  n_label_studio_previewpanel --> n_label_studio_config
  n_label_studio_previewpanel --> n_label_studio_core
  n_label_studio_previewpanel --> n_label_studio_ui
  n_label_studio_providers --> n_label_studio_barcode
  n_label_studio_providers --> n_label_studio_config
  n_label_studio_providers --> n_label_studio_core
  n_label_studio_providers --> n_label_studio_formats
  n_label_studio_providers --> n_label_studio_zplcommands
  n_label_studio_providers --> n_label_studio_zplparser
  n_label_studio_renderer --> n_label_studio_barcode
  n_label_studio_renderer --> n_label_studio_core
  n_label_studio_renderer --> n_label_studio_image
  n_label_studio_renderer --> n_label_studio_zplparser
  n_label_studio_ui --> n_label_studio_analysis
  n_label_studio_ui --> n_label_studio_barcode
  n_label_studio_ui --> n_label_studio_config
  n_label_studio_ui --> n_label_studio_core
  n_label_studio_ui --> n_label_studio_data
  n_label_studio_ui --> n_label_studio_deploy
  n_label_studio_ui --> n_label_studio_diagnostics
  n_label_studio_ui --> n_label_studio_emit
  n_label_studio_ui --> n_label_studio_image
  n_label_studio_ui --> n_label_studio_importers
  n_label_studio_ui --> n_label_studio_previewpanel
  n_label_studio_ui --> n_label_studio_providers
  n_label_studio_validation --> n_label_studio_core
  n_label_studio_validation --> n_label_studio_zplcommands
  n_label_studio_validation --> n_label_studio_zplparser
  n_label_author -->|"edits, checks and prints labels"| n_label_studio
  n_label_studio -->|"sends print jobs"| n_thermal_printer
  n_label_studio_site -->|"runs its parser and renderer in the demo"| n_label_studio
```

### label-studio-site components

```mermaid
flowchart TB
  subgraph n_label_studio_system["label-studio"]
    n_label_studio["label-studio<br/><small>TypeScript, VS Code extension</small>"]
    subgraph n_label_studio_site["label-studio-site"]
      n_label_studio_site_content_config["content.config<br/><small>TypeScript</small>"]
      n_label_studio_site_scripts["scripts<br/><small>TypeScript</small>"]
    end
  end
  n_label_author(["Label author"])
  n_label_author -->|"reads the guides, tries the demo"| n_label_studio_site
  n_label_studio_site -->|"runs its parser and renderer in the demo"| n_label_studio
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. | BASH Consulting |
| label-studio | TypeScript, VS Code extension | Read, create, analyze, import, merge and deploy thermal labels: ZPL II and EPL2 language support, live preview, a barcode studio for 24 symbologies, CSV/JSON data merge, and printer deployment — all offline. | BASH Consulting |
| label-studio-site | TypeScript, Astro | Documentation site for the Label Studio VS Code extension, published at https://bash-365.github.io/label-studio/. | BASH Consulting |

## 6. Runtime

### Check a label and print it

The label is previewed and checked on this computer. It is sent only when a person asks for it. Files: src/previewPanel.ts, src/diagnostics.ts, src/ui/commands.ts, src/deploy/deploy.ts, src/deploy/trust.ts, src/deploy/transports.ts.

```mermaid
sequenceDiagram
  autonumber
  actor n_label_author as Label author
  participant n_label_studio as label-studio
  participant n_thermal_printer as Thermal printer
  n_label_author->>n_label_studio: deploys it to a printer of the settings
  n_label_studio-->>n_label_author: says what was sent, or why it failed
  n_label_author->>n_label_studio: deploys it to a printer of the settings
  n_label_studio-->>n_label_author: says what was sent, or why it failed
  n_label_studio->>n_thermal_printer: converts the label if needed and sends it
  n_label_studio-->>n_label_author: says what was sent, or why it failed
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | Conformance → bamr87/bamr87: a caller pretends to be Conformance | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Conformance → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Conformance → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | PR review → bamr87/bamr87: a caller pretends to be PR review | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | PR review → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | PR review → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Release → bamr87/bamr87: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Verify → bamr87/bamr87: a caller pretends to be Verify | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Verify → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Verify → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Label author → label-studio: a caller pretends to be Label author | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Label author → label-studio: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Label author → label-studio: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | label-studio is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Label author → label-studio-site: a caller pretends to be Label author | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | label-studio-site is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | label-studio → Thermal printer: a caller pretends to be label-studio | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | label-studio → Thermal printer: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | label-studio → Thermal printer: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | label-studio-site → label-studio: a caller pretends to be label-studio-site | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | label-studio-site → label-studio: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | label-studio-site → label-studio: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | label-studio is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Label author → label-studio-site: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Label author → label-studio-site: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Record architecture decisions](adr/0001-record-architecture-decisions.md) | accepted | – |
| [Build, lint and test with esbuild, ESLint flat config and Vitest](adr/0002-esbuild-vitest-toolchain.md) | proposed | 2026-12-03 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| reliability | A network printer does not answer. | The connection is given up after 10 s, if no other limit is set (src/deploy/transports.ts:44). |
| maintainability | A change reaches a pull request. | Tests cover at least 80 % of statements and lines, 86 % of functions and 69 % of branches (vitest.config.mts:22-27). |

## 11. Risks and technical debt

| Severity | Finding | What to do |
| --- | --- | --- |
| warning | 9 parts depend on each other. The shortest loop is analysis → core → analysis | Accepted: The repository describes this shape on purpose (src/README.md). These folders are one pure layer, and core/ is its keystone: it dispatches to every label language and holds the shared codecs and limits. No file in the layer imports another in a loop; only the folders do. |
| warning | previewPanel → ui → previewPanel is a loop | Accepted: The repository describes this shape on purpose (src/README.md). The preview panel and ui/ are one VS Code layer, and the panel shares the template code in ui/. No loop between files runs through the panel. |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| label-studio | Label Studio: offline VS Code extension to read, preview, create, merge and deploy ZPL II and EPL2 thermal labels. |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| CI | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. |
| label-studio | Read, create, analyze, import, merge and deploy thermal labels: ZPL II and EPL2 language support, live preview, a barcode studio for 24 symbologies, CSV/JSON data merge, and printer deployment — all offline. |
| label-studio-site | Documentation site for the Label Studio VS Code extension, published at https://bash-365.github.io/label-studio/. |
| Label author | Writes, previews and prints labels in VS Code, for a warehouse, a shop or a product. |
| Thermal printer | Prints ZPL or EPL2 labels, or a device or spool folder that stands for it. |
