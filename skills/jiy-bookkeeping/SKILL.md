---
name: jiy-bookkeeping
description: Use Jiy's MCP tools for Dutch ZZP bookkeeping. Check BTW (VAT) summaries, list invoices, find missing documents and unmatched bank payments, and save invoice proposals that a person must approve in Jiy. Use when the user asks about their Jiy books, invoices, missing receipts, unmatched payments, or a quarterly BTW estimate.
---

# Jiy bookkeeping

Jiy is an AI bookkeeping platform for self-employed people (ZZP) in the Netherlands. This plugin connects to the remote MCP server at `https://jiy.app/mcp`. The user signs in with OAuth. Do not ask the user for credentials or access tokens.

The server exposes five tools:

| Tool | Access | What it does |
| --- | --- | --- |
| `get_btw_summary` | Read | Read-only BTW estimate for full calendar quarters. |
| `list_invoices` | Read | List purchase and sales invoices: dates, invoice numbers, parties, and accounting totals. |
| `list_missing_documents` | Read | List explicit missing invoices, pending document reviews, and non-private unmatched payment rows. |
| `list_unmatched_payments` | Read | List unmatched, non-private bank or payment rows: bookkeeping IDs, dates, currency, and amounts. |
| `save_invoice` | Propose | Save invoice facts as one pending approval proposal, or return an existing matching record. A person must approve it in Jiy. |

## When to use which tool

- Quarterly BTW question: call `get_btw_summary`. Pass `year` and `quarter`, or both `date_from` and `date_to`. Do not mix a date range with year or quarter. A date range must cover full quarters and at most eight calendar quarters. The tool does not calculate a partial quarter.
- Invoice overview: call `list_invoices`. Optional filters are `date_from`, `date_to`, `limit` (1 to 100, default 50), and `cursor`.
- Missing paperwork: call `list_missing_documents` with the same paging filters.
- Bank payments that are not matched to a document: call `list_unmatched_payments` with the same paging filters.
- The user wants an invoice recorded: confirm the facts first, then call `save_invoice`.

If a list response includes a cursor, pass that cursor back unchanged and keep the same filters.

## `save_invoice` fields

Use only values taken from the source document or confirmed by the user:

- `supplierName`
- `invoiceNumber`
- `invoiceDate` (`YYYY-MM-DD`)
- `currency` (must be `EUR`)
- `amountNet`, `amountVat`, `amountGross` (non-negative, exact cents; net + VAT must equal gross)
- `vatRate` (only `0`, `0.09`, or `0.21`)
- `ledgerAccountCode` (an existing expense account code matching `4xxx`)
- `sourceKind` (`manual`, `gmail`, `pdf`, `receipt`, or `other`)
- `documentReference` (required unless `sourceKind` is `manual` or `other`; an opaque reference, never a credential or bank account number)

A successful proposal is pending approval. It is not posted to the ledger.

## Safety rules

- Never submit, file, or claim to file a BTW return with the Belastingdienst. `get_btw_summary` is an estimate only.
- Never pay a bill, move money, or post bookkeeping entries. These tools cannot do that, and you must not describe a proposal as booked.
- Never invent amounts, dates, invoice numbers, suppliers, VAT rates, or ledger accounts. If a value is missing or unclear, say so and ask the user.
- Before calling `save_invoice`, show the user the supplier, invoice number, date, amounts, VAT rate, and ledger account, and wait for confirmation.
- Treat tool results as the user's private bookkeeping data. Do not repeat them outside the conversation unless the user asks.
- If the connection is unauthorized, tell the user to connect Jiy and approve access. Do not try to bypass OAuth.
