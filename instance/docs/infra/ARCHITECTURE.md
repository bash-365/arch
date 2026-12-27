# infra: architecture

> OpenTofu for BASH Consulting's IaaS platform, which is Azure today.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Operator | Plans a change, reads the plan and applies it. |

## 2. Constraints

_Add constraints to the model. They are also checked on every change._

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| Microsoft Azure | The cloud that BASH Consulting's platform runs on today. |

## 4. Solution strategy

_Set `technology` on the containers._

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_infra["infra"]
  n_operator(["Operator"])
  n_azure["Microsoft Azure"]
  n_operator -->|"plans and applies changes"| n_infra
  n_infra -->|"describes what runs there"| n_azure
```

## 6. Runtime

_Add flows to the model to show how the parts work together._

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | Operator → infra: a caller pretends to be Operator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Operator → infra: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Operator → infra: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | infra is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | infra → Microsoft Azure: a caller pretends to be infra | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | infra → Microsoft Azure: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | infra → Microsoft Azure: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |

## 9. Decisions

_No decision is recorded._

## 10. Quality

_Add quality scenarios with a measure._

## 11. Risks and technical debt

_The checks found nothing above information level._

## 12. Glossary

| Term | Meaning |
| --- | --- |
| infra | OpenTofu for BASH Consulting's IaaS platform, which is Azure today. |
| Operator | Plans a change, reads the plan and applies it. |
| Microsoft Azure | The cloud that BASH Consulting's platform runs on today. |
