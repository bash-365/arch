# 0001. Post stock adjustments to the general ledger

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** web, db

## Context

The stock service promises that callers post each move's value to the general ledger, so that the two can never disagree (inventory/services.py:57-59). Goods receipts, shipments and work orders do that. The API does not: the complete action of a stock move changes stock and its value and posts nothing (inventory/views.py:49-52). No signal posts it either (inventory/signals.py). The move type can be set by the caller (inventory/serializers.py:22-26), so a receipt or a shipment can be entered this way too, not only an adjustment. The posting matrix has no row for adjustments (docs/ARCHITECTURE.md:97-111), and a product category has no account for them (products/models.py:33-41). Every count correction therefore leaves the inventory account wrong. The check that would show it exists only in the simulation (simulation/finance.py:130-135 and :147).

## Options

- Give the category an adjustment account, add one service that completes an adjustment and posts it, and let the API create adjustments only.
- Ask for the opposite account on each adjustment.
- Remove the complete action and let only business documents move stock.

## Decision

Add the account and the service. This is how receipts and shipments work already: the account is configured, and a missing one stops the posting with a clear message. Restrict the API to the two adjustment types, because receipts and shipments have their own documents. Move the check of stock value against the inventory account out of the simulation, so that real books have it too.

## Consequences

Better: the stock value and the inventory account agree by construction, and adjustments show in the income statement. Cost: a migration, one posting row, and a one-time entry for books that already have adjustments. Clients that create receipts through this route must use purchase orders.
