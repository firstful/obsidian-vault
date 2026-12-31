---
title: Dashboard
created: 2026-12-28
tags: [dashboard, home]
---

# Dashboard

_Your front door. Everything below is a live view or a generated snapshot — edit the source notes, not these pages. Dates live only in `calendar/` (see `calendar/AGENTS.md`)._

## Right now

<!-- BEGIN GENERATED:now -->
- **Overdue / past-due:** 54 (see [[Upcoming]])
- **Next 14 days:** 17 items — next up: [[calendar/2026-12-31 - Update Cloudflare payment method (Mastercard 4772 expires)]] (2026-12-31)
- **Money due (7 days):** $4,157.34
- **TODO.md open:** 78 · **Todos.md open:** 31
- _Generated: 2026-12-31 (obsidian-dashboard-refresh)_
<!-- END GENERATED:now -->

## Open this first

- [[TODO]] — nightly priorities, Critical → Low (auto-generated; do not edit by hand)
- [[Upcoming]] — overdue + next 14 days + money due (auto-generated daily)
- [[Todos]] — your handwritten errands list (edit freely)

## Dates & bills

- [[Calendar]] — every date, live Bases view (All / Upcoming / Payments / Renewals / Issues)
- [[Bills Tracker]] — who you pay (roster; no dates here)
- [[Paid Log]] — payments already made
- [[Debt Catalog]] — balances/APR unknowns, verify at login

## Browse the vault

- `bills/` — one note per bill (terms, cadence, autopay)
- `calendar/` — one note per dated event (the date source of truth)
- `money/` — accounts & debt catalog
- `purchases/` — orders worth keeping
- `documents/` — filed documents ([[Documents.base]])
- `email-triage/` — inbox triage ledger & topics ([[Email Triage.base]])
- `health-insurance/` — policies, EOBs, statements ([[Health Insurance.base]])
- `cars/` — vehicles & maintenance
- `attachments/` — PDFs, receipts, images

## How this stays fresh

- **Live store:** LiveSync/CouchDB (`/mnt/raid_store/obsidian-livesync-vault` via `livesync-cli` daemon) — devices sync here.
- **TODO page:** nightly cron regenerates [[TODO]] into the live vault.
- **This dashboard + [[Upcoming]]:** `obsidian-dashboard-refresh.timer` (daily) regenerates the snapshot from `calendar/` frontmatter.
- **Git backup:** daily, one-way (`obsidian-livesync-git-backup.timer`) — never edit the git tree by hand.

## See also

- [[AGENTS]] — vault conventions (frontmatter, wikilinks, structure)
