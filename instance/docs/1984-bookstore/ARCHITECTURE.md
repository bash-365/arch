# 1984-bookstore: architecture

> Back from the memory hole: scan, catalog, track, search, organize and analyze a bookstore's stock, with barcode and inventory-card intake, Open Library matching with a review queue, a web app and an API.

Generated from the architecture model. Change the model and generate again.

## 1. Introduction and goals

### Who it is for

| Person | Needs |
| --- | --- |
| Customer | Browses, buys, asks about books and keeps a list of wanted books. |
| Shop staff | Catalogs books, runs the till, ships orders and manages channels. Signs in with a second factor. |
| Reviewer | Looks at the review copy of the shop before production is there. |

## 2. Constraints

| Constraint | Severity |
| --- | --- |
| In production the app listens on the node's loopback. People reach it through the reverse proxy, which ends TLS (compose.prod.yml:2). | error |

## 3. Context and scope

| Outside system | Purpose |
| --- | --- |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| bamr87/.github | The fleet's shared release and publish workflows. |
| Reverse proxy | Runs on the fleet's node, ends TLS and passes requests on to the app. |
| Stripe | Takes card payments on its own page and calculates tax. Card data never reaches the shop. |
| Shopify | A sales channel: listings go out, orders come back. |
| eBay | A sales channel, and a source of market prices. |
| AbeBooks | A sales channel: inventory goes out, orders come back. |
| Biblio | A sales channel fed by file uploads. |
| Open Library | Book data, covers and links to price offers. No key needed. |
| Google Books | Second source of book data, used when Open Library has nothing and a key is set. |
| Claude API | Answers customers' questions about books when it is chosen as the chat provider. |
| Ollama | Makes the vectors for search by meaning and can answer questions. Optional. |
| Neo4j | The book graph, loaded from the mirror and the shop's catalog. Optional. |
| Mail server | Sends order and want-list emails. |
| Backup bucket | Google Cloud Storage bucket for copies of the backups. Optional. |
| ocrmd | Scans book pages and sends their text to the shop. |

## 4. Solution strategy

| Technology | Used by |
| --- | --- |
| Azure VM | Review machine |
| Caddy | Caddy (review) |
| Docker volume | Uploaded files |
| GitHub Actions | CI |
| PostgreSQL | db |
| Python, Django | app |
| Python, MCP over stdio | MCP server |
| Redis | redis |
| SQLite | Open Library mirror |
| Shell, pg_dump | Backup |

## 5. Building blocks

### Landscape

```mermaid
flowchart LR
  n_1984_bookstore["1984-bookstore"]
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_github["bamr87/.github"]
  n_customer(["Customer"])
  n_shop_staff(["Shop staff"])
  n_reverse_proxy["Reverse proxy"]
  n_stripe["Stripe"]
  n_shopify["Shopify"]
  n_ebay["eBay"]
  n_abebooks["AbeBooks"]
  n_biblio["Biblio"]
  n_open_library["Open Library"]
  n_google_books["Google Books"]
  n_claude_api["Claude API"]
  n_ollama["Ollama"]
  n_neo4j[("Neo4j")]
  n_mail_server["Mail server"]
  n_backup_bucket[("Backup bucket")]
  n_ocrmd["ocrmd"]
  n_reviewer(["Reviewer"])
  n_1984_bookstore -->|"standard-ci.yml, release-please.yml"| n_bamr87_bamr87
  n_1984_bookstore -->|"publish.yml"| n_bamr87_github
  n_customer -->|"browses and buys"| n_reverse_proxy
  n_shop_staff -->|"runs the shop"| n_reverse_proxy
  n_reverse_proxy -->|"passes requests on"| n_1984_bookstore
  n_1984_bookstore -->|"creates checkouts and refunds"| n_stripe
  n_stripe -->|"reports payments (webhook)"| n_1984_bookstore
  n_shopify -->|"reports orders (webhook)"| n_1984_bookstore
  n_ebay -->|"reports deleted accounts (webhook)"| n_1984_bookstore
  n_1984_bookstore -->|"syncs listings and orders"| n_shopify
  n_1984_bookstore -->|"syncs listings and orders, reads market prices (command)"| n_ebay
  n_1984_bookstore -->|"syncs listings and orders"| n_abebooks
  n_1984_bookstore -->|"uploads the inventory file"| n_biblio
  n_1984_bookstore -->|"sends emails"| n_mail_server
  n_1984_bookstore -->|"looks up books and covers"| n_open_library
  n_1984_bookstore -->|"looks up books"| n_google_books
  n_1984_bookstore -->|"answers questions about books (optional)"| n_claude_api
  n_1984_bookstore -->|"makes vectors and answers (optional)"| n_ollama
  n_ocrmd -->|"sends scanned pages"| n_1984_bookstore
  n_1984_bookstore -->|"walks the book graph"| n_neo4j
  n_1984_bookstore -->|"copies the backup (optional)"| n_backup_bucket
  n_reviewer -->|"looks the shop over"| n_1984_bookstore
```

### Containers

```mermaid
flowchart LR
  subgraph n_1984_bookstore["1984-bookstore"]
    n_app["app<br/><small>Python, Django</small>"]
    n_beat["beat"]
    n_ci["CI<br/><small>GitHub Actions</small>"]
    n_db[("db<br/><small>PostgreSQL</small>")]
    n_migrate["migrate"]
    n_redis[("redis<br/><small>Redis</small>")]
    n_worker["worker"]
    n_media[("Uploaded files<br/><small>Docker volume</small>")]
    n_openlibrary_mirror[("Open Library mirror<br/><small>SQLite</small>")]
    n_bookstore_mcp["MCP server<br/><small>Python, MCP over stdio</small>"]
    n_backup["Backup<br/><small>Shell, pg_dump</small>"]
    n_caddy["Caddy (review)<br/><small>Caddy</small>"]
    n_linux_virtual_machine_review["Review machine<br/><small>Azure VM</small>"]
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_github["bamr87/.github"]
  n_customer(["Customer"])
  n_shop_staff(["Shop staff"])
  n_reverse_proxy["Reverse proxy"]
  n_stripe["Stripe"]
  n_shopify["Shopify"]
  n_ebay["eBay"]
  n_abebooks["AbeBooks"]
  n_biblio["Biblio"]
  n_open_library["Open Library"]
  n_google_books["Google Books"]
  n_claude_api["Claude API"]
  n_ollama["Ollama"]
  n_neo4j[("Neo4j")]
  n_mail_server["Mail server"]
  n_backup_bucket[("Backup bucket")]
  n_ocrmd["ocrmd"]
  n_reviewer(["Reviewer"])
  n_app -->|"reads and writes the shop's records"| n_db
  n_app -->|"starts after it"| n_migrate
  n_app -->|"queues work, caches +1"| n_redis
  n_beat -->|"SQL"| n_db
  n_beat -->|"starts after it"| n_migrate
  n_beat -->|"queues timed work"| n_redis
  n_migrate -->|"updates the schema"| n_db
  n_migrate -->|"RESP"| n_redis
  n_ci -->|"standard-ci.yml, release-please.yml"| n_bamr87_bamr87
  n_ci -->|"publish.yml"| n_bamr87_github
  n_worker -->|"updates listings and orders"| n_db
  n_worker -->|"starts after it"| n_migrate
  n_worker -->|"takes work from the queue"| n_redis
  n_customer -->|"browses and buys"| n_reverse_proxy
  n_shop_staff -->|"runs the shop"| n_reverse_proxy
  n_reverse_proxy -->|"passes requests on"| n_app
  n_app -->|"creates checkouts and refunds"| n_stripe
  n_stripe -->|"reports payments (webhook)"| n_app
  n_shopify -->|"reports orders (webhook)"| n_app
  n_ebay -->|"reports deleted accounts (webhook)"| n_app
  n_worker -->|"syncs listings and orders"| n_shopify
  n_worker -->|"syncs listings and orders"| n_ebay
  n_worker -->|"syncs listings and orders"| n_abebooks
  n_worker -->|"uploads the inventory file"| n_biblio
  n_worker -->|"sends emails"| n_mail_server
  n_app -->|"looks up books and covers"| n_open_library
  n_app -->|"looks up books"| n_google_books
  n_app -->|"reads market prices (command)"| n_ebay
  n_app -->|"answers questions about books (optional)"| n_claude_api
  n_app -->|"makes vectors and answers (optional)"| n_ollama
  n_app -->|"looks up books offline (optional)"| n_openlibrary_mirror
  n_app -->|"stores uploads"| n_media
  n_ocrmd -->|"sends scanned pages"| n_app
  n_bookstore_mcp -->|"looks up works and editions"| n_openlibrary_mirror
  n_bookstore_mcp -->|"walks the book graph"| n_neo4j
  n_bookstore_mcp -->|"reads the shop's catalog"| n_db
  n_backup -->|"dumps the database"| n_db
  n_backup -->|"packs the uploads"| n_media
  n_backup -->|"copies the backup (optional)"| n_backup_bucket
  n_caddy --> n_app
  n_reviewer -->|"looks the shop over"| n_caddy
  n_linux_virtual_machine_review -->|"runs the review copy"| n_caddy
```

### app components

```mermaid
flowchart LR
  subgraph n_1984_bookstore["1984-bookstore"]
    subgraph n_app["app"]
      n_app_accounts["accounts<br/><small>Python</small>"]
      n_app_analytics["analytics<br/><small>Python</small>"]
      n_app_api["api<br/><small>Python</small>"]
      n_app_asgi["asgi<br/><small>Python</small>"]
      n_app_catalog["catalog<br/><small>Python</small>"]
      n_app_celery["celery<br/><small>Python</small>"]
      n_app_channels["channels<br/><small>Python</small>"]
      n_app_conf["conf<br/><small>Python</small>"]
      n_app_core["core<br/><small>Python</small>"]
      n_app_enrich["enrich<br/><small>Python</small>"]
      n_app_graph["graph<br/><small>Python</small>"]
      n_app_intake["intake<br/><small>Python</small>"]
      n_app_inventory["inventory<br/><small>Python</small>"]
      n_app_library["library<br/><small>Python</small>"]
      n_app_manage["manage<br/><small>Python</small>"]
      n_app_market["market<br/><small>Python</small>"]
      n_app_mcp["mcp<br/><small>Python</small>"]
      n_app_sales["sales<br/><small>Python</small>"]
      n_app_scan["scan<br/><small>Python</small>"]
      n_app_settings["settings<br/><small>Python</small>"]
      n_app_staff["staff<br/><small>Python</small>"]
      n_app_storefront["storefront<br/><small>Python</small>"]
      n_app_urls["urls<br/><small>Python</small>"]
      n_app_wsgi["wsgi<br/><small>Python</small>"]
    end
    n_db[("db<br/><small>PostgreSQL</small>")]
    n_migrate["migrate"]
    n_redis[("redis<br/><small>Redis</small>")]
    n_media[("Uploaded files<br/><small>Docker volume</small>")]
    n_openlibrary_mirror[("Open Library mirror<br/><small>SQLite</small>")]
    n_caddy["Caddy (review)<br/><small>Caddy</small>"]
  end
  n_reverse_proxy["Reverse proxy"]
  n_stripe["Stripe"]
  n_shopify["Shopify"]
  n_ebay["eBay"]
  n_open_library["Open Library"]
  n_google_books["Google Books"]
  n_claude_api["Claude API"]
  n_ollama["Ollama"]
  n_ocrmd["ocrmd"]
  n_app -->|"reads and writes the shop's records"| n_db
  n_app -->|"starts after it"| n_migrate
  n_app -->|"queues work, caches +1"| n_redis
  n_app_analytics --> n_app_catalog
  n_app_analytics --> n_app_core
  n_app_api --> n_app_accounts
  n_app_catalog --> n_app_conf
  n_app_catalog --> n_app_core
  n_app_catalog --> n_app_enrich
  n_app_catalog --> n_app_intake
  n_app_catalog --> n_app_inventory
  n_app_catalog --> n_app_library
  n_app_catalog --> n_app_market
  n_app_catalog --> n_app_sales
  n_app_catalog --> n_app_scan
  n_app_channels --> n_app_accounts
  n_app_channels --> n_app_catalog
  n_app_channels --> n_app_celery
  n_app_channels --> n_app_conf
  n_app_channels --> n_app_core
  n_app_channels --> n_app_inventory
  n_app_channels --> n_app_sales
  n_app_conf --> n_app_core
  n_app_core --> n_app_catalog
  n_app_core --> n_app_conf
  n_app_core --> n_app_enrich
  n_app_core --> n_app_intake
  n_app_core --> n_app_inventory
  n_app_core --> n_app_library
  n_app_core --> n_app_market
  n_app_core --> n_app_sales
  n_app_enrich --> n_app_catalog
  n_app_enrich --> n_app_conf
  n_app_enrich --> n_app_core
  n_app_enrich --> n_app_intake
  n_app_enrich --> n_app_library
  n_app_graph --> n_app_catalog
  n_app_graph --> n_app_core
  n_app_graph --> n_app_intake
  n_app_graph --> n_app_library
  n_app_intake --> n_app_catalog
  n_app_intake --> n_app_conf
  n_app_intake --> n_app_core
  n_app_intake --> n_app_enrich
  n_app_intake --> n_app_inventory
  n_app_intake --> n_app_library
  n_app_intake --> n_app_scan
  n_app_inventory --> n_app_accounts
  n_app_inventory --> n_app_catalog
  n_app_inventory --> n_app_core
  n_app_inventory --> n_app_sales
  n_app_library --> n_app_catalog
  n_app_library --> n_app_conf
  n_app_library --> n_app_core
  n_app_library --> n_app_enrich
  n_app_library --> n_app_graph
  n_app_library --> n_app_intake
  n_app_library --> n_app_market
  n_app_market --> n_app_catalog
  n_app_market --> n_app_conf
  n_app_market --> n_app_core
  n_app_market --> n_app_enrich
  n_app_market --> n_app_intake
  n_app_market --> n_app_library
  n_app_mcp --> n_app_catalog
  n_app_mcp --> n_app_conf
  n_app_mcp --> n_app_core
  n_app_mcp --> n_app_enrich
  n_app_mcp --> n_app_graph
  n_app_mcp --> n_app_library
  n_app_mcp --> n_app_market
  n_app_mcp --> n_app_scan
  n_app_sales --> n_app_accounts
  n_app_sales --> n_app_catalog
  n_app_sales --> n_app_conf
  n_app_sales --> n_app_core
  n_app_sales --> n_app_inventory
  n_app_scan --> n_app_core
  n_app_scan --> n_app_intake
  n_app_settings --> n_app_conf
  n_app_storefront --> n_app_catalog
  n_app_storefront --> n_app_celery
  n_app_storefront --> n_app_conf
  n_app_storefront --> n_app_core
  n_app_storefront --> n_app_enrich
  n_app_storefront --> n_app_intake
  n_app_storefront --> n_app_inventory
  n_app_storefront --> n_app_library
  n_app_storefront --> n_app_market
  n_app_storefront --> n_app_sales
  n_app_urls --> n_app_channels
  n_app_urls --> n_app_core
  n_reverse_proxy -->|"passes requests on"| n_app
  n_app -->|"creates checkouts and refunds"| n_stripe
  n_stripe -->|"reports payments (webhook)"| n_app
  n_shopify -->|"reports orders (webhook)"| n_app
  n_ebay -->|"reports deleted accounts (webhook)"| n_app
  n_app -->|"looks up books and covers"| n_open_library
  n_app -->|"looks up books"| n_google_books
  n_app -->|"reads market prices (command)"| n_ebay
  n_app -->|"answers questions about books (optional)"| n_claude_api
  n_app -->|"makes vectors and answers (optional)"| n_ollama
  n_app -->|"looks up books offline (optional)"| n_openlibrary_mirror
  n_app -->|"stores uploads"| n_media
  n_ocrmd -->|"sends scanned pages"| n_app
  n_caddy --> n_app
```

### CI components

```mermaid
flowchart TB
  subgraph n_1984_bookstore["1984-bookstore"]
    subgraph n_ci["CI"]
      n_wf_ci["CI"]
      n_wf_codeql["CodeQL"]
      n_wf_deploy["Deploy"]
      n_wf_release["Release"]
      n_wf_infra["Infra"]
    end
  end
  n_bamr87_bamr87["bamr87/bamr87"]
  n_bamr87_github["bamr87/.github"]
  n_wf_ci -->|"standard-ci.yml"| n_bamr87_bamr87
  n_wf_release -->|"release-please.yml"| n_bamr87_bamr87
  n_wf_release -->|"publish.yml"| n_bamr87_github
```

### Containers

| Container | Technology | Responsibility | Owner |
| --- | --- | --- | --- |
| app | Python, Django | Serves the online store, the staff app with the till, and the API. It also receives the webhooks of Stripe, Shopify and eBay. | BASH Consulting |
| beat | – | Starts the timed work: expired holds every minute, channel orders every 5 minutes, channel checks every 15 minutes. | BASH Consulting |
| CI | GitHub Actions | Automation on GitHub, started by push, pull request, workflow dispatch, schedule. | BASH Consulting |
| db | PostgreSQL | Holds the catalog, copies, orders, customers, staff accounts and the vectors for search by meaning. | BASH Consulting |
| migrate | – | Updates the database schema, then stops. The other containers wait for it. | BASH Consulting |
| redis | Redis | Holds the task queue, the cache and the rate limit counters. It is kept on disk. | BASH Consulting |
| worker | – | Runs background work with Celery: channel listings, imported orders, webhook processing and emails. | BASH Consulting |
| Uploaded files | Docker volume | Photos and other uploads of the shop, on a volume of the node. | BASH Consulting |
| Open Library mirror | SQLite | A read-only copy of Open Library in one 29 GB file. Optional: it replaces the live lookups. | BASH Consulting |
| MCP server | Python, MCP over stdio | Gives agents read-only tools over the Open Library mirror, the book graph and the shop's catalog. | BASH Consulting |
| Backup | Shell, pg_dump | Dumps the database and packs the uploads on the node. Copies them to a bucket when one is set. | BASH Consulting |
| Caddy (review) | Caddy | Ends TLS in front of the review copy, and asks reviewers for a password. | BASH Consulting |
| Review machine | Azure VM | One Ubuntu machine with the same containers as production, to look the shop over before production is built. Put up and taken down with infra/azure/deploy.sh. | BASH Consulting |

### Data

```mermaid
erDiagram
  n_api_key["ApiKey"] {
    bigint id PK
    bigint user_id
    string name
    string prefix UK
    string digest
    datetime created_at
    datetime last_used_at
    datetime revoked_at
  }
  n_ask_usage["AskUsage"] {
    bigint id PK
    date month UK
    integer requests
    bigint tokens_in
    bigint tokens_out
    bigint cost_microcents
    integer cost_cents
    datetime updated_at
  }
  n_audit_event["AuditEvent"] {
    bigint id PK
    datetime at
    string kind
    bigint book_id
    bigint copy_id
    bigint order_id
    bigint actor_id
    json detail
  }
  n_author["Author"] {
    bigint id PK
    text name
    text sort_name
  }
  n_book["Book"] {
    bigint id PK
    string isbn13 UK
    string isbn10
    text title
    text subtitle
    text sort_title
    text publisher
    integer published_year
    integer pages
    string language
    string binding
    text description
    text cover_url
    string work_key
    string source
    float confidence
    boolean verified
    integer edition_count
    datetime created_at
    datetime updated_at
  }
  n_book_author["BookAuthor"] {
    bigint id PK
    bigint book_id FK
    bigint author_id FK
    integer position
  }
  n_book_chapter["BookChapter"] {
    bigint id PK
    bigint text_id FK
    integer ordinal
    text title
    integer first_sequence
    integer last_sequence
    string first_label
    string last_label
    integer pages
    integer words
  }
  n_book_edition["BookEdition"] {
    bigint id PK
    bigint book_id FK
    string edition_key
    integer rank
    float score
    boolean probable
    boolean confirmed
    string isbn13
    string isbn10
    text title
    text publisher
    integer published_year
    text physical_format
    integer pages
    text series
    text lc_class
    text dewey
    text cover_url
    json evidence
    datetime resolved_at
  }
  n_book_embedding["BookEmbedding"] {
    bigint book_id PK,FK
    string model
    integer dims
    string text_hash
    datetime embedded_at
  }
  n_book_page["BookPage"] {
    bigint id PK
    bigint text_id FK
    integer sequence
    string page_id
    string page_label
    text chapter
    text section
    string status
    float agreement
    integer unresolved
    string role
    text markdown
    text body
    string search_vector
  }
  n_book_rarity["BookRarity"] {
    bigint book_id PK,FK
    integer score
    string level
    json signals
    integer asking_cents
    datetime computed_at
  }
  n_book_subject["BookSubject"] {
    bigint id PK
    bigint book_id FK
    bigint subject_id FK
  }
  n_book_text["BookText"] {
    bigint id PK
    bigint book_id FK
    string source
    string document
    json meta
    json facts
    integer pages
    datetime imported_at
  }
  n_book_value["BookValue"] {
    bigint book_id PK,FK
    integer value_cents
    integer low_cents
    integer high_cents
    string currency
    string basis
    string confidence
    integer points
    integer offers
    text explanation
    json detail
    integer base_cents
    string total_cents
    datetime computed_at
  }
  n_channel_sync["ChannelSync"] {
    bigint id PK
    string channel
    string kind
    datetime started_at
    datetime finished_at
    json counts
    text error
  }
  n_collection["Collection"] {
    bigint id PK
    text name
    text description
    boolean public
    datetime created_at
  }
  n_collection_book["CollectionBook"] {
    bigint id PK
    bigint collection_id FK
    bigint book_id FK
    datetime added_at
  }
  n_copy["Copy"] {
    bigint id PK
    bigint book_id FK
    string sku UK
    string condition
    string status
    bigint location_id FK
    integer cost_cents
    integer price_cents
    datetime acquired_at
    datetime sold_at
    text notes
    text condition_notes
    string jacket_condition
    boolean first_edition
    boolean signed
    integer weight_grams
    bigint hold_order_id FK
    datetime held_until
    datetime updated_at
  }
  n_customer["Customer"] {
    bigint id PK
    string email
    string name
    string phone
    bigint user_id UK
    boolean accepts_marketing
    text notes
    datetime created_at
  }
  n_listing["Listing"] {
    bigint id PK
    bigint copy_id FK
    string channel
    string external_id
    text external_url
    string status
    integer price_cents
    datetime last_synced_at
    text error
    integer attempts
    json detail
    datetime created_at
    datetime updated_at
  }
  n_location["Location"] {
    bigint id PK
    text path
    text name
    bigint parent_id
    datetime created_at
  }
  n_lookup_cache["LookupCache"] {
    text key PK
    json payload
    datetime fetched_at
  }
  n_market_isbn["MarketIsbn"] {
    bigint id PK
    bigint book_id FK
    string isbn13
    string relation
  }
  n_market_quote["MarketQuote"] {
    bigint id PK
    string source
    string isbn13
    bigint book_id FK
    text query
    boolean found
    integer used_cents
    integer used_offers
    integer new_cents
    integer new_offers
    integer market_cents
    integer low_cents
    integer median_cents
    integer high_cents
    integer listings
    string currency
    text url
    json raw
    datetime fetched_at
  }
  n_order["Order"] {
    bigint id PK
    string number UK
    string channel
    string external_id
    string status
    string payment_status
    string fulfilment
    bigint customer_id FK
    string email
    string name
    string phone
    json shipping_address
    string currency
    integer subtotal_cents
    integer discount_cents
    integer shipping_cents
    integer tax_cents
    integer total_cents
    string checkout_ref UK
    datetime hold_expires_at
    boolean needs_attention
    text attention_reason
    text note
    json channel_data
    bigint created_by_id
    datetime created_at
    datetime updated_at
    datetime placed_at
    datetime paid_at
    datetime fulfilled_at
    datetime cancelled_at
  }
  n_order_line["OrderLine"] {
    bigint id PK
    bigint order_id FK
    bigint copy_id FK
    bigint book_id FK
    string sku
    text title
    integer price_cents
    integer cost_cents
    integer tax_cents
    boolean active
    datetime returned_at
    integer refund_cents
  }
  n_page_embedding["PageEmbedding"] {
    bigint page_id PK,FK
    string model
    integer dims
    string text_hash
    datetime embedded_at
  }
  n_payment["Payment"] {
    bigint id PK
    bigint order_id FK
    string method
    integer amount_cents
    integer tendered_cents
    integer change_cents
    string reference
    datetime received_at
    bigint recorded_by_id
  }
  n_refund["Refund"] {
    bigint id PK
    bigint order_id FK
    integer amount_cents
    string method
    string reference
    text reason
    json line_ids
    datetime created_at
    bigint created_by_id
  }
  n_scan["Scan"] {
    bigint id PK
    string source
    text source_ref
    json raw
    json parsed
    string status
    string resolution
    json candidates
    float confidence
    text note
    bigint book_id FK
    string image
    datetime created_at
    datetime resolved_at
  }
  n_scan_rematch["ScanRematch"] {
    bigint id PK
    bigint scan_id FK
    string model
    json reading
    text choice
    string confidence
    text reason
    string decision
    datetime at
  }
  n_shipment["Shipment"] {
    bigint id PK
    bigint order_id FK
    string carrier
    string service
    string tracking_number
    integer cost_cents
    datetime shipped_at
    datetime delivered_at
    bigint created_by_id
  }
  n_shipping_rate["ShippingRate"] {
    bigint id PK
    string name
    integer base_cents
    integer per_item_cents
    string min_days
    string max_days
    string countries
    boolean active
    string position
  }
  n_stripe_event["StripeEvent"] {
    bigint id PK
    string event_id UK
    string type
    bigint order_id FK
    string reference
    integer amount_cents
    string outcome
    text note
    datetime received_at
  }
  n_subject["Subject"] {
    bigint id PK
    text name
  }
  n_tag["Tag"] {
    bigint id PK
    bigint book_id FK
    text tag
  }
  n_wanted_book["WantedBook"] {
    bigint id PK
    bigint book_id FK
    string email
    bigint user_id
    string token UK
    datetime confirmed_at
    datetime notified_at
    datetime created_at
  }
  n_webhook_event["WebhookEvent"] {
    bigint id PK
    string provider
    string event_id
    string topic
    datetime received_at
    datetime processed_at
    integer attempts
    json payload
    text error
  }
  n_authors["authors"] {
    integer id PK
    text name
    text birth_date
    text death_date
    text alternate_names
  }
  n_editions["editions"] {
    integer id PK
    integer work_id
    text title
    text subtitle
    text publishers
    text publish_date
    integer publish_year
    text physical_format
    integer pages
    text isbn13
    text isbn10
    integer cover_id
    text language
    text series
    text lc_class
    text dewey
    text oclc
    text lccn
    text by_statement
  }
  n_isbns["isbns"] {
    text isbn13
    integer edition_id
  }
  n_meta["meta"] {
    text key PK
    text value
  }
  n_works["works"] {
    integer id PK
    text title
    text subtitle
    text author_ids
    text authors
    integer first_publish_year
    text subjects
    text description
    integer cover_id
    integer edition_count
  }
  n_book ||--o{ n_book_author : "book_id"
  n_author ||--o{ n_book_author : "author_id"
  n_book_text ||--o{ n_book_chapter : "text_id"
  n_book ||--o{ n_book_edition : "book_id"
  n_book ||--o| n_book_embedding : "book_id"
  n_book_text ||--o{ n_book_page : "text_id"
  n_book ||--o| n_book_rarity : "book_id"
  n_book ||--o{ n_book_subject : "book_id"
  n_subject ||--o{ n_book_subject : "subject_id"
  n_book ||--o{ n_book_text : "book_id"
  n_book ||--o| n_book_value : "book_id"
  n_collection ||--o{ n_collection_book : "collection_id"
  n_book ||--o{ n_collection_book : "book_id"
  n_book ||--o{ n_copy : "book_id"
  n_location |o--o{ n_copy : "location_id"
  n_order |o--o{ n_copy : "hold_order_id"
  n_copy ||--o{ n_listing : "copy_id"
  n_book ||--o{ n_market_isbn : "book_id"
  n_book |o--o{ n_market_quote : "book_id"
  n_customer |o--o{ n_order : "customer_id"
  n_order ||--o{ n_order_line : "order_id"
  n_copy ||--o{ n_order_line : "copy_id"
  n_book ||--o{ n_order_line : "book_id"
  n_book_page ||--o| n_page_embedding : "page_id"
  n_order ||--o{ n_payment : "order_id"
  n_order ||--o{ n_refund : "order_id"
  n_book |o--o{ n_scan : "book_id"
  n_scan ||--o{ n_scan_rematch : "scan_id"
  n_order ||--o{ n_shipment : "order_id"
  n_order |o--o{ n_stripe_event : "order_id"
  n_book ||--o{ n_tag : "book_id"
  n_book ||--o{ n_wanted_book : "book_id"
```

## 6. Runtime

### Buy a book in the online store

Every copy exists once, so it is held while the buyer pays. Card data goes to Stripe and never to the shop. Shown by src/bookstore/storefront/checkout.py, storefront/views.py, storefront/tasks.py, channels/hooks.py and channels/tasks.py.

```mermaid
sequenceDiagram
  autonumber
  actor n_customer as Customer
  participant n_reverse_proxy as Reverse proxy
  participant n_app as app
  participant n_db as db
  participant n_stripe as Stripe
  participant n_redis as redis
  participant n_worker as worker
  participant n_mail_server as Mail server
  participant n_shopify as Shopify
  n_customer->>n_reverse_proxy: checks out the cart
  n_reverse_proxy->>n_app: passes the request on
  n_app->>n_db: opens an order and holds its copies
  n_app->>n_stripe: creates a checkout for the order
  n_stripe-)n_app: reports the payment, signed
  n_app->>n_db: records the payment and places the order
  n_app-)n_redis: queues the email and the changes to the listings
  n_worker->>n_mail_server: sends the confirmation
  n_worker->>n_shopify: updates the listing of the sold copy
```

### Take an order from a marketplace

eBay and AbeBooks are asked for new orders. A sale there takes the copy out of the shop and off the other channels. Shown by src/bookstore/settings.py, channels/tasks.py, channels/services.py and channels/hooks.py.

```mermaid
sequenceDiagram
  autonumber
  participant n_beat as beat
  participant n_redis as redis
  participant n_worker as worker
  participant n_ebay as eBay
  participant n_db as db
  participant n_abebooks as AbeBooks
  n_beat-)n_redis: queues the poll for orders
  n_worker->>n_redis: takes the poll
  n_worker->>n_ebay: asks for new orders
  n_worker->>n_db: saves the order, once per channel and number, and marks its copies as sold
  n_worker-)n_redis: queues a change for each copy
  n_worker->>n_abebooks: ends the listing of the sold copy
```

## 7. Deployment

_Set `runs_on` on the containers to show where they run._

## 8. Crosscutting concepts

### Threats

| Category | Threat | Mitigation | State |
| --- | --- | --- | --- |
| spoofing | app → db: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → db: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → db: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | app → migrate: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → migrate: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → migrate: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | app → redis: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → redis: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → redis: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | CI → bamr87/bamr87: a caller pretends to be CI | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | CI → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | CI → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Release → bamr87/bamr87: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/bamr87: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/bamr87: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Release → bamr87/.github: a caller pretends to be Release | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Release → bamr87/.github: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Release → bamr87/.github: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Customer → Reverse proxy: a caller pretends to be Customer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | Reverse proxy is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| denial | Reverse proxy is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Reverse proxy → app: a caller pretends to be Reverse proxy | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Reverse proxy → app: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Reverse proxy → app: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | app is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| denial | app is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| denial | app is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | eBay → app: a caller pretends to be eBay | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| denial | app is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| tampering | worker → Biblio: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | worker → Biblio: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | worker → Mail server: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | worker → Mail server: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | worker → Mail server: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | app → Open Library: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| spoofing | app → Ollama: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → Ollama: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → Ollama: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | app → Open Library mirror: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → Open Library mirror: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → Open Library mirror: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | app → Uploaded files: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | app → Uploaded files: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | app → Uploaded files: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| tampering | ocrmd → app: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | ocrmd → app: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | app is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | MCP server → Neo4j: a caller pretends to be MCP server | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | MCP server → Neo4j: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | MCP server → Neo4j: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Backup → Backup bucket: a caller pretends to be Backup | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Backup → Backup bucket: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Backup → Backup bucket: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| spoofing | Reviewer → Caddy (review): a caller pretends to be Reviewer | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Reviewer → Caddy (review): a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Reviewer → Caddy (review): a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| denial | Caddy (review) is flooded from outside | Limit the rate per caller, cap request size and set timeouts. | unknown |
| spoofing | Review machine → Caddy (review): a caller pretends to be Review machine | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | unknown |
| tampering | Review machine → Caddy (review): a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | Review machine → Caddy (review): a message is read on the way | Encrypt the connection with TLS and verify the certificate. | unknown |
| disclosure | db: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to db cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| elevation | 4 parts write to db; the weakest one sets its security | Give each a role with only the tables and verbs it needs. | unknown |
| disclosure | Backup bucket: confidential data is read from a copy, a backup or a dump | Encrypt at rest, restrict who can export, and expire backups. | unknown |
| repudiation | A change to Backup bucket cannot be traced to who made it | Write an append-only audit record with the actor for every change. | unknown |
| tampering | Customer → Reverse proxy: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Customer → Reverse proxy: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | Shop staff → Reverse proxy: a caller pretends to be Shop staff | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | Shop staff → Reverse proxy: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Shop staff → Reverse proxy: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | app → Stripe: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | app → Stripe: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | app → Stripe: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | Stripe → app: a caller pretends to be Stripe | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | Stripe → app: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Stripe → app: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | Shopify → app: a caller pretends to be Shopify | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | Shopify → app: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | Shopify → app: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| tampering | eBay → app: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | eBay → app: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | worker → Shopify: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | worker → Shopify: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | worker → Shopify: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | worker → eBay: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | worker → eBay: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | worker → eBay: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | worker → AbeBooks: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | worker → AbeBooks: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | worker → AbeBooks: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | worker → Biblio: a caller pretends to be worker | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | app → Open Library: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | app → Open Library: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | app → Google Books: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | app → Google Books: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | app → Google Books: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | app → eBay: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | app → eBay: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | app → eBay: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | app → Claude API: a caller pretends to be app | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |
| tampering | app → Claude API: a message is changed on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| disclosure | app → Claude API: a message is read on the way | Encrypt the connection with TLS and verify the certificate. | mitigated |
| spoofing | ocrmd → app: a caller pretends to be ocrmd | Authenticate every request at the boundary (OIDC, mTLS or a signed token). | mitigated |

## 9. Decisions

| Decision | Status | Date |
| --- | --- | --- |
| [Move the importer and the demo data out of core](adr/0001-move-the-importer-and-seed-out-of-core.md) | proposed | 2026-12-26 |
| [Django and Postgres under the shop, and one order model for every channel](adr/0002-django-postgres-and-commerce.md) | proposed | 2026-12-15 |

## 10. Quality

| Attribute | Scenario | Measure |
| --- | --- | --- |
| reliability | A buyer leaves the checkout without paying. | The copies are held for 30 minutes by default (src/bookstore/conf.py:211) |
| performance | A book is sold on eBay or AbeBooks. | New orders are asked for every 5 minutes (src/bookstore/settings.py:123) |
| reliability | A new version is deployed and does not become ready. | The previous version is started again after at most 3 minutes (docs/operations.md:38) |
| cost | The review copy is left on. | It costs about 36 dollars a month, and a budget warns its owners at 80 % of 50 dollars (docs/azure-review.md). |

## 11. Risks and technical debt

| Severity | Finding | What to do |
| --- | --- | --- |
| warning | 11 parts depend on each other. The shortest loop is catalog → core → catalog | Move what they share into a third part, or invert one side. |
| warning | isbns has no primary key | Mark the field that identifies a row. |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| 1984-bookstore | Back from the memory hole: scan, catalog, track, search, organize and analyze a bookstore's stock, with barcode and inventory-card intake, Open Library matching with a review queue, a web app and an API. |
| app | Serves the online store, the staff app with the till, and the API. It also receives the webhooks of Stripe, Shopify and eBay. |
| bamr87/bamr87 | The fleet's hub. Its shared workflows run in this repository's automation. |
| bamr87/.github | The fleet's shared release and publish workflows. |
| beat | Starts the timed work: expired holds every minute, channel orders every 5 minutes, channel checks every 15 minutes. |
| CI | Automation on GitHub, started by push, pull request, workflow dispatch, schedule. |
| db | Holds the catalog, copies, orders, customers, staff accounts and the vectors for search by meaning. |
| migrate | Updates the database schema, then stops. The other containers wait for it. |
| redis | Holds the task queue, the cache and the rate limit counters. It is kept on disk. |
| worker | Runs background work with Celery: channel listings, imported orders, webhook processing and emails. |
| Uploaded files | Photos and other uploads of the shop, on a volume of the node. |
| Open Library mirror | A read-only copy of Open Library in one 29 GB file. Optional: it replaces the live lookups. |
| MCP server | Gives agents read-only tools over the Open Library mirror, the book graph and the shop's catalog. |
| Backup | Dumps the database and packs the uploads on the node. Copies them to a bucket when one is set. |
| Customer | Browses, buys, asks about books and keeps a list of wanted books. |
| Shop staff | Catalogs books, runs the till, ships orders and manages channels. Signs in with a second factor. |
| Reverse proxy | Runs on the fleet's node, ends TLS and passes requests on to the app. |
| Stripe | Takes card payments on its own page and calculates tax. Card data never reaches the shop. |
| Shopify | A sales channel: listings go out, orders come back. |
| eBay | A sales channel, and a source of market prices. |
| AbeBooks | A sales channel: inventory goes out, orders come back. |
| Biblio | A sales channel fed by file uploads. |
| Open Library | Book data, covers and links to price offers. No key needed. |
| Google Books | Second source of book data, used when Open Library has nothing and a key is set. |
| Claude API | Answers customers' questions about books when it is chosen as the chat provider. |
| Ollama | Makes the vectors for search by meaning and can answer questions. Optional. |
| Neo4j | The book graph, loaded from the mirror and the shop's catalog. Optional. |
| Mail server | Sends order and want-list emails. |
| Backup bucket | Google Cloud Storage bucket for copies of the backups. Optional. |
| ocrmd | Scans book pages and sends their text to the shop. |
| Caddy (review) | Ends TLS in front of the review copy, and asks reviewers for a password. |
| Review machine | One Ubuntu machine with the same containers as production, to look the shop over before production is built. Put up and taken down with infra/azure/deploy.sh. |
| Review resource group | Everything of the review copy, so that removing it ends every cost. |
| Reviewer | Looks at the review copy of the shop before production is there. |
