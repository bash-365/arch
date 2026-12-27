# csv-vscoode: architecture

> CSV Grid Editor: a VS Code extension that edits CSV and TSV files in a spreadsheet grid, with Excel-style filters, SQL queries and re-runnable pipelines.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Data worker | Reads, cleans and queries delimited files in VS Code. |
| Reader | Looks for a guide, or tries the grid in a browser. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| The core runs in the extension, in the grid and in the tests, so it never imports VS Code or the DOM (AGENTS.md). | error |
| The grid runs in a browser context. It asks the extension by message and never imports its modules (AGENTS.md). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| Shell commands | Programs that a pipeline names, such as pandas, jq or Miller. They get the table on standard input. |
| Visual Studio Marketplace and Open VSX | Where people install the extension from. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| TypeScript, Astro | Documentation site |
| TypeScript, VS Code extension | CSV Grid Editor |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_csv_vscoode["csv-vscoode"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_data_worker(["Data worker"])
  n_reader(["Reader"])
  n_shell["Shell commands"]
  n_marketplaces["Visual Studio Marketplace and Open VSX"]
  n_csv_vscoode -->|"standard-ci.yml"| n_bamr87_bamr87
  n_data_worker -->|"edits and queries files, works in the grid"| n_csv_vscoode
  n_reader -->|"reads the guides"| n_csv_vscoode
  n_csv_vscoode -->|"runs a command step"| n_shell
  n_csv_vscoode -->|"publishes a version"| n_marketplaces
```

### Containers

```mermaid
flowchart TB
  subgraph n_csv_vscoode["csv-vscoode"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_csv_grid_editor_site["Documentation site<br/><small>TypeScript, Astro</small>"]
    n_csv_grid_viewer["CSV Grid Editor<br/><small>TypeScript, VS Code extension</small>"]
    n_workspace_files[("Workspace files")]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_data_worker(["Data worker"])
  n_reader(["Reader"])
  n_shell["Shell commands"]
  n_marketplaces["Visual Studio Marketplace and Open VSX"]
  n_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_data_worker -->|"edits and queries files, works in the grid"| n_csv_grid_viewer
  n_reader -->|"reads the guides"| n_csv_grid_editor_site
  n_csv_grid_viewer -->|"changes the open document, finds pipelines"| n_workspace_files
  n_csv_grid_viewer -->|"runs a command step"| n_shell
  n_csv_grid_editor_site -->|"the demo uses the same functions"| n_csv_grid_viewer
  n_ci -->|"publishes a version"| n_marketplaces
  n_ci -->|"builds and deploys"| n_csv_grid_editor_site
```

### CI components

```mermaid
flowchart TB
  subgraph n_csv_vscoode["csv-vscoode"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_docs["docs"]
      n_wf_markdown_oneline["markdown-oneline"]
      n_wf_release["release"]
    end
    n_csv_grid_editor_site["Documentation site<br/><small>TypeScript, Astro</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_marketplaces["Visual Studio Marketplace and Open VSX"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_release -->|"publishes a version"| n_marketplaces
  n_wf_docs -->|"builds and deploys"| n_csv_grid_editor_site
```

### csv-grid-editor-site components

```mermaid
flowchart TB
  subgraph n_csv_vscoode["csv-vscoode"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    subgraph n_csv_grid_editor_site["Documentation site"]
      n_csv_grid_editor_site_content_config["content.config<br/><small>TypeScript</small>"]
      n_csv_grid_editor_site_scripts["scripts<br/><small>TypeScript</small>"]
    end
    n_csv_grid_viewer["CSV Grid Editor<br/><small>TypeScript, VS Code extension</small>"]
  end
  n_reader(["Reader"])
  n_reader -->|"reads the guides"| n_csv_grid_editor_site
  n_csv_grid_editor_site_scripts -->|"the demo uses the same functions"| n_csv_grid_viewer
  n_ci -->|"builds and deploys"| n_csv_grid_editor_site
```

### csv-grid-viewer components

```mermaid
flowchart TB
  subgraph n_csv_vscoode["csv-vscoode"]
    n_csv_grid_editor_site["Documentation site<br/><small>TypeScript, Astro</small>"]
    subgraph n_csv_grid_viewer["CSV Grid Editor"]
      n_csv_grid_viewer_core["core<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_csveditorprovider["csvEditorProvider<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_documentmodel["documentModel<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_exportcommands["exportCommands<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_extension["extension<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_pipelineevaluator["pipelineEvaluator<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_pipelines["pipelines<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_settings["settings<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_sqlengine["sqlEngine<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_sqlloader["sqlLoader<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_statusbar["statusBar<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_textmode["textMode<br/><small>TypeScript</small>"]
      n_csv_grid_viewer_views["views<br/><small>TypeScript</small>"]
      n_webview["webview<br/><small>TypeScript, Tabulator, Chart.js</small>"]
    end
    n_workspace_files[("Workspace files")]
  end
  n_data_worker(["Data worker"])
  n_shell["Shell commands"]
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_core
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_documentmodel
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_exportcommands
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_settings
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_sqlengine
  n_csv_grid_viewer_csveditorprovider --> n_csv_grid_viewer_sqlloader
  n_csv_grid_viewer_documentmodel --> n_csv_grid_viewer_core
  n_csv_grid_viewer_documentmodel --> n_csv_grid_viewer_settings
  n_csv_grid_viewer_exportcommands --> n_csv_grid_viewer_core
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_csveditorprovider
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_documentmodel
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_exportcommands
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_pipelines
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_settings
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_statusbar
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_textmode
  n_csv_grid_viewer_extension --> n_csv_grid_viewer_views
  n_csv_grid_viewer_pipelineevaluator --> n_csv_grid_viewer_core
  n_csv_grid_viewer_pipelines --> n_csv_grid_viewer_core
  n_csv_grid_viewer_pipelines --> n_csv_grid_viewer_pipelineevaluator
  n_csv_grid_viewer_pipelines --> n_csv_grid_viewer_sqlengine
  n_csv_grid_viewer_pipelines --> n_csv_grid_viewer_sqlloader
  n_csv_grid_viewer_sqlengine --> n_csv_grid_viewer_core
  n_csv_grid_viewer_statusbar --> n_csv_grid_viewer_core
  n_csv_grid_viewer_statusbar --> n_csv_grid_viewer_settings
  n_csv_grid_viewer_statusbar --> n_csv_grid_viewer_textmode
  n_csv_grid_viewer_textmode --> n_csv_grid_viewer_core
  n_csv_grid_viewer_textmode --> n_csv_grid_viewer_settings
  n_csv_grid_viewer_views --> n_csv_grid_viewer_settings
  n_data_worker -->|"edits and queries files"| n_csv_grid_viewer
  n_data_worker -->|"works in the grid"| n_webview
  n_csv_grid_viewer_csveditorprovider -->|"sends the table, and gets edits back"| n_webview
  n_webview -->|"the same functions as in the extension"| n_csv_grid_viewer_core
  n_csv_grid_viewer_documentmodel -->|"changes the open document"| n_workspace_files
  n_csv_grid_viewer_pipelines -->|"finds pipelines"| n_workspace_files
  n_csv_grid_viewer_pipelineevaluator -->|"runs a command step"| n_shell
  n_csv_grid_editor_site -->|"the demo uses the same functions"| n_csv_grid_viewer_core
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. | BASH Consulting |
| Documentation site | TypeScript, Astro | Documentation site for the CSV Grid Editor VS Code extension, published at https://apps.bash-365.com/csv-vscode. | BASH Consulting |
| CSV Grid Editor | TypeScript, VS Code extension | Spreadsheet-style grid for CSV and TSV files: edit, Excel-style filters, statistics, charts, SQL queries and repeatable data pipelines. | BASH Consulting |
| Workspace files | – | The CSV and TSV files, and the pipelines beside them (`*.csvpipe.json`). They stay on this computer. | BASH Consulting |

## 6. Runtime

### Edit a cell and save

The text document stays the source of truth, so undo, save and Git work as for any file. Files: src/csvEditorProvider.ts, src/documentModel.ts, src/core/edits.ts.

```mermaid
sequenceDiagram
  autonumber
  actor n_data_worker as Data worker
  participant n_webview as webview
  participant n_csv_grid_viewer_csveditorprovider as csvEditorProvider
  participant n_csv_grid_viewer_documentmodel as documentModel
  participant n_csv_grid_viewer_core as core
  participant n_workspace_files as Workspace files
  n_data_worker->>n_webview: types into a cell
  n_webview-)n_csv_grid_viewer_csveditorprovider: sends the edit
  n_csv_grid_viewer_csveditorprovider->>n_csv_grid_viewer_documentmodel: applies it
  n_csv_grid_viewer_documentmodel->>n_csv_grid_viewer_core: makes the new text
  n_csv_grid_viewer_documentmodel->>n_workspace_files: changes the open document, which VS Code saves
```

### Run a pipeline

Steps that evaluate code run only in a workspace that the person trusts, and only while `csv.pipelines.allowScripts` is on. Files: src/pipelines.ts, src/pipelineEvaluator.ts.

```mermaid
sequenceDiagram
  autonumber
  actor n_data_worker as Data worker
  participant n_csv_grid_viewer_pipelines as pipelines
  participant n_workspace_files as Workspace files
  participant n_csv_grid_viewer_core as core
  participant n_csv_grid_viewer_pipelineevaluator as pipelineEvaluator
  participant n_shell as Shell commands
  n_data_worker->>n_csv_grid_viewer_pipelines: runs a pipeline on the open file
  n_csv_grid_viewer_pipelines->>n_workspace_files: reads the steps
  n_csv_grid_viewer_pipelines->>n_csv_grid_viewer_core: runs the steps without code
  n_csv_grid_viewer_pipelines->>n_csv_grid_viewer_pipelineevaluator: runs the steps with code, when they are allowed
  n_csv_grid_viewer_pipelineevaluator->>n_shell: gives a command the table
  n_csv_grid_viewer_pipelines-->>n_data_worker: shows the result, or puts it into the file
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
| spoofing | Data worker → CSV Grid Editor: a caller pretends to be Data worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Data worker → CSV Grid Editor: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Data worker → CSV Grid Editor: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | CSV Grid Editor is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Data worker → webview: a caller pretends to be Data worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Data worker → webview: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Data worker → webview: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | webview is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Reader → Documentation site: a caller pretends to be Reader | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Reader → Documentation site: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Reader → Documentation site: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Documentation site is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | documentModel → Workspace files: a caller pretends to be documentModel | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | documentModel → Workspace files: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | documentModel → Workspace files: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | pipelines → Workspace files: a caller pretends to be pipelines | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | pipelines → Workspace files: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | pipelines → Workspace files: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | pipelineEvaluator → Shell commands: a caller pretends to be pipelineEvaluator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | pipelineEvaluator → Shell commands: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | pipelineEvaluator → Shell commands: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | release → Visual Studio Marketplace and Open VSX: a caller pretends to be release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | release → Visual Studio Marketplace and Open VSX: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | release → Visual Studio Marketplace and Open VSX: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Workspace files: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to Workspace files cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Record architecture decisions](adr/0001-record-architecture-decisions.md) | accepted | 2026-11-27 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| performance | Somebody opens a file with 100,000 rows. | The grid shows them all and stays smooth: that is the default of `csv.maxRows` (README.md). |
| reliability | An expression or a script of a pipeline does not end. | It is stopped after 10 seconds, if `csv.pipelines.timeoutMs` says nothing else (src/pipelines.ts:34). |
| compatibility | Somebody uses VS Code 1.90, the oldest version that is supported. | The extension works: its code is built for Node 20 (esbuild.mjs). |

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| csv-vscoode | CSV Grid Editor: a VS Code extension that edits CSV and TSV files in a spreadsheet grid, with Excel-style filters, SQL queries and re-runnable pipelines. |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| CI | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. |
| Documentation site | Documentation site for the CSV Grid Editor VS Code extension, published at https://apps.bash-365.com/csv-vscode. |
| CSV Grid Editor | Spreadsheet-style grid for CSV and TSV files: edit, Excel-style filters, statistics, charts, SQL queries and repeatable data pipelines. |
| Data worker | Reads, cleans and queries delimited files in VS Code. |
| Reader | Looks for a guide, or tries the grid in a browser. |
| Workspace files | The CSV and TSV files, and the pipelines beside them (`*.csvpipe.json`). They stay on this computer. |
| Shell commands | Programs that a pipeline names, such as pandas, jq or Miller. They get the table on standard input. |
| Visual Studio Marketplace and Open VSX | Where people install the extension from. |
