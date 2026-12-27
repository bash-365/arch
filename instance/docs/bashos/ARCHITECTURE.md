# bashos: architecture

> Terminal-first AI runtime that routes Claude slash commands through a LangGraph kernel onto the OpenCode engine.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Operator | Types commands in the terminal, the desktop or the local page, and builds machines with it. |
| Learner | Prepares for the LPIC-1 certification on their own computer. |
| Reader | Wants to know what bashOS is, or how to use it. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| The kernel, the loops and the engine send typed events and never depend on what draws them. | error |
| A loop never reaches another machine. Only the fixed checks in remote.py do. | error |
| The GUI sends lines to the kernel and never starts a loop itself. | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet hub. Its reusable workflows run this repository's checks, reviews and releases. |
| Claude | The model behind the engine, reached with the user's Claude Code sign-in or an API key. |
| Ollama on the host | A local model that repeats a failed call once. It is used only when `BASHOS_FALLBACK_MODEL` is set. |
| Development machine | A machine that `bashos remote` looks at through fixed, read-only commands. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| Bash, Python, Podman | LPIC-1 course |
| GitHub Actions | CI |
| MkDocs | Public site |
| OpenCode | OpenCode engine |
| Python | oneos_harness |
| Python, Typer | bashos |
| Shell, Arch Linux | Amrchy |
| Shell, Homebrew | chui |
| Shell, Ventoy | one-os |
| Shell, systemd | bashOS layer |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_bashos_system["bashos"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_operator(["Operator"])
  n_claude["Claude"]
  n_ollama["Ollama on the host"]
  n_dev_box["Development machine"]
  n_learner(["Learner"])
  n_reader(["Reader"])
  n_bashos_system -->|"standard-ci.yml, fleet-conformance.yml +3"| n_bamr87_bamr87
  n_operator -->|"runs commands, builds and installs machines +1"| n_bashos_system
  n_bashos_system -->|"asks the model, asks without the engine +1"| n_claude
  n_bashos_system -->|"repeats a failed call"| n_ollama
  n_bashos_system -->|"runs read-only checks"| n_dev_box
  n_reader -->|"reads the documents"| n_bashos_system
  n_learner -->|"starts a lab and has it checked"| n_bashos_system
```

### Containers

```mermaid
flowchart LR
  subgraph n_bashos_system["bashos"]
    n_bashos["bashos<br/><small>Python, Typer</small>"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_langgraph_dev["langgraph-dev"]
    n_oneos_harness["oneos_harness<br/><small>Python</small>"]
    n_phoenix["phoenix"]
    n_engine["OpenCode engine<br/><small>OpenCode</small>"]
    n_os["bashOS layer<br/><small>Shell, systemd</small>"]
    n_amrchy["Amrchy<br/><small>Shell, Arch Linux</small>"]
    n_one_os["one-os<br/><small>Shell, Ventoy</small>"]
    n_chui["chui<br/><small>Shell, Homebrew</small>"]
    n_site["Public site<br/><small>MkDocs</small>"]
    n_lpic_1["LPIC-1 course<br/><small>Bash, Python, Podman</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_operator(["Operator"])
  n_claude["Claude"]
  n_ollama["Ollama on the host"]
  n_dev_box["Development machine"]
  n_learner(["Learner"])
  n_reader(["Reader"])
  n_bashos -->|"HTTP"| n_phoenix
  n_langgraph_dev --> n_phoenix
  n_ci -->|"standard-ci.yml, fleet-conformance.yml +3"| n_bamr87_bamr87
  n_operator -->|"runs commands"| n_bashos
  n_operator -->|"builds and installs machines"| n_one_os
  n_operator -->|"sets up a Mac"| n_chui
  n_bashos -->|"runs a prompt with tools"| n_engine
  n_engine -->|"asks the model"| n_claude
  n_engine -->|"repeats a failed call"| n_ollama
  n_bashos -->|"asks without the engine, as a fallback"| n_claude
  n_langgraph_dev -->|"asks the model"| n_claude
  n_bashos -->|"runs read-only checks"| n_dev_box
  n_os -->|"adds a layer to it"| n_amrchy
  n_os -->|"opens it as the console"| n_bashos
  n_oneos_harness -->|"tests its images"| n_one_os
  n_reader -->|"reads the documents"| n_site
  n_learner -->|"starts a lab and has it checked"| n_lpic_1
  n_ci -->|"publishes"| n_site
  n_ci -->|"runs every lab"| n_lpic_1
  n_site -->|"shows its notes and labs"| n_lpic_1
```

### bashos components

```mermaid
flowchart TB
  subgraph n_bashos_system["bashos"]
    subgraph n_bashos["bashos"]
      n_bashos_boot["boot<br/><small>Python</small>"]
      n_bashos_config["config<br/><small>Python</small>"]
      n_bashos_desktop["desktop<br/><small>Python</small>"]
      n_bashos_events["events<br/><small>Python</small>"]
      n_bashos_gui["gui<br/><small>Python</small>"]
      n_bashos_kernel["kernel<br/><small>Python</small>"]
      n_bashos_loops["loops<br/><small>Python</small>"]
      n_bashos_opencode["opencode<br/><small>Python</small>"]
      n_bashos_registry["registry<br/><small>Python</small>"]
      n_bashos_remote["remote<br/><small>Python</small>"]
      n_bashos_runtime["runtime<br/><small>Python</small>"]
      n_bashos_shell["shell<br/><small>Python</small>"]
    end
    n_phoenix["phoenix"]
    n_engine["OpenCode engine<br/><small>OpenCode</small>"]
    n_os["bashOS layer<br/><small>Shell, systemd</small>"]
  end
  n_operator(["Operator"])
  n_claude["Claude"]
  n_dev_box["Development machine"]
  n_bashos -->|"HTTP"| n_phoenix
  n_bashos_desktop --> n_bashos_config
  n_bashos_desktop --> n_bashos_events
  n_bashos_desktop --> n_bashos_kernel
  n_bashos_desktop --> n_bashos_loops
  n_bashos_desktop --> n_bashos_opencode
  n_bashos_desktop --> n_bashos_registry
  n_bashos_desktop --> n_bashos_runtime
  n_bashos_desktop --> n_bashos_shell
  n_bashos_gui --> n_bashos_config
  n_bashos_gui --> n_bashos_kernel
  n_bashos_gui --> n_bashos_opencode
  n_bashos_gui --> n_bashos_registry
  n_bashos_gui --> n_bashos_runtime
  n_bashos_kernel --> n_bashos_config
  n_bashos_kernel --> n_bashos_events
  n_bashos_kernel --> n_bashos_loops
  n_bashos_kernel --> n_bashos_registry
  n_bashos_kernel --> n_bashos_runtime
  n_bashos_loops --> n_bashos_config
  n_bashos_loops --> n_bashos_events
  n_bashos_loops --> n_bashos_kernel
  n_bashos_loops --> n_bashos_opencode
  n_bashos_loops --> n_bashos_registry
  n_bashos_loops --> n_bashos_runtime
  n_bashos_opencode --> n_bashos_config
  n_bashos_opencode --> n_bashos_events
  n_bashos_opencode --> n_bashos_kernel
  n_bashos_opencode --> n_bashos_registry
  n_bashos_opencode --> n_bashos_runtime
  n_bashos_remote --> n_bashos_kernel
  n_bashos_remote --> n_bashos_runtime
  n_bashos_runtime --> n_bashos_config
  n_bashos_runtime --> n_bashos_opencode
  n_bashos_runtime --> n_bashos_registry
  n_bashos_shell --> n_bashos_boot
  n_bashos_shell --> n_bashos_config
  n_bashos_shell --> n_bashos_desktop
  n_bashos_shell --> n_bashos_gui
  n_bashos_shell --> n_bashos_kernel
  n_bashos_shell --> n_bashos_loops
  n_bashos_shell --> n_bashos_opencode
  n_bashos_shell --> n_bashos_registry
  n_bashos_shell --> n_bashos_remote
  n_bashos_shell --> n_bashos_runtime
  n_operator -->|"runs commands"| n_bashos
  n_bashos -->|"runs a prompt with tools"| n_engine
  n_bashos -->|"asks without the engine, as a fallback"| n_claude
  n_bashos -->|"runs read-only checks"| n_dev_box
  n_os -->|"opens it as the console"| n_bashos
  n_bashos_opencode -->|"runs a prompt with tools"| n_engine
  n_bashos_remote -->|"runs read-only checks"| n_dev_box
```

### CI components

```mermaid
flowchart TB
  subgraph n_bashos_system["bashos"]
    subgraph n_ci["CI"]
      n_wf_bashos_checks["bashOS checks"]
      n_wf_chui["chui (macOS)"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_conformance["Conformance"]
      n_wf_engine_canary["engine canary"]
      n_wf_markdown_oneline["markdown-oneline"]
      n_wf_one_os["one-os"]
      n_wf_os_image["os image"]
      n_wf_os_iso["os iso"]
      n_wf_pr_review["PR review"]
      n_wf_release["Release"]
      n_wf_verify["Verify"]
      n_wf_lpic_1["lpic-1"]
      n_wf_site["site"]
    end
    n_site["Public site<br/><small>MkDocs</small>"]
    n_lpic_1["LPIC-1 course<br/><small>Bash, Python, Podman</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_conformance -->|"fleet-conformance.yml"| n_bamr87_bamr87
  n_wf_pr_review -->|"pr-review.yml"| n_bamr87_bamr87
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_verify -->|"fleet-verify.yml"| n_bamr87_bamr87
  n_wf_site -->|"publishes"| n_site
  n_wf_lpic_1 -->|"runs every lab"| n_lpic_1
```

### oneos_harness components

```mermaid
flowchart LR
  subgraph n_bashos_system["bashos"]
    subgraph n_oneos_harness["oneos_harness"]
      n_oneos_harness_cli["cli<br/><small>Python</small>"]
      n_oneos_harness_config["config<br/><small>Python</small>"]
      n_oneos_harness_netcap["netcap<br/><small>Python</small>"]
      n_oneos_harness_overlay["overlay<br/><small>Python</small>"]
      n_oneos_harness_qemu["qemu<br/><small>Python</small>"]
      n_oneos_harness_qga["qga<br/><small>Python</small>"]
      n_oneos_harness_screen["screen<br/><small>Python</small>"]
      n_oneos_harness_serial["serial<br/><small>Python</small>"]
    end
    n_one_os["one-os<br/><small>Shell, Ventoy</small>"]
  end
  n_oneos_harness_cli --> n_oneos_harness_config
  n_oneos_harness_cli --> n_oneos_harness_qemu
  n_oneos_harness_cli --> n_oneos_harness_qga
  n_oneos_harness_cli --> n_oneos_harness_screen
  n_oneos_harness_cli --> n_oneos_harness_serial
  n_oneos_harness_qemu --> n_oneos_harness_config
  n_oneos_harness_qemu --> n_oneos_harness_qga
  n_oneos_harness_qemu --> n_oneos_harness_serial
  n_oneos_harness_screen --> n_oneos_harness_qemu
  n_oneos_harness -->|"tests its images"| n_one_os
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| bashos | Python, Typer | Terminal-first AI runtime: Claude slash commands routed through a LangGraph kernel onto the OpenCode engine, on Claude Code OAuth | BASH Consulting |
| CI | GitHub Actions | Automation on GitHub, started by pull request, push, workflow dispatch, issue comment. | BASH Consulting |
| langgraph-dev | – | Serves the same kernel graph over HTTP for LangGraph Studio. It is optional and starts with `docker compose up`. | BASH Consulting |
| oneos_harness | Python | QEMU test harness for the one-os stick | BASH Consulting |
| phoenix | – | Collects a trace of every kernel loop and shows it in a browser, behind a sign-in. It is optional. | BASH Consulting |
| OpenCode engine | OpenCode | Runs the model and its tools. bashOS starts it on a loopback port with a random password, and the Claude credential stays in its environment. | BASH Consulting |
| bashOS layer | Shell, systemd | Installs bashOS as an operating system on Amrchy or Debian 13, or builds a bootable image of it. | BASH Consulting |
| Amrchy | Shell, Arch Linux | The Arch-based system that the bashOS layer builds on. It is a fork of Omarchy, kept here as a subtree. | BASH Consulting |
| one-os | Shell, Ventoy | Builds a USB stick, a network boot or an image, and uses it to install or rescue machines. | BASH Consulting |
| chui | Shell, Homebrew | Sets up the optional terminal environment on macOS and can roll it back. | BASH Consulting |
| Public site | MkDocs | The documents for people who use bashOS, as a site on GitHub Pages. It loads nothing from other servers. | BASH Consulting |
| LPIC-1 course | Bash, Python, Podman | Notes, labs that check themselves and mock exams for the LPIC-1 certification. Needs nothing of the runtime. | BASH Consulting |

## 6. Runtime

### A command inspects the machine

A slash command with the react loop looks around with tools that only read. See src/bashos/kernel/graph.py, src/bashos/loops/react.py and src/bashos/opencode/engine.py.

```mermaid
sequenceDiagram
  autonumber
  actor n_operator as Operator
  participant n_bashos_shell as shell
  participant n_bashos_kernel as kernel
  participant n_bashos_registry as registry
  participant n_bashos_loops as loops
  participant n_bashos_opencode as opencode
  participant n_engine as OpenCode engine
  participant n_claude as Claude
  n_operator->>n_bashos_shell: types a slash command, such as /health
  n_bashos_shell->>n_bashos_kernel: runs the line through the graph
  n_bashos_kernel->>n_bashos_registry: which command, and which loop?
  n_bashos_kernel->>n_bashos_loops: starts the react loop
  n_bashos_loops->>n_bashos_opencode: act on this task as the read-only agent
  n_bashos_opencode->>n_engine: opens a session and sends the prompt
  n_engine->>n_claude: asks the model, and runs the tools that the policy allows
  n_bashos_opencode-)n_bashos_shell: every tool call, as a typed event
  n_bashos_kernel-->>n_operator: the answer
```

### Look at another machine

Code runs fixed checks over SSH. The model only reads the text they return. See src/bashos/remote.py.

```mermaid
sequenceDiagram
  autonumber
  actor n_operator as Operator
  participant n_bashos_shell as shell
  participant n_bashos_remote as remote
  participant n_dev_box as Development machine
  participant n_bashos_runtime as runtime
  n_operator->>n_bashos_shell: asks a question about another machine
  n_bashos_shell->>n_bashos_remote: look at the machine
  n_bashos_remote->>n_dev_box: runs the fixed read-only checks
  n_dev_box-->>n_bashos_remote: their output
  n_bashos_remote->>n_bashos_runtime: asks the model about that text
  n_bashos_remote->>n_dev_box: shows the question and the answer on its console
  n_bashos_remote-->>n_bashos_shell: the answer
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | bashos → phoenix: a caller pretends to be bashos | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bashos → phoenix: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bashos → phoenix: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | CI → bamr87/bamr87: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | CI → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | CI → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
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
| spoofing | Operator → bashos: a caller pretends to be Operator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Operator → bashos: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Operator → bashos: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | bashos is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Operator → one-os: a caller pretends to be Operator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Operator → one-os: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Operator → one-os: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | one-os is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Operator → chui: a caller pretends to be Operator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Operator → chui: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Operator → chui: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | chui is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | bashos → OpenCode engine: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bashos → OpenCode engine: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | OpenCode engine → Ollama on the host: a caller pretends to be OpenCode engine | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | OpenCode engine → Ollama on the host: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | OpenCode engine → Ollama on the host: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| tampering | langgraph-dev → Claude: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | langgraph-dev → Claude: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | bashOS layer → bashos: a caller pretends to be bashOS layer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | bashOS layer → bashos: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | bashOS layer → bashos: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| tampering | opencode → OpenCode engine: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | opencode → OpenCode engine: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Reader → Public site: a caller pretends to be Reader | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Reader → Public site: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Reader → Public site: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Public site is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Learner → LPIC-1 course: a caller pretends to be Learner | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Learner → LPIC-1 course: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Learner → LPIC-1 course: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | LPIC-1 course is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | bashos → OpenCode engine: a caller pretends to be bashos | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | OpenCode engine → Claude: a caller pretends to be OpenCode engine | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | OpenCode engine → Claude: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | OpenCode engine → Claude: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | bashos → Claude: a caller pretends to be bashos | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | bashos → Claude: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | bashos → Claude: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | langgraph-dev → Claude: a caller pretends to be langgraph-dev | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | bashos → Development machine: a caller pretends to be bashos | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | bashos → Development machine: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | bashos → Development machine: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | opencode → OpenCode engine: a caller pretends to be opencode | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | remote → Development machine: a caller pretends to be remote | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | remote → Development machine: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | remote → Development machine: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Record architecture decisions](adr/0001-record-architecture-decisions.md) | accepted | – |
| [bashOS the OS is an Omarchy-style layer on Debian 13, imaged with mkosi](adr/0002-bashos-os-debian-mkosi.md) | superseded | 2026-10-30 |
| [bashOS by BASH Consulting is a fork of Omarchy, kept current by an AI-assisted upstream sync](adr/0003-bashos-on-omarchy.md) | proposed | 2026-11-01 |
| [one-os lives in bashos: one tool to build, boot, manage and deploy machines](adr/0004-one-os.md) | proposed | 2026-11-13 |
| [The bootable bashOS is Amrchy plus the bashOS layer, and amrchy lives in this repo](adr/0005-bashos-is-amrchy-plus-a-layer.md) | proposed | 2026-11-13 |
| [Boot review and the boot screen are a standard-library bashOS package that runs before the virtualenv](adr/0006-boot-review-and-boot-screen.md) | proposed | 2026-12-13 |
| [Ventoy as the boot manager](adr/0007-ventoy-as-boot-manager.md) | accepted | 2026-11-07 |
| [Build a payload, not a dd image](adr/0008-payload-not-dd-image.md) | accepted | 2026-11-07 |
| [File-based self-test hook](adr/0009-selftest-hook-mechanism.md) | accepted | 2026-11-07 |
| [qemu-guest-agent as the VM control channel](adr/0010-guest-agent-control-channel.md) | accepted | 2026-11-07 |
| [The LPIC-1 course lives in bashos, as lpic-1/](adr/0011-lpic-1-course.md) | proposed | 2026-12-24 |
| [One public site on GitHub Pages, made from the documents in the repository](adr/0012-public-site.md) | proposed | 2026-12-24 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| cost | A command lets the model use tools again and again. | At most 12 turns (src/bashos/config.py:24, BASHOS_REACT_MAX_TURNS). |
| performance | The refine loop does not accept its own answer. | At most 2 repair passes (src/bashos/config.py:25, BASHOS_REFINE_MAX_ITERS). |
| reliability | The other machine does not answer. | The SSH connection gives up after 8 s (src/bashos/remote.py:30). |

## 11. Risks and technical debt

| Severity | Finding | What to do |
| --- | --- | --- |
| warning | desktop → shell → desktop is a loop | Move what they share into a third part, or invert one side. |
| warning | 4 parts depend on each other. The shortest loop is kernel → loops → kernel | Move what they share into a third part, or invert one side. |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| bashos | Terminal-first AI runtime that routes Claude slash commands through a LangGraph kernel onto the OpenCode engine. |
| bamr87/bamr87 | The fleet hub. Its reusable workflows run this repository's checks, reviews and releases. |
| bashos | Terminal-first AI runtime: Claude slash commands routed through a LangGraph kernel onto the OpenCode engine, on Claude Code OAuth |
| CI | Automation on GitHub, started by pull request, push, workflow dispatch, issue comment. |
| langgraph-dev | Serves the same kernel graph over HTTP for LangGraph Studio. It is optional and starts with `docker compose up`. |
| oneos_harness | QEMU test harness for the one-os stick |
| phoenix | Collects a trace of every kernel loop and shows it in a browser, behind a sign-in. It is optional. |
| OpenCode engine | Runs the model and its tools. bashOS starts it on a loopback port with a random password, and the Claude credential stays in its environment. |
| bashOS layer | Installs bashOS as an operating system on Amrchy or Debian 13, or builds a bootable image of it. |
| Amrchy | The Arch-based system that the bashOS layer builds on. It is a fork of Omarchy, kept here as a subtree. |
| one-os | Builds a USB stick, a network boot or an image, and uses it to install or rescue machines. |
| chui | Sets up the optional terminal environment on macOS and can roll it back. |
| Operator | Types commands in the terminal, the desktop or the local page, and builds machines with it. |
| Claude | The model behind the engine, reached with the user's Claude Code sign-in or an API key. |
| Ollama on the host | A local model that repeats a failed call once. It is used only when `BASHOS_FALLBACK_MODEL` is set. |
| Development machine | A machine that `bashos remote` looks at through fixed, read-only commands. |
| Public site | The documents for people who use bashOS, as a site on GitHub Pages. It loads nothing from other servers. |
| LPIC-1 course | Notes, labs that check themselves and mock exams for the LPIC-1 certification. Needs nothing of the runtime. |
| Learner | Prepares for the LPIC-1 certification on their own computer. |
| Reader | Wants to know what bashOS is, or how to use it. |
