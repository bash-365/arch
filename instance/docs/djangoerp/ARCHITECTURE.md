# djangoerp: architecture

> Modular Django REST ERP: double-entry accounting, inventory, purchasing, sales, manufacturing and MRP planning.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Accountant | Posts entries and invoices, runs orders, stock and planning, and reads reports. |
| Auditor | Reads journal lines, invoices and payments. Cannot change them. |
| Administrator | Manages users and roles and reads the audit log. Can also do what an accountant does. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| Modules depend downward only. Accounts, partners and products know nothing about orders and invoices (docs/ARCHITECTURE.md:9). | error |
| Orders and invoices know nothing about planning (docs/ARCHITECTURE.md:9). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| Claude API | Makes the agents' decisions in the simulation when a scenario uses the llm driver. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| GitHub Actions | CI |
| PostgreSQL | db |
| Python, Django | web |
| Redis | redis |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_djangoerp["djangoerp"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_accountant(["Accountant"])
  n_auditor(["Auditor"])
  n_erp_admin(["Administrator"])
  n_claude_api["Claude API"]
  n_djangoerp -->|"standard-ci.yml, fleet-conformance.yml +3"| n_bamr87_bamr87
  n_accountant -->|"keeps the books and runs operations, confirms +2"| n_djangoerp
  n_auditor -->|"reviews posted documents"| n_djangoerp
  n_erp_admin -->|"manages users and roles"| n_djangoerp
  n_djangoerp -->|"asks for simulated decisions (optional)"| n_claude_api
```

### Containers

```mermaid
flowchart LR
  subgraph n_djangoerp["djangoerp"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_db[("db<br/><small>PostgreSQL</small>")]
    n_redis[("redis<br/><small>Redis</small>")]
    n_web["web<br/><small>Python, Django</small>"]
    n_worker["worker"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_accountant(["Accountant"])
  n_auditor(["Auditor"])
  n_erp_admin(["Administrator"])
  n_claude_api["Claude API"]
  n_web -->|"reads and posts the books"| n_db
  n_web -->|"queues tasks"| n_redis
  n_ci -->|"standard-ci.yml, fleet-conformance.yml +3"| n_bamr87_bamr87
  n_worker -->|"reads the books, writes results"| n_db
  n_worker -->|"takes tasks from the queue"| n_redis
  n_accountant -->|"keeps the books and runs operations, confirms +2"| n_web
  n_auditor -->|"reviews posted documents"| n_web
  n_erp_admin -->|"manages users and roles"| n_web
  n_worker -->|"asks for simulated decisions (optional)"| n_claude_api
  n_web -->|"asks for simulated decisions (optional)"| n_claude_api
```

### CI components

```mermaid
flowchart TB
  subgraph n_djangoerp["djangoerp"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_claude["Claude"]
      n_wf_conformance["Conformance"]
      n_wf_markdown_oneline["markdown-oneline"]
      n_wf_pr_review["PR review"]
      n_wf_release["Release"]
      n_wf_verify["Verify"]
    end
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_conformance -->|"fleet-conformance.yml"| n_bamr87_bamr87
  n_wf_pr_review -->|"pr-review.yml"| n_bamr87_bamr87
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_verify -->|"fleet-verify.yml"| n_bamr87_bamr87
```

### web components

```mermaid
flowchart TB
  subgraph n_djangoerp["djangoerp"]
    n_db[("db<br/><small>PostgreSQL</small>")]
    n_redis[("redis<br/><small>Redis</small>")]
    subgraph n_web["web"]
      n_web_accounts["accounts<br/><small>Python</small>"]
      n_web_coa["coa<br/><small>Python</small>"]
      n_web_company["company<br/><small>Python</small>"]
      n_web_core["core<br/><small>Python</small>"]
      n_web_djangoerp["djangoerp<br/><small>Python</small>"]
      n_web_inventory["inventory<br/><small>Python</small>"]
      n_web_invoices["invoices<br/><small>Python</small>"]
      n_web_journal["journal<br/><small>Python</small>"]
      n_web_manufacturing["manufacturing<br/><small>Python</small>"]
      n_web_mrp["mrp<br/><small>Python</small>"]
      n_web_partners["partners<br/><small>Python</small>"]
      n_web_products["products<br/><small>Python</small>"]
      n_web_purchasing["purchasing<br/><small>Python</small>"]
      n_web_reports["reports<br/><small>Python</small>"]
      n_web_sales["sales<br/><small>Python</small>"]
      n_web_simulation["simulation<br/><small>Python</small>"]
      n_web_workspace["workspace<br/><small>Python</small>"]
    end
  end
  n_accountant(["Accountant"])
  n_auditor(["Auditor"])
  n_erp_admin(["Administrator"])
  n_claude_api["Claude API"]
  n_web -->|"reads and posts the books"| n_db
  n_web -->|"queues tasks"| n_redis
  n_accountant -->|"keeps the books and runs operations"| n_web
  n_auditor -->|"reviews posted documents"| n_web
  n_erp_admin -->|"manages users and roles"| n_web
  n_web -->|"asks for simulated decisions (optional)"| n_claude_api
  n_web_accounts --> n_web_core
  n_web_coa --> n_web_core
  n_web_company --> n_web_accounts
  n_web_company --> n_web_core
  n_web_core --> n_web_accounts
  n_web_core --> n_web_coa
  n_web_core --> n_web_inventory
  n_web_core --> n_web_invoices
  n_web_core --> n_web_journal
  n_web_core --> n_web_manufacturing
  n_web_core --> n_web_mrp
  n_web_core --> n_web_partners
  n_web_core --> n_web_products
  n_web_core --> n_web_purchasing
  n_web_core --> n_web_reports
  n_web_core --> n_web_sales
  n_web_inventory --> n_web_accounts
  n_web_inventory --> n_web_core
  n_web_invoices --> n_web_accounts
  n_web_invoices --> n_web_core
  n_web_invoices --> n_web_journal
  n_web_journal --> n_web_accounts
  n_web_journal --> n_web_coa
  n_web_journal --> n_web_core
  n_web_manufacturing --> n_web_accounts
  n_web_manufacturing --> n_web_core
  n_web_manufacturing --> n_web_inventory
  n_web_manufacturing --> n_web_journal
  n_web_mrp --> n_web_accounts
  n_web_mrp --> n_web_core
  n_web_mrp --> n_web_inventory
  n_web_mrp --> n_web_manufacturing
  n_web_mrp --> n_web_products
  n_web_mrp --> n_web_purchasing
  n_web_mrp --> n_web_sales
  n_web_partners --> n_web_core
  n_web_products --> n_web_core
  n_web_purchasing --> n_web_accounts
  n_web_purchasing --> n_web_core
  n_web_purchasing --> n_web_inventory
  n_web_purchasing --> n_web_journal
  n_web_reports --> n_web_accounts
  n_web_reports --> n_web_coa
  n_web_reports --> n_web_core
  n_web_reports --> n_web_journal
  n_web_sales --> n_web_accounts
  n_web_sales --> n_web_core
  n_web_sales --> n_web_inventory
  n_web_sales --> n_web_invoices
  n_web_sales --> n_web_journal
  n_web_simulation --> n_web_accounts
  n_web_simulation --> n_web_coa
  n_web_simulation --> n_web_core
  n_web_simulation --> n_web_inventory
  n_web_simulation --> n_web_invoices
  n_web_simulation --> n_web_journal
  n_web_simulation --> n_web_manufacturing
  n_web_simulation --> n_web_mrp
  n_web_simulation --> n_web_partners
  n_web_simulation --> n_web_products
  n_web_simulation --> n_web_purchasing
  n_web_simulation --> n_web_reports
  n_web_simulation --> n_web_sales
  n_web_workspace --> n_web_accounts
  n_web_workspace --> n_web_inventory
  n_web_workspace --> n_web_journal
  n_web_workspace --> n_web_reports
  n_accountant -->|"confirms, ships and bills orders"| n_web_sales
  n_accountant -->|"posts invoices and payments"| n_web_invoices
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| CI | GitHub Actions | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. | BASH Consulting |
| db | PostgreSQL | Holds the company's books: ledger, invoices, partners, stock, orders and users. | BASH Consulting |
| redis | Redis | Celery's broker and result store. | BASH Consulting |
| web | Python, Django | Serves the ERP: the REST API for every module, the workspace at /app/, the simulation console and the admin. | BASH Consulting |
| worker | – | Runs reports, MRP and simulation experiments with Celery. Optional in development, where web runs them itself. | BASH Consulting |

### Data

```mermaid
erDiagram
  n_account_type["AccountType"] {
    bigint id PK
    string name UK
    string code UK
    text description
  }
  n_agent_decision["AgentDecision"] {
    bigint id PK
    bigint scenario_id
    bigint agent_id
    integer tick
    date sim_date
    string kind
    string action
    string summary
    text rationale
    json observation
    json payload
    json documents
    string driver
    string status
    text error
    string model
    integer input_tokens
    integer output_tokens
    decimal cost
    datetime created_at
  }
  n_audit_log["AuditLog"] {
    bigint id PK
    bigint user_id
    datetime timestamp
    string action
    string model_name
    string object_id
    string object_repr
    string ip_address
    text user_agent
    json details
  }
  n_bomline["BOMLine"] {
    bigint id PK
    bigint bom_id
    bigint component_id
    decimal quantity
  }
  n_invoice_line_item["InvoiceLineItem"] {
    bigint id PK
    bigint invoice_id
    bigint product_id
    string description
    decimal quantity
    decimal unit_price
    decimal total
  }
  n_journal_entry["JournalEntry"] {
    bigint id PK
    string entry_number UK
    date date
    text description
    string status
    bigint created_by_id
    string source_reference UK
    bigint reverses_id UK
  }
  n_journal_line["JournalLine"] {
    bigint id PK
    bigint entry_id FK
    bigint account_id
    decimal debit
    decimal credit
    string reference
  }
  n_payment["Payment"] {
    bigint id PK
    string payment_reference UK
    bigint invoice_id
    decimal amount
    string payment_method
    date payment_date
    bigint deposit_account_id
    bigint journal_entry_id FK
    bigint created_by_id
    datetime created_at
  }
  n_purchase_order_line["PurchaseOrderLine"] {
    bigint id PK
    bigint order_id
    bigint product_id
    string description
    decimal quantity
    decimal unit_price
    decimal received_quantity
  }
  n_sales_order_line["SalesOrderLine"] {
    bigint id PK
    bigint order_id
    bigint product_id
    string description
    decimal quantity
    decimal unit_price
    decimal shipped_quantity
  }
  n_saved_report["SavedReport"] {
    bigint id PK
    bigint template_id
    string name
    json parameters
    json result_data
    string status
    text error_message
    bigint created_by_id
    datetime created_at
  }
  n_stock_level["StockLevel"] {
    bigint id PK
    bigint product_id
    bigint warehouse_id
    decimal quantity_on_hand
    decimal average_cost
  }
  n_tick_snapshot["TickSnapshot"] {
    bigint id PK
    bigint scenario_id
    integer tick
    date sim_date
    json kpis
    datetime created_at
  }
  n_account["Account"] {
    bigint id PK
    string code UK
    string name
    bigint account_type_id FK
    boolean is_active
    bigint parent_account_id
    text description
    datetime created_at
    datetime updated_at
  }
  n_agent["Agent"] {
    bigint id PK
    bigint scenario_id FK
    string code
    string name
    string role
    string resource_kind
    bigint partner_id FK
    bigint line_id FK
    bigint user_id UK
    string brain
    string model
    decimal daily_cost
    bigint cost_account_id FK
    string decision_interval
    json policy
    json state
    boolean is_active
    integer decisions_count
    integer llm_calls
    decimal ai_cost
    datetime created_at
    datetime updated_at
  }
  n_bill_of_materials["BillOfMaterials"] {
    bigint id PK
    bigint product_id FK
    string reference
    decimal quantity
    boolean is_active
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_business_partner["BusinessPartner"] {
    bigint id PK
    string code UK
    string name
    boolean is_customer
    boolean is_supplier
    string email
    string phone
    text address
    string tax_id
    bigint receivable_account_id FK
    bigint payable_account_id FK
    boolean is_active
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_company["Company"] {
    bigint id PK
    string name
    string legal_name
    string currency_code
    string email
    string phone
    text address
    string tax_id
    date founded_on
    boolean is_active
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_document_sequence["DocumentSequence"] {
    bigint id PK
    string prefix UK
    integer next_value
    string padding
    datetime created_at
    datetime updated_at
  }
  n_experiment["Experiment"] {
    bigint id PK
    bigint scenario_id FK
    string name
    text description
    string horizon_ticks
    json changes
    string driver
    string status
    integer base_tick
    date base_date
    json baseline
    json variant
    json summary
    text error_message
    datetime completed_at
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_invoice["Invoice"] {
    bigint id PK
    string invoice_number UK
    string customer
    string vendor
    bigint partner_id FK
    bigint sales_order_id FK
    date due_date
    string status
    decimal total
    bigint revenue_account_id FK
    bigint journal_entry_id FK
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_mrprun["MRPRun"] {
    bigint id PK
    string number UK
    bigint warehouse_id FK
    string status
    date as_of_date
    json log
    text error_message
    datetime completed_at
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_planned_order["PlannedOrder"] {
    bigint id PK
    bigint run_id FK
    bigint product_id FK
    string order_type
    decimal quantity
    date due_date
    date release_date
    boolean expedited
    string demand_reference
    bigint parent_id
    string status
    string converted_reference
    datetime created_at
    datetime updated_at
  }
  n_product["Product"] {
    bigint id PK
    string sku UK
    string name
    text description
    bigint category_id FK
    bigint uom_id FK
    string product_type
    string procurement_type
    decimal standard_cost
    decimal sales_price
    integer lead_time_days
    decimal safety_stock
    decimal min_order_qty
    decimal order_multiple
    bigint default_supplier_id FK
    boolean is_active
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_product_category["ProductCategory"] {
    bigint id PK
    string name UK
    text description
    bigint inventory_account_id FK
    bigint revenue_account_id FK
    bigint cogs_account_id FK
    datetime created_at
    datetime updated_at
  }
  n_production_job["ProductionJob"] {
    bigint id PK
    bigint scenario_id FK
    bigint line_id FK
    bigint work_order_id FK,UK
    decimal hours_required
    decimal hours_done
    string status
    date queued_on
    date started_on
    date completed_on
    decimal absorbed_value
    datetime created_at
    datetime updated_at
  }
  n_production_line["ProductionLine"] {
    bigint id PK
    bigint scenario_id FK
    string code
    string name
    bigint family_id FK
    string machines
    string shifts
    decimal crew_per_machine
    decimal capex
    integer useful_life_days
    date commissioned_on
    date retired_on
    string status
    decimal wear
    decimal run_hours
    decimal accumulated_depreciation
    string capex_entry
    datetime created_at
    datetime updated_at
  }
  n_purchase_order["PurchaseOrder"] {
    bigint id PK
    string number UK
    bigint supplier_id FK
    bigint warehouse_id FK
    string status
    date order_date
    date expected_date
    text notes
    string source_reference
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_report_template["ReportTemplate"] {
    bigint id PK
    string name
    string report_type
    text description
    json configuration
    boolean is_system
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_sales_order["SalesOrder"] {
    bigint id PK
    string number UK
    bigint customer_id FK
    bigint warehouse_id FK
    string status
    date order_date
    date requested_date
    text notes
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_scenario["Scenario"] {
    bigint id PK
    string name UK
    text description
    integer seed
    date start_date
    date current_date
    integer tick
    string tick_days
    string status
    string driver
    string agent_model
    json parameters
    json state
    bigint warehouse_id FK
    text error_message
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_stock_move["StockMove"] {
    bigint id PK
    string reference UK
    bigint product_id FK
    bigint warehouse_id FK
    string move_type
    decimal quantity
    decimal unit_cost
    decimal total_value
    string status
    date move_date
    string source_reference
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_supplier_payable["SupplierPayable"] {
    bigint id PK
    bigint scenario_id FK
    bigint supplier_id FK
    bigint purchase_order_id FK
    string grn UK
    decimal amount
    date received_on
    date due_on
    date paid_on
    string payment_entry
    datetime created_at
    datetime updated_at
  }
  n_unit_of_measure["UnitOfMeasure"] {
    bigint id PK
    string code UK
    string name
    datetime created_at
    datetime updated_at
  }
  n_user_role["UserRole"] {
    bigint id PK
    bigint user_id UK
    string role
    datetime created_at
    datetime updated_at
  }
  n_warehouse["Warehouse"] {
    bigint id PK
    string code UK
    string name
    boolean is_active
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_work_order["WorkOrder"] {
    bigint id PK
    string number UK
    bigint product_id FK
    bigint bom_id FK
    bigint warehouse_id FK
    decimal quantity
    string status
    date due_date
    datetime started_at
    datetime completed_at
    string source_reference
    bigint created_by_id
    datetime created_at
    datetime updated_at
  }
  n_journal_entry ||--o{ n_journal_line : "entry_id"
  n_journal_entry |o--o{ n_payment : "journal_entry_id"
  n_account_type ||--o{ n_account : "account_type_id"
  n_scenario ||--o{ n_agent : "scenario_id"
  n_business_partner |o--o{ n_agent : "partner_id"
  n_production_line |o--o{ n_agent : "line_id"
  n_account |o--o{ n_agent : "cost_account_id"
  n_product ||--o{ n_bill_of_materials : "product_id"
  n_account |o--o{ n_business_partner : "receivable_account_id"
  n_account |o--o{ n_business_partner : "payable_account_id"
  n_scenario ||--o{ n_experiment : "scenario_id"
  n_business_partner |o--o{ n_invoice : "partner_id"
  n_sales_order |o--o{ n_invoice : "sales_order_id"
  n_account |o--o{ n_invoice : "revenue_account_id"
  n_journal_entry |o--o{ n_invoice : "journal_entry_id"
  n_warehouse ||--o{ n_mrprun : "warehouse_id"
  n_mrprun ||--o{ n_planned_order : "run_id"
  n_product ||--o{ n_planned_order : "product_id"
  n_product_category |o--o{ n_product : "category_id"
  n_unit_of_measure ||--o{ n_product : "uom_id"
  n_business_partner |o--o{ n_product : "default_supplier_id"
  n_account |o--o{ n_product_category : "inventory_account_id"
  n_account |o--o{ n_product_category : "revenue_account_id"
  n_account |o--o{ n_product_category : "cogs_account_id"
  n_scenario ||--o{ n_production_job : "scenario_id"
  n_production_line ||--o{ n_production_job : "line_id"
  n_work_order ||--o| n_production_job : "work_order_id"
  n_scenario ||--o{ n_production_line : "scenario_id"
  n_product_category ||--o{ n_production_line : "family_id"
  n_business_partner ||--o{ n_purchase_order : "supplier_id"
  n_warehouse ||--o{ n_purchase_order : "warehouse_id"
  n_business_partner ||--o{ n_sales_order : "customer_id"
  n_warehouse ||--o{ n_sales_order : "warehouse_id"
  n_warehouse ||--o{ n_scenario : "warehouse_id"
  n_product ||--o{ n_stock_move : "product_id"
  n_warehouse ||--o{ n_stock_move : "warehouse_id"
  n_scenario ||--o{ n_supplier_payable : "scenario_id"
  n_business_partner ||--o{ n_supplier_payable : "supplier_id"
  n_purchase_order ||--o{ n_supplier_payable : "purchase_order_id"
  n_product ||--o{ n_work_order : "product_id"
  n_bill_of_materials ||--o{ n_work_order : "bom_id"
  n_warehouse ||--o{ n_work_order : "warehouse_id"
```

## 6. Runtime

### Sell, ship and bill an order

An order becomes stock moves and ledger entries. Shipping books the cost and posting the invoice books the revenue. Each of these steps is one database transaction. Shown by sales/views.py, sales/services.py, inventory/services.py, invoices/services.py and journal/services.py.

```mermaid
sequenceDiagram
  autonumber
  actor n_accountant as Accountant
  participant n_web_sales as sales
  participant n_web_inventory as inventory
  participant n_web_journal as journal
  participant n_web_invoices as invoices
  n_accountant->>n_web_sales: confirms the order and ships it
  n_web_sales->>n_web_inventory: takes the goods out of stock at their average cost
  n_web_sales->>n_web_journal: books the cost of the goods against the stock
  n_accountant->>n_web_sales: asks for the invoice of a fully shipped order
  n_web_sales->>n_web_invoices: makes a draft invoice from the shipped quantities
  n_accountant->>n_web_invoices: posts the invoice
  n_web_invoices->>n_web_journal: books the amount owed and the revenue
  n_accountant->>n_web_invoices: posts the payment
  n_web_invoices->>n_web_journal: books the money against the amount owed
```

### Plan what to buy and make

A planning run works in the background and proposes orders. A person turns them into drafts. In development the same task runs without a worker. Shown by mrp/views.py, mrp/engine.py and mrp/services.py.

```mermaid
sequenceDiagram
  autonumber
  actor n_accountant as Accountant
  participant n_web as web
  participant n_db as db
  participant n_redis as redis
  participant n_worker as worker
  n_accountant->>n_web: starts a planning run
  n_web->>n_db: saves the run
  n_web-)n_redis: queues the run
  n_worker->>n_redis: takes the run
  n_worker->>n_db: reads confirmed demand and supply, and writes planned orders
  n_accountant->>n_web: converts the planned orders
  n_web->>n_db: creates draft purchase and work orders
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | web → db: a caller pretends to be web | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | web → db: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | web → db: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | web → redis: a caller pretends to be web | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | web → redis: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | web → redis: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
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
| tampering | Accountant → web: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Accountant → web: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | web is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Auditor → web: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Auditor → web: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | web is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Administrator → web: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Administrator → web: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | web is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Accountant → sales: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Accountant → sales: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | sales is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | Accountant → invoices: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Accountant → invoices: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | invoices is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| disclosure | db: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to db cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| elevation | 2 parts write to db; the weakest one sets its security | Give each a role with only the tables and verbs it needs. | unknown |
| spoofing | Accountant → web: a caller pretends to be Accountant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | Auditor → web: a caller pretends to be Auditor | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | Administrator → web: a caller pretends to be Administrator | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | worker → Claude API: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | worker → Claude API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | worker → Claude API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | web → Claude API: a caller pretends to be web | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | web → Claude API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | web → Claude API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | Accountant → sales: a caller pretends to be Accountant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| spoofing | Accountant → invoices: a caller pretends to be Accountant | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Post stock adjustments to the general ledger](adr/0001-post-stock-adjustments-to-the-ledger.md) | proposed | 2026-12-26 |
| [Leave SEC filings to fredgar-ai instead of porting the EDGAR module](adr/0002-leave-sec-filings-to-fredgar-ai.md) | proposed | 2026-12-26 |
| [Record architecture decisions](adr/0003-record-architecture-decisions.md) | accepted | – |
| [Absorb conversion costs into finished goods at work-order completion](adr/0004-absorb-conversion-costs-into-finished-goods.md) | proposed | 2026-11-20 |
| [An agent simulation sandbox that drives the ERP through its services](adr/0005-agent-simulation-sandbox.md) | proposed | 2026-11-20 |
| [One registry-driven workspace shell for every module](adr/0006-registry-driven-workspace-shell.md) | proposed | 2026-11-21 |
| [Billing keeps the record; payment processors only move money](adr/0007-billing-keeps-the-record.md) | proposed | 2026-11-26 |
| [A production-grade ERP in the bashOS ecosystem, reached only through its public contract](adr/0008-production-grade-erp-in-the-bashos-ecosystem.md) | proposed | 2026-12-14 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| reliability | Anything posts to the journal, by hand or from another module. | Debits equal credits to the cent, or nothing is saved (journal/services.py, validate_lines) |
| security | In production, one caller sends too many requests. | 20 sign-ins, 60 anonymous and 1200 signed-in requests a minute by default (djangoerp/settings/prod.py:30) |
| security | A token gets into the wrong hands. | An access token ends after 60 minutes and a refresh token after 7 days by default (djangoerp/settings/base.py:187) |

## 11. Risks and technical debt

| Severity | Finding | What to do |
| --- | --- | --- |
| warning | 13 parts depend on each other. The shortest loop is accounts → core → accounts | Move what they share into a third part, or invert one side. |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| djangoerp | Modular Django REST ERP: double-entry accounting, inventory, purchasing, sales, manufacturing and MRP planning. |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| CI | Automation on GitHub, started by push, pull request, workflow dispatch, issue comment. |
| db | Holds the company's books: ledger, invoices, partners, stock, orders and users. |
| redis | Celery's broker and result store. |
| web | Serves the ERP: the REST API for every module, the workspace at /app/, the simulation console and the admin. |
| worker | Runs reports, MRP and simulation experiments with Celery. Optional in development, where web runs them itself. |
| Accountant | Posts entries and invoices, runs orders, stock and planning, and reads reports. |
| Auditor | Reads journal lines, invoices and payments. Cannot change them. |
| Administrator | Manages users and roles and reads the audit log. Can also do what an accountant does. |
| Claude API | Makes the agents' decisions in the simulation when a scenario uses the llm driver. |
