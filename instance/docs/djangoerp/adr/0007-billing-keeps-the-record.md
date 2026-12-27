# 0007. Billing keeps the record; payment processors only move money

- **Status:** proposed
- **Date:** 2026-11-26
- **Affects:** coa, invoices, journal, partners, products

## Context

DjangoERP posts customer invoices and payments to its ledger, but a business that bills by the month needs more:
- subscriptions;
- a way to take a card or a bank debit;
- retries and reminders when a payment fails;
- deferred revenue;
- a way for other systems to learn that a client has paid.

## Options

- **The vendor keeps the record, DjangoERP mirrors it.** Stripe Billing runs subscriptions and invoices, and DjangoERP posts what Stripe's webhooks report. - **For:** quick to start; Smart Retries come included.
- **An accounting package keeps the record** (QuickBooks Online or Xero, with their own payments). Their payments cost less per transaction for small businesses, but the record isn't open, isn't extensible, and isn't the commons the constitution describes.
- **Invoices only, with payments recorded by hand.** It's possible today, and phase 0 of the plan keeps it working. It doesn't scale past a handful of clients, and it gives other systems nothing to listen to.

## Decision

DjangoERP keeps the record, and a payment processor only moves money.

1. **The record.** Customers (`partners.BusinessPartner`), prices, quotes, subscriptions, invoices, credit notes, receivables and the ledger live in DjangoERP. New apps:
  - `billing`: price book, quotes, subscriptions, usage, billing runs;
  - `revrec`;
  - `collections`;
  - `payments`;
  - `tax`;
  - `banking`;
  - `payables`;
  - `integrations`.

`invoices` grows tax lines, credit notes, write-offs and delivery. Each depends inward on `journal`, `coa`, `partners`, `products` and `invoices`.

## Consequences

- One ledger answers what a customer owes, what was collected, what the processor holds and what's in the bank. There's no mirror to drift from a vendor's copy.
- Switching processors, or adding a second one, touches `payments` alone; invoices, subscriptions and the books don't change.
- The 0.7% share of billing volume that a vendor's subscription product charges is not paid.
- Any tool integrates through the same API, events and MCP tools, and zer0-CMS learns a client's status from DjangoERP's events alone.
- The design is open and inspectable, as the constitution's third mission asks.

- DjangoERP has to build what a billing vendor ships ready-made:
  - subscriptions, proration and trials;
